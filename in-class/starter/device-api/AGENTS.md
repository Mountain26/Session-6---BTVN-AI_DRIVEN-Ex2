## Lệnh
- Mở API tại http://localhost:3000/devices: `npm start`.
- Chạy test chức năng: `npm test`.
- Kiểm đầy đủ trước khi bàn giao (test và luật đặt tên): `npm run check`.

## Cấu trúc thư mục
- `src/routes/devices.js`: viết các hàm xử lý route thiết bị tại đây.
- `src/server.js`: khai báo các hàm xử lý trong bảng `routes`.
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: hàm trả kết quả `reply`, trả lỗi `replyError`.
- `src/store/device_store.js`: đọc và ghi dữ liệu; `data/devices.json`: sổ mượn thật của nhóm.
- `test/start_server.js`: chép dữ liệu sang thư mục tạm và mở API cho test; `test/devices.test.js`: test route.
- `scripts/check_names.js`: kiểm quy ước tên tệp, đường dẫn API và hàm xử lý route.

## Quy ước code
- Tên tệp JavaScript chữ thường, nối bằng dấu gạch dưới: `device_store.js`; tệp test theo cùng quy ước, ví dụ `devices.test.js`.
- Đường dẫn API chữ thường, nối bằng dấu gạch ngang giữa các từ; ví dụ `/devices/:code/borrow`.
- Tên hàm xử lý route bắt đầu bằng `on` + việc, ví dụ `onListDevices`; viết trong `src/routes/devices.js`, khai báo trong bảng `routes` của `src/server.js`.
- Dùng `normalizeCode` để bỏ khoảng trắng hai đầu và viết hoa mã, `compareCode` để xếp mã theo phần chữ rồi phần số (LT-2 trước LT-10), `sameName` để so tên không phân biệt hoa thường và khoảng trắng thừa, từ `src/lib/text.js`.
- Thành công gọi `reply` ở `src/lib/reply.js`, trả dạng `{ "ok": true, "data": ... }`; lỗi gọi `replyError`, trả dạng `{ "ok": false, "code", "message" }`.

## Không được làm
- Không sửa tay `data/devices.json` hoặc để code ghi vào đó khi thử (đây là sổ mượn thật; test dùng bản sao ở thư mục tạm).
- Không viết lại chức năng của `normalizeCode`, `compareCode`, `sameName`; gọi hàm có sẵn trong `src/lib/text.js` (giữ thống nhất cách xử lý mã và tên).
- Không sửa `scripts/check_names.js` để vượt kiểm tra; sửa tên vi phạm (script là luật chung của nhóm).
- Không cài thêm gói npm (repo dùng Node thuần, không phụ thuộc gói ngoài).
- Không tự commit thay Nam (Nam cần đọc diff rồi mới commit).
