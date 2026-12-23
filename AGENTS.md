# Quy ước dự án device-api

## Lệnh

- `npm start`: chạy API mượn thiết bị (mặc định tại http://localhost:3000/devices).
- `npm test`: chạy toàn bộ bộ test trong `test/*.test.js`.
- `npm run check`: chạy lệnh kiểm đầy đủ của nhóm (gồm test và kiểm quy ước tên); bắt buộc phải qua lệnh này (mã thoát 0) trước khi báo xong.
- `node scripts/check_names.js`: chạy riêng kiểm tra quy ước tên tệp, đường dẫn route và tên hàm xử lý.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo máy chủ HTTP (`createServer`) và khai báo bảng `routes` (đường dẫn cố định đặt trước đường dẫn có tham số).
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm dùng chung chuẩn hóa mã, xếp mã và so tên người (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON kết quả, trả lỗi và đọc thân yêu cầu (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý route.
- `test/`: các tệp kiểm thử (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`).
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.

## Quy ước code

- Tên tệp chữ thường nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`; tệp test cũng theo dạng chữ thường gạch dưới kết thúc bằng `.test.js`, ví dụ `devices.test.js`.
- Đường dẫn route chữ thường nối bằng dấu gạch ngang (`-`), không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`.
- Tên hàm xử lý route bắt đầu bằng `on` + hành động, ví dụ `onListDevices`; các hàm xử lý route thiết bị viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp mã (ví dụ LT-2 đứng trước LT-10) và so tên người bắt buộc dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm mới trùng chức năng.
- Trả kết quả gọi `reply` dạng `{ "ok": true, "data": ... }` và trả lỗi gọi `replyError` dạng `{ "ok": false, "code": "...", "message": "..." }` từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để mã thử nghiệm ghi vào `data/devices.json` vì đây là sổ mượn thiết bị thật của nhóm (bộ test đã tự sao chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` để lách lỗi vì đây là luật kiểm tên chung của nhóm; khi báo sai phải sửa lại tên trong mã nguồn.
- Không cài thêm gói npm ngoài (`npm install`) vì dự án chỉ dùng mô-đun có sẵn của Node để giữ gọn nhẹ và không phụ thuộc bên ngoài.
- Không tự `git commit` hay commit thay Nam vì Nam cần tự đọc diff và rà soát thay đổi trước khi commit.
