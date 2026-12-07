<!-- auto --> (bước 1 tự sinh file này; viết phần nhận xét của bạn ở cuối rồi xoá dòng auto)
# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

<!-- 3–5 câu: phần nào bị loại, vì sao tool result không được tính loss, điều gì xảy ra nếu dùng mode "everything". -->

Ở dòng A-0002 (quyết định 3/4), chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>{"name": "assign_vehicle", ...}</tool_call><|im_end|>`, tức quyết định cuối mà model phải tự đưa ra. Toàn bộ phần còn lại (system prompt với luật vận hành và schema tool, câu hỏi của user, các lượt `get_shipment`/`find_vehicles` trước đó và khối `<think></think>` rỗng) bị loại vì chúng là context được cho sẵn lúc inference; model chỉ cần học cách đọc chúng để đưa ra hành động, không cần học cách sinh lại chúng.
Tool result (`<tool_response>…</tool_response>`) không bao giờ được tính loss vì đó là lời của thế giới (database trả về), không phải lời của model: nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự viết ra danh sách xe hay trạng thái lô hàng) thay vì gọi tool và chờ kết quả thật.
Nếu dùng mode `everything` (1194 token mang loss, gấp ~32 lần), gần như toàn bộ gradient đi vào việc chép lại system prompt, câu hỏi và tool result, nên tín hiệu của quyết định cần học bị pha loãng, đồng thời model bị dạy cả việc bịa observation nói trên; mode `all-assistant` (106 token) đỡ hơn nhưng vẫn train lại các lượt gọi tool cũ đã nằm trong prompt.
Cuối cùng, prompt lúc inference là prefix của text lúc train (`True`), còn nếu render cả trajectory một lần thì chỉ 1/4 lượt có prefix đúng (do chat template của Qwen3 xử lý khối `<think>` của các lượt cũ khác với lượt cuối), nên việc tách mỗi quyết định thành một dòng là cần thiết để train và inference nhìn thấy cùng một chuỗi token.
