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

Ở mode `decision`, chỉ 37/1194 token (3.1%) được tính loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng, nên model học cả việc chọn tool, điền tham số và biết dừng bằng `<|im_end|>`. Toàn bộ system prompt, luật vận hành, câu của user, các tool call trước và mọi `<tool_response>` đều là context (không mang loss). Tool result bị loại vì đó là dữ liệu do database trả về chứ không phải thứ model sinh ra; nếu tính loss lên nó, model sẽ học cách tự bịa ra observation (ví dụ tự viết danh sách xe) thay vì chờ tool. Với mode `everything` thì 1194/1194 token mang loss: khoảng 97% gradient dồn vào việc học thuộc prompt và tool result, tín hiệu của quyết định thật bị pha loãng khoảng 30 lần và tool result bị supervise. Kiểm tra prefix = True cho thấy prompt lúc inference khớp từng token với phần đầu text train (kể cả khối `<think></think>` rỗng); còn nếu render cả trajectory thành một chuỗi thì chỉ 1/4 lượt khớp, nên pipeline tách mỗi quyết định thành một dòng riêng.
