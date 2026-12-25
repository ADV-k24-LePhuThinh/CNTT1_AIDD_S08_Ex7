Spec: docs/specs/task-search-filter.md

# Kế hoạch tìm kiếm và lọc GET /tasks

Các lệnh dưới đây chạy từ gốc todo-api sau khi triển khai từng bước. So sánh toàn bộ đối tượng với dữ liệu gốc theo ID, giữ thứ tự trong tệp.

### Task 1: Khóa hành vi hiện có

**Files:**
- Create: test/task-search-filter.test.js

**Interfaces:**
- Consumes: startApp trong test/test-helpers.js
- Produces: Bộ test nền với kho dữ liệu riêng

1. Dùng startApp kiểm tra mảng gốc, hai trạng thái done và error.code khi cờ sai. Không sửa test cũ.
2. Kiểm tra từng trường hợp sau.

Run: `node scripts/try-request.js GET "/tasks"`
Expected: HTTP 200, mảng việc có id [#1,#2,#3,#4,#5,#6]

Run: `node scripts/try-request.js GET "/tasks?done=true"`
Expected: HTTP 200, mảng việc có id [#1]

Run: `node scripts/try-request.js GET "/tasks?done=false"`
Expected: HTTP 200, mảng việc có id [#2,#3,#4,#5,#6]

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400 INVALID_QUERY


### Task 2: Kiểm tra truy vấn

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Task 1 và parseFlag, parseId, isValidDate
- Produces: Tham số hợp lệ hoặc lỗi 400

1. Trong handleListTasks, chặn khóa lạ và khóa lặp. Kiểm tra số nguyên an toàn, ngày hợp lệ và thứ tự hai biên. Dùng sendError với INVALID_QUERY. Thêm test cho từng nhánh lỗi.
2. Kiểm tra từng trường hợp sau.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=0"`
Expected: HTTP 400 INVALID_QUERY

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400 INVALID_QUERY

Run: `node scripts/try-request.js GET "/tasks?due_to="`
Expected: HTTP 400 INVALID_QUERY

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-13"`
Expected: HTTP 400 INVALID_QUERY

Run: `node scripts/try-request.js GET "/tasks?dnoe=true"`
Expected: HTTP 400 INVALID_QUERY

Run: `node scripts/try-request.js GET "/tasks?q=a&q=b"`
Expected: HTTP 400 INVALID_QUERY


### Task 3: Tìm theo tên

**Files:**
- Modify: src/utils/input.js
- Modify: src/routes/tasks.js
- Modify: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Task 2 và cleanTitle
- Produces: Danh sách khớp q theo thứ tự gốc

1. Dùng cleanTitle, coi null là chuỗi rỗng. Chuyển chữ thường, tách Unicode NFD, bỏ dấu tổ hợp và đổi đ thành d ở cả hai vế. So khớp chuỗi con, giữ nguyên title trả về. Thêm test cho khoảng trắng và tìm không dấu.
2. Kiểm tra từng trường hợp sau.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, mảng việc có id [#1,#2,#3,#4,#5,#6]

Run: `node scripts/try-request.js GET "/tasks?q=++"`
Expected: HTTP 200, mảng việc có id [#1,#2,#3,#4,#5,#6]

Run: `node scripts/try-request.js GET "/tasks?q=+DANG++NHAP+"`
Expected: HTTP 200, mảng việc có id [#1,#5]

Run: `node scripts/try-request.js GET "/tasks?q=đăng"`
Expected: HTTP 200, mảng việc có id [#1,#5]

Run: `node scripts/try-request.js GET "/tasks?q=xyz"`
Expected: HTTP 200, mảng rỗng []

Run: `node scripts/try-request.js GET "/tasks?q=&done=true"`
Expected: HTTP 200, mảng việc có id [#1]


### Task 4: Kết hợp các bộ lọc

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Task 3 và giá trị đã kiểm tra ở Task 2
- Produces: Mảng thỏa mọi bộ lọc

1. So sánh ID dạng số. Khi có biên ngày, loại hạn null rồi so sánh chuỗi ISO bao gồm cả hai đầu. Kết hợp với done và q bằng AND. Thêm test cho ngày trùng và ID không tồn tại.
2. Kiểm tra từng trường hợp sau.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, mảng việc có id [#2,#3]

Run: `node scripts/try-request.js GET "/tasks?assignee_id=999"`
Expected: HTTP 200, mảng rỗng []

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, mảng việc có id [#3,#6]

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, mảng việc có id [#1,#2]

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-14"`
Expected: HTTP 200, mảng việc có id [#3]

Run: `node scripts/try-request.js GET "/tasks?q=dang&done=false&assignee_id=3&due_from=2026-12-07&due_to=2026-12-13"`
Expected: HTTP 200, mảng việc có id [#5]


### Task 5: Cập nhật hợp đồng API

**Files:**
- Modify: docs/api.md

**Interfaces:**
- Consumes: Task 4
- Produces: Bảng API cho Hà

1. Ghi đủ năm tham số, quy tắc giá trị rỗng, mã lỗi và ví dụ lọc tuần vào dòng GET /tasks và phần chú thích.
2. Kiểm tra từng trường hợp sau.

Run: `npm run check`
Expected: 0 lỗi, tất cả test đều qua.

