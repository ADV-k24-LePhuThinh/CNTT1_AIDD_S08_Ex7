# Nhật ký tìm kiếm và lọc GET /tasks

- Họ tên: Lê Phú Thịnh
- Lớp: CNTT1
- Bản Antigravity: không thấy
- Preset quyền đang dùng: Request Review
- Ngày làm: 25/12/2026

## 1. Nhật ký brainstorm

| STT | Agent hỏi hoặc đề xuất  | Loại | Trích dẫn | Nguồn |
| --- | --- | --- | --- | --- |
| 1 | App dùng kết quả ở đâu? | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó. | Lời Hà |
| 2 | Ô tìm xử lý cách gõ nào? | Câu mở | Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. | Lời Hà |
| 3 | Có tìm tên người không? | Câu mở | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. | Lời chị Linh |
| 4 | Kết hợp bộ lọc thế nào? | Câu mở | Hà: Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn "từ ngày ... đến ngày ...". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. | Lời Hà |
| 5 | Việc không có hạn thì sao? | Câu mở | Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời chị Linh |
| 6 | Xóa ô tìm thì sao? | Câu mở | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. | Lời Hà |
| 7 | Không có kết quả thì sao? | Câu mở | Hà: Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ "Không tìm thấy việc nào". | Lời Hà |
| 8 | Gõ nhầm tham số thì sao? | Câu mở | Hà: App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình. | Lời Hà |
| 9 | Giữ dạng phản hồi nào? | Câu mở | Hà: Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay (mảng việc, mỗi việc đủ các trường), app đang đọc đúng dạng đó. | Lời Hà |
| 10 | Có đổi thứ tự không? | Câu mở | Chị Linh: Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay. | Lời chị Linh |

## 2. Quyết định đã chốt

- Chỉ tìm trong title (lời chị Linh).
- Tìm một phần, bỏ dấu, chuẩn hóa hoa thường và khoảng trắng (lời Hà).
- Lấy giao của các điều kiện (lời Hà).
- Loại việc thiếu hạn khi lọc ngày (lời chị Linh).
- Giữ thứ tự gốc (lời chị Linh).
- Báo lỗi khi sai tên tham số (lời Hà).
- Codex chọn lọc trực tiếp trên mảng thay vì thêm chỉ mục vì kho JSON đã đọc cả danh sách. Dùng hai biên đóng để bao gồm ngày họp và ngày cuối tuần (đề xuất kỹ thuật).

Thử trên bản gốc, `done=maybe` trả 400 INVALID_QUERY, `q=dang` vẫn trả cả 6 việc.

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec docs/specs/task-search-filter.md` lần đầu: 4/7.
- `node check.mjs spec docs/specs/task-search-filter.md` sau sửa: 7/7.

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan docs/plans/task-search-filter.md docs/specs/task-search-filter.md` đạt 7/7.

## 5. Số liệu

| Phần | Lượt gửi cho agent Antigravity | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 10 | 0 | Không |
| Plan | 1 | 0 | Không |
