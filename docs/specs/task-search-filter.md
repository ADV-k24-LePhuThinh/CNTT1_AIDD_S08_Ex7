# Tìm kiếm và lọc GET /tasks

## User story

Là người dùng màn hình Việc của nhóm, tôi muốn tìm một phần tên việc và kết hợp các bộ lọc để chuẩn bị danh sách theo từng người cho buổi họp tuần.

## Hợp đồng

Tất cả tham số đều tùy chọn, mỗi tên chỉ xuất hiện một lần. Kiểm tra toàn bộ đầu vào trước khi lấy giao các điều kiện. Sai tên, lặp hoặc sai giá trị trả HTTP 400 với error.code là INVALID_QUERY và error.message giải thích lỗi.

- `q` tìm chuỗi con trong title. Chuẩn hóa cả hai vế về chữ thường, bỏ dấu tiếng Việt kể cả đ thành d, cắt trắng hai đầu và gom khoảng trắng liên tiếp thành một. Chuỗi rỗng sau chuẩn hóa bỏ riêng điều kiện tìm.
- `done` nhận đúng true hoặc false. `assignee_id` là chuỗi chữ số biểu diễn số nguyên dương an toàn, không có người khớp thì trả mảng rỗng.
- `due_from` và `due_to` là ngày lịch hợp lệ YYYY-MM-DD, dùng riêng hoặc cùng nhau, tính cả hai đầu. Ngày bắt đầu sau ngày kết thúc là lỗi. Có bất kỳ biên nào thì loại due_date null.

## Tiêu chí chấp nhận

Dùng data/tasks.json gốc. Các số trong ngoặc vuông chỉ ID theo thứ tự trả về. Mỗi phần tử phải giữ nguyên id, title, assignee_id, due_date và done cùng giá trị gốc.
- `node scripts/try-request.js GET "/tasks"` → HTTP 200, mảng việc có id [#1,#2,#3,#4,#5,#6]
- `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, mảng việc có id [#1,#2,#3,#4,#5,#6]
- `node scripts/try-request.js GET "/tasks?q=++"` → HTTP 200, mảng việc có id [#1,#2,#3,#4,#5,#6]
- `node scripts/try-request.js GET "/tasks?q=+DANG++NHAP+"` → HTTP 200, mảng việc có id [#1,#5]
- `node scripts/try-request.js GET "/tasks?q=đăng"` → HTTP 200, mảng việc có id [#1,#5]
- `node scripts/try-request.js GET "/tasks?q=xyz"` → HTTP 200, mảng rỗng []
- `node scripts/try-request.js GET "/tasks?done=true"` → HTTP 200, mảng việc có id [#1]
- `node scripts/try-request.js GET "/tasks?done=false"` → HTTP 200, mảng việc có id [#2,#3,#4,#5,#6]
- `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, mảng việc có id [#2,#3]
- `node scripts/try-request.js GET "/tasks?assignee_id=999"` → HTTP 200, mảng rỗng []
- `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, mảng việc có id [#3,#6]
- `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, mảng việc có id [#1,#2]
- `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-14"` → HTTP 200, mảng việc có id [#3]
- `node scripts/try-request.js GET "/tasks?q=dang&done=false&assignee_id=3&due_from=2026-12-07&due_to=2026-12-13"` → HTTP 200, mảng việc có id [#5]
- `node scripts/try-request.js GET "/tasks?q=&done=true"` → HTTP 200, mảng việc có id [#1]
- `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400 INVALID_QUERY
- `node scripts/try-request.js GET "/tasks?assignee_id=0"` → HTTP 400 INVALID_QUERY
- `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400 INVALID_QUERY
- `node scripts/try-request.js GET "/tasks?due_to="` → HTTP 400 INVALID_QUERY
- `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-13"` → HTTP 400 INVALID_QUERY
- `node scripts/try-request.js GET "/tasks?dnoe=true"` → HTTP 400 INVALID_QUERY
- `node scripts/try-request.js GET "/tasks?q=a&q=b"` → HTTP 400 INVALID_QUERY

- `npm run check` → 0 lỗi, tất cả test đều qua.

## Ngoài phạm vi

- Không tìm theo tên người hoặc xây dựng giao diện app.
- Không sắp xếp lại, phân trang hoặc thay đổi dữ liệu.
