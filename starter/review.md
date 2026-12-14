# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | tests 11, pass 11, fail 0 |
| `npm run check` | pass 11, fail 0; Sai tên tệp: src/routes/checkList.js; Sai tên tệp: test/checkList.test.js; Sai đường dẫn route: GET /devices/checkList; Sai tên hàm xử lý: getCheckList cho GET /devices/checkList; Kiểm tên: 4 chỗ sai. (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase, phải là `check_list.js` | #6: tên tệp chữ thường, nối bằng dấu `_` | `npm run check` → "Sai tên tệp: src/routes/checkList.js" |
| Tên tệp `test/checkList.test.js` dùng camelCase, phải là `check_list.test.js` | #6: tên tệp chữ thường, nối bằng dấu `_` | `npm run check` → "Sai tên tệp: test/checkList.test.js" |
| Đường dẫn route `GET /devices/checkList` dùng camelCase, phải là `/devices/check-list` | #7: đường dẫn API chữ thường, nối bằng dấu `-` | `npm run check` → "Sai đường dẫn route: GET /devices/checkList" |
| Tên hàm xử lý `getCheckList` không bắt đầu bằng `on`, phải là `onCheckList` | #8: hàm xử lý route đặt tên `on` + việc | `npm run check` → "Sai tên hàm xử lý: getCheckList" |
| Hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng với `normalizeCode` trong `src/lib/text.js` | #4: cần thì gọi hàm có sẵn, đừng viết lại | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng với `compareCode` trong `src/lib/text.js` | #4: cần thì gọi hàm có sẵn, đừng viết lại | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do: `npm run check` báo 4 chỗ sai tên (tệp, route, hàm xử lý) và agent viết thêm 2 hàm (`cleanCode`, `codeOrder`) trùng chức năng với hàm đã có trong `src/lib/text.js` thay vì gọi lại — vi phạm 3 quy ước của nhóm (tin nhắn #4, #6, #7, #8) dù test vẫn xanh.
