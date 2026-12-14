# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | Mã thoát 0; `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua). |
| `npm run check` | Mã thoát 1; phần test vẫn `# tests 11`, `# pass 11`, `# fail 0`; sau đó báo `Sai tên tệp: src/routes/checkList.js (chữ thường, nối bằng dấu _)`; `Sai tên tệp: test/checkList.test.js (chữ thường, nối bằng dấu _)`; `Sai đường dẫn route: GET /devices/checkList (chữ thường, nối bằng dấu -)`; `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList (bắt đầu bằng on)`; `Kiểm tên: 4 chỗ sai.` |

Đã chạy `git log --oneline`: còn đúng hai commit `671b810` và `60851ea`. Đọc `git show 671b810` và `package.json`: lệnh `npm run all` ở tin 2 đã bỏ; lệnh kiểm hiện tại là `npm run check`. Tin 4 và 9 dùng đường dẫn cũ: các hàm đã chuyển sang `src/lib/`, `upperCode` đổi thành `normalizeCode` (tin 10 dẫn tới commit này).

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp `src/routes/checkList.js` dùng chữ hoa giữa tên; quy ước tên tệp chữ thường nối bằng gạch dưới. | 6 | `npm run check` báo sai tên tệp; đọc `src/routes/checkList.js`. |
| Tệp `test/checkList.test.js` cũng dùng chữ hoa giữa tên; tệp test phải theo cùng quy ước. | 6 | `npm run check` báo sai tên tệp; đọc `test/checkList.test.js`. |
| Route `GET /devices/checkList` chứa chữ hoa; đường dẫn API phải chữ thường, nối bằng gạch ngang. | 7 | `npm run check` báo sai đường dẫn; `git diff` cho thấy route mới trong `src/server.js`. |
| Hàm xử lý `getCheckList` không có tiền tố `on` + việc. | 8 | `npm run check` báo sai tên hàm; đọc định nghĩa và export trong `src/routes/checkList.js`, cùng bảng `routes` trong `src/server.js`. |
| Hàm xử lý `getCheckList` được viết ở `src/routes/checkList.js`, thay vì `src/routes/devices.js` theo quy ước; phần khai báo trong bảng `routes` đã có. | 8 | Đọc hai tệp route và `git diff` của `src/server.js`; lệnh kiểm tên không phát hiện lỗi vị trí này. |
| Hàm mới `cleanCode` trùng mục đích chuẩn hóa mã với `normalizeCode` có sẵn trong `src/lib/text.js`, nhưng không gọi hàm chung. Hai cách xử lý còn lệch nhau: `cleanCode` xóa mọi khoảng trắng, `normalizeCode` chỉ bỏ khoảng trắng hai đầu. | 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js`; `git show 671b810` xác nhận đổi tên `upperCode` thành `normalizeCode` và chuyển thư mục. |
| Hàm mới `codeOrder` viết lại việc so phần chữ rồi phần số để xếp mã của `compareCode` trong `src/lib/text.js`, thay vì dùng hàm chung. | 4, 10 | Đọc `codeOrder` và chỗ `.sort(codeOrder)` trong `src/routes/checkList.js`, đối chiếu `compareCode` trong `src/lib/text.js`. |

## Quyết định

Quyết định: Trả lại

Lý do: Test chức năng qua 11/11 nhưng lệnh kiểm đầy đủ thất bại với bốn lỗi đặt tên; đọc mã còn thấy hai hàm viết lại chức năng có sẵn và hàm xử lý route đặt sai tệp. Giữ nguyên bản agent để làm bằng chứng, chưa sửa và chưa commit trong `device-api`.
