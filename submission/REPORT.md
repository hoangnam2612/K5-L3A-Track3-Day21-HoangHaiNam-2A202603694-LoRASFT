# LAB 21 · Báo cáo (1 trang)

Nhóm: Hoàng Hải Nam (cá nhân) · Máy: Colab T4 (bước 1 chạy trên laptop CPU) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-HoangHaiNam-2A202603694-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1Z_wEh03Lo0knbW2AEyzKZDgzBEwRYpDI?usp=sharing (adapter `n21-lora` + `n21-f16/Q8_0/Q4_K_M.gguf`) · Công cụ AI đã dùng: Claude (Claude Code): đọc lỗi cài đặt/OOM/llama.cpp, giải thích kết quả, hỗ trợ viết nhận xét mask audit và báo cáo này; mọi số liệu lấy từ `results/`

## 1 · Mask audit
Ở dòng A-0002 (quyết định 3/4), chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của model. System prompt, câu hỏi của user, các lượt tool trước và toàn bộ tool result bị loại, vì đó là context có sẵn lúc inference; riêng tool result là lời của thế giới (database), train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text train (True), còn render cả trajectory một lần chỉ có 1/4 lượt đúng prefix, nên phải tách mỗi quyết định thành một dòng.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch, effective batch 8, fp16 (T4 không có bf16), contract `tool` · rows: 1040 · thời gian: 11.4 phút.
Phễu dữ liệu: 1058 trajectory đọc vào → 782 sau lọc verdict của checker → 727 sau khử trùng → 1040 dòng (mỗi quyết định một dòng), 3.08% token mang loss; 10.09M tham số train (1.67%). Split theo `task_id`: train 360 task tool + 360 task sql, dev 60 + 60; mọi trajectory đều thuộc task train và script `assert_no_leak` xác nhận không task dev nào vào train.
Loss giảm từ 0.645 (step 5) xuống ~0.002–0.004 từ khoảng step 60 (train_loss trung bình 0.058). Điều đó chỉ cho thấy model đã thuộc định dạng và các dòng train; nó không nói model gọi đúng tool trên task dev chưa thấy, nên không dùng loss để kết luận mà dùng bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3435 |
| regression: contract còn lại | base → adapted | 0.17 → 0.30 | |

Base được thử cả `zero` (pass^3 0.07) và `few` (0.27), `few` được chọn làm baseline; cả hai bên chạy trên cùng 60 task dev, k = 3, mọi run là `live`.
Kết luận: trên contract A (tool-call), adapter thắng rõ prompt mạnh nhất của base (pass^3 0.27 → 0.98), dù dùng prompt zero-shot ngắn hơn (1056 so với 1920 token/call), nên tốn ít token hơn khoảng 3.9 lần cho mỗi task giải được. Contract B (SQL, không train) không bị hỏng mà còn tăng 0.17 → 0.30; nhưng tỉ lệ đúng format cũng tăng 0.68 → 0.96, nên phần lớn mức tăng nhiều khả năng đến từ việc tuân thủ format (đưa SQL vào khối ```` ```sql ````) chứ chưa chắc model viết SQL giỏi hơn.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

Chạy lại trên cùng 30 task dev đầu (`--limit 30`, k = 3, `same_task_ids: true`); số "trước export" là adapter HF trên đúng 30 task đó. f16 và Q8_0 không mất gì (chênh +1 task so với HF, nằm trong nhiễu của sampling temperature 0.7); Q4_K_M nhỏ hơn f16 khoảng 3 lần và thấp hơn HF khoảng 1 task (0.97 → 0.93), có thể là dấu hiệu đầu của mất chất lượng do lượng tử hoá nhưng 30 task chưa đủ để khẳng định. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự) và `llama-server --jinja` dùng nó: format vẫn 1.00 ở mọi file.

## 5 · Điều chúng tôi chưa chắc
- Mỗi contract chỉ có 60 task dev (bước 4 chỉ 30), k = 3, một seed, một lần train với một cấu hình: một task chênh 0.017 (bước 3) hay 0.033 (bước 4) pass^k, nên các khác biệt nhỏ (f16/Q8_0 so với HF, Q4_K_M) chưa có ý nghĩa thống kê.
- Dữ liệu LogiX là synthetic, sinh từ cùng một bộ luật và một thế giới; task dev held-out theo `task_id` nhưng rất giống task train về khuôn mẫu, nên 0.98 chưa nói lên khả năng tổng quát ra ngoài phân bố này.
- Mức tăng ở regression SQL chưa được tách khỏi hiệu ứng format; cần đọc từng lượt trong `results/adapted-sql-few.json` để biết bao nhiêu là SQL đúng hơn thật.
- Bước 3 (transformers, fp16, GPU) và bước 4 (llama.cpp CUDA, phải thêm `LD_LIBRARY_PATH` tới libcudart/libcublas 12 để server nhận T4) dùng hai runtime khác nhau, nên cột tokens/solved giữa hai bước không so trực tiếp được; dòng HF ở bảng §4 giữ tokens/solved của lần chạy 60 task.
