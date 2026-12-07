# LAB 21 · Báo cáo (1 trang)

Nhóm: Hoàng Gia Khiêm (cá nhân) · Máy: Colab T4 (fp16) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-HoangGiaKhiem-2A202603540-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1ObHKzWK8TlVxVHifxjej-JzVcuWnfgmb (thư mục `lab21`: adapter `n21-lora/`, `n21-Q8_0.gguf` 639 MB, `n21-Q4_K_M.gguf` 397 MB) · Công cụ AI đã dùng: Claude (Anthropic) — hỗ trợ đọc lỗi, giải thích output và soạn nháp báo cáo; mọi số liệu lấy từ `results/`

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng. System prompt, luật, câu user, các tool call trước và mọi `<tool_response>` đều là context; tool result bị loại vì đó là lời của database, train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text train (True); render cả trajectory thì chỉ 1/4 lượt khớp, nên mỗi quyết định là một dòng riêng.

## 2 · Train
Config: r=16, α=32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, effective batch 8, max_length 1536, seed 21, fp16 · rows: 1040 · thời gian: 11.9 phút (715.4 s, 130 step).
Dữ liệu: pool 1058 trajectory → lọc verdict còn 782 → khử trùng còn 727 → 1040 dòng (mỗi quyết định một dòng), 1,118,648 token, 34,400 token supervised (3.08%). Split theo `task_id`: 360 task tool + 360 task sql cho train, 60 + 60 task dev không bao giờ vào train (script `assert`). Chỉ train contract tool. Trainable 10,092,544 / 606,142,464 tham số (1.67%).
Loss giảm từ 0.645 (step 5) xuống dưới 0.02 sau khoảng 30 step và kết thúc ở 0.0039. Loss thấp chỉ cho biết model chép lại đúng ~33 token tool-call có format rất đều trên dữ liệu train; nó không nói model có chọn đúng tool và tham số trên task dev chưa thấy hay không, nên không dùng để kết luận — bước 3 mới trả lời.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, temperature 0.7, cùng task IDs cho mọi run.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.27 (0.2667) | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (SQL, cùng prompt few) | base → adapted | 0.17 → 0.35 (0.1667 → 0.35) | 1816 → 1352 |

Các run khác: base tool zero pass^k 0.07 (pass^1 0.11, 16631 tok/solved); base few pass^1 0.30; adapted pass^1 1.00. Prompt base few dài 1920 token/call so với 1056 của adapted.

Kết luận: Trên contract tool, LoRA thắng rõ prompt mạnh nhất của base (few-shot): pass^k 0.27 → 1.00 (60/60 task, cả 3 lượt đều PASS), token / task giải được giảm khoảng 3.9 lần vì prompt ngắn hơn (không cần ví dụ) và gần như không có lượt hỏng. Trên SQL (không train) không thấy regression: pass^k 0.17 → 0.35, nhưng cột format cũng tăng 0.68 → 1.00, nên phần lớn mức tăng có thể đến từ việc model giữ đúng khung trả lời / dừng đúng chỗ hơn là viết SQL giỏi hơn; với 60 task và một seed, chúng tôi chỉ kết luận "không hỏng", không kết luận "SQL tốt hơn". Cái giá: ~12 phút GPU để train và phải quản lý thêm một adapter / file model riêng.

## 4 · Export
Chạy lại 30 task dev đầu (k = 3) bằng `llama-server --jinja` (CPU), so với điểm HF trên cùng 30 task.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.9667 |
| n21-Q8_0.gguf | 639.4 | 0.9667 |
| n21-Q4_K_M.gguf | 396.7 | 0.8667 |

Chat template có nằm trong GGUF (4168 ký tự), mọi file chạy trên cùng task IDs. Ngay cả f16 (không lượng tử hoá) cũng giảm 1.00 → 0.97 (29/30), nên phần chênh này đến từ việc đổi engine (sampler/RNG của llama.cpp, template lấy từ GGUF; prompt 1032 so với 1056 token/call) chứ không phải từ weights — file GGUF là một model mới cho tới khi dev slice xác nhận. Q8_0 giữ nguyên điểm f16 với một nửa dung lượng; Q4_K_M mất thêm 3 task (0.87), là cái giá của 4-bit.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 60 task dev mỗi contract, k = 3, một seed train và temperature 0.7: chênh vài task (≈ 0.05) có thể là nhiễu, nhất là regression SQL (+0.18) và export (30 task).
- Train trên GPU không hoàn toàn tất định: một lần train trước đó (cùng config, kết quả bị mất khi Colab ngắt nên không có trong `results/`) cho adapter yếu hơn trên cả tool lẫn SQL. Phần base thì tái lập y hệt giữa hai lần chạy. Vì vậy con số 1.00 của adapter nên hiểu là của một lần train, cần nhiều seed để có khoảng tin cậy.
- Dev task cùng phân phối với train (cùng thế giới LogiX, cùng 6 tool, cùng 5 luật); tách theo `task_id` nhưng không đo khả năng tổng quát sang tình huống/luật mới.
- Export chạy llama-server trên CPU và chỉ 30 task, chưa thử `--no-template-kwargs`.
- Base chỉ được thử zero và few (không chạy `--many`), nên "prompt tốt nhất" là tốt nhất trong hai mode này.
