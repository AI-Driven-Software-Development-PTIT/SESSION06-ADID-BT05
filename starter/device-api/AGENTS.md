## Lệnh

- `npm start`: chạy API tại http://localhost:3000 (chỉ để xem thử, không gửi POST vì sẽ ghi vào dữ liệu thật).
- `npm test`: chạy toàn bộ test trong `test/*.test.js` trên bản sao dữ liệu tạm.
- `npm run check`: chạy toàn bộ test và kiểm tên bằng `scripts/check_names.js`; phải qua lệnh này trước khi báo xong.
- `node scripts/check_names.js`: chỉ kiểm tên tệp, đường dẫn route và tên hàm xử lý route.

## Cấu trúc thư mục

- `src/server.js`: tạo server HTTP qua `createServer`, chứa bảng `routes` (đường dẫn cố định đặt trước đường dẫn có `:code`).
- `src/routes/devices.js`: các hàm xử lý route của thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc ghi dữ liệu qua `readDevices`, `writeDevices`, ưu tiên đường dẫn trong `DEVICE_DATA`.
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON và đọc body dùng chung (`reply`, `replyError`, `readBody`).
- `data/devices.json`: dữ liệu mượn thiết bị thật của nhóm.
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý route.
- `test/`: chứa `test/start_server.js` (chép dữ liệu ra thư mục tạm), `test/devices.test.js` và `test/text.test.js`.

## Quy ước code

- Tên tệp trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới, ví dụ `device_store.js` và `devices.test.js` (không viết `deviceStore.js` hay `device-store.js`).
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng).
- Hàm xử lý route đặt tên bắt đầu bằng `on` kèm việc cần làm, ví dụ `onListDevices`; viết hàm của thiết bị trong `src/routes/devices.js` và khai báo vào bảng `routes` ở `src/server.js`.
- Chuẩn hóa mã, xếp mã và so tên người phải gọi hàm có sẵn trong `src/lib/text.js` là `normalizeCode`, `compareCode` và `sameName`, không viết hàm mới trùng chức năng.
- Trả kết quả thành công gọi `reply` dạng `{ "ok": true, "data": ... }`; trả lỗi gọi `replyError` dạng `{ "ok": false, "code", "message" }` (đều ở `src/lib/reply.js`).

## Không được làm

- Không sửa tay `data/devices.json` và không để code chạy thử ghi vào tệp này vì đây là sổ mượn thật của nhóm (test đã tự chép ra thư mục tạm qua `DEVICE_DATA`).
- Không sửa `scripts/check_names.js` để cho qua kiểm tra vì đây là luật đặt tên chung; khi báo lỗi thì sửa tên trong mã.
- Không cài thêm gói npm vì dự án dùng Node thuần không phụ thuộc ngoài để tránh thêm thư viện và lệch môi trường chạy.
- Không tự `git commit` thay Nam vì Nam cần đọc diff trước khi commit.
