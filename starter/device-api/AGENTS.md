# Quy ước repo device-api

## Lệnh

- Chạy test: `npm test`
- Chạy test và kiểm tên: `npm run check`
- Khởi động API (chỉ kiểm tệp có thật, không chạy khi test): `npm start`

## Cấu trúc thư mục

- `data/devices.json`: sổ mượn thật của nhóm, không sửa tay và không để code ghi vào khi thử
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị — `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả kết quả — `reply` (thành công) và `replyError` (lỗi)
- `src/routes/`: mỗi nhóm route một tệp; khai báo vào bảng `routes` của `src/server.js`
- `test/start_server.js`: dùng chung cho mọi tệp test để mở API ở cổng trống
- `scripts/check_names.js`: script kiểm tên tệp, route, hàm — sai thì sửa tên, không sửa script

## Quy ước code

- Tên tệp `.js`: chữ thường, nối bằng dấu gạch dưới (`device_store.js`, `check_list.js`)
- Đường dẫn API: chữ thường, nối bằng dấu gạch ngang (`/devices/:code/borrow`, `/devices/check-list`)
- Hàm xử lý route: bắt đầu bằng `on` + tên việc (`onListDevices`, `onCheckList`)
- Chuẩn hóa mã thiết bị: gọi `normalizeCode` từ `src/lib/text.js`, không viết lại
- Xếp mã thiết bị: gọi `compareCode` từ `src/lib/text.js`, không viết lại
- Trả kết quả: gọi `reply`; trả lỗi: gọi `replyError` — cả hai từ `src/lib/reply.js`

## Không được làm

- Không sửa `data/devices.json` bằng tay hoặc để code ghi vào khi thử: đây là sổ mượn thật
- Không cài thêm gói npm: repo chỉ dùng Node thuần
- Không tự commit thay Nam: Nam đọc diff rồi mới commit
- Không sửa `scripts/check_names.js` để qua kiểm: sai tên thì sửa tên
- Không viết lại hàm đã có trong `src/lib/text.js` hay `src/lib/reply.js`: gọi hàm có sẵn
