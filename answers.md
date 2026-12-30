# Bài 06 - Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Đoạn lặp đã tách

Trong [server/index.js](server/index.js), 3 đường API (`POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule`) đều lặp lại vòng đọc stream `for await (const chunk of request) raw += chunk` và phân tích `JSON.parse(raw)`.

Đã tách thành hàm dùng chung `readJsonBody(request, {allowEmpty = false})` trong [server/index.js](server/index.js):
- `POST /api/bookings` gọi `readJsonBody(request)` (`allowEmpty: false`): body rỗng hoặc JSON lỗi trả `400 {"error":"Dữ liệu không hợp lệ"}`; `null` chuyển thành `{}` để validation trả `400 {"error":"Thông tin chưa hợp lệ"}`.
- `PATCH/POST /api/bookings/:id/cancel` gọi `readJsonBody(request, {allowEmpty: true})`: body rỗng hoặc `null` giữ `scope = 'single'`; JSON lỗi trả `400 {"error":"Dữ liệu không hợp lệ"}`.
- `PATCH /api/bookings/:id/reschedule` gọi `readJsonBody(request, {allowEmpty: true})`: body rỗng hoặc `null` trả `{}` để kiểm tra giờ trả `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}`; JSON lỗi trả `400 {"error":"Dữ liệu không hợp lệ"}`.

## 2. Kết quả kiểm chứng (không đổi hành vi)

| Bước kiểm tra | Trước refactor | Sau refactor | Bằng chứng |
|---|---|---|---|
| `npm test` | 27/27 test qua | 27/27 test qua (không sửa file test) | [npm-test-before.txt](evidence/npm-test-before.txt), [npm-test-after.txt](evidence/npm-test-after.txt) |
| `node scripts/capture-responses.js` | Ghi 15 phản hồi vào [before.txt](before.txt) | Ghi 15 phản hồi vào [after.txt](after.txt) | [before.txt](before.txt), [after.txt](after.txt) |
| `git diff --no-index before.txt after.txt` | — | Không có khác biệt (exit code `0`) | [diff-before-after.txt](evidence/diff-before-after.txt) |
