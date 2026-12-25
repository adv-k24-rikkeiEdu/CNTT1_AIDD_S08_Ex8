# Bài 8 · So sánh hai kế hoạch cho GET /tasks

Bản tham khảo do Codex soạn. Cột “Plan tự viết” giữ nhãn của công cụ và chỉ [kế hoạch A](docs/own-plan.md) do Codex lập từ [đặc tả](docs/specs/task-search-filter.md). Cột còn lại là [kế hoạch B](docs/plans/task-search-filter.md) chép nguyên bản dự phòng `starter/fallback/agent-plan.md`. Người học cần tự thực hiện phần AI-0.

## 1. Bảng số liệu

Số đo từ `node check.mjs compare-plans` trên hai phiên bản đã lưu trong Git.

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 5 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 5 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 19/19 | 16/19 |
| Số dòng của plan | 149 | 160 |

## 2. Từng điểm khác nhau

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Tìm lỗi chuẩn hóa chữ | A · Task 2 “Khớp cụm từ tiếng Việt trên tiêu đề” và B · Task 1 “Chuẩn hóa chữ để tìm” | B dễ khoanh vùng lỗi hơn. Gọi riêng `foldText` với “Đặt phòng họp” phải ra `dat phong hop`. Nếu chữ đ chưa đổi, có thể sửa ngay trước khi nối route. A gọi qua HTTP nên cần kiểm thêm bước đọc truy vấn. |
| Kiểm mã thành viên không tồn tại | A · Task 3 “Kết hợp người phụ trách với tên và trạng thái” và B · Task 3 “Lọc danh sách việc” | A kiểm trực tiếp `assignee_id=9` phải trả 200 và `[]`. B thử người số 3 cùng trạng thái chưa xong. Ca đó vẫn qua nếu API trả nhầm 400 khi người không tồn tại. |
| Kiểm khoảng hạn | A · Task 4 “Xét hai biên hạn và loại việc chưa có hạn” và B · Task 3 “Lọc danh sách việc” | A có thêm ca chỉ gửi `due_from=2026-12-14`, phải còn #3 và #6. B thử khoảng đủ hai cận và chỉ cận cuối. Nếu code chỉ xét cận đầu khi có cận cuối, hai ca của B vẫn qua. |
| Kiểm tra sau khi thay đổi route | A · Task 5 “Ghi hợp đồng API và kiểm tra không ghi dữ liệu” và B · Task 4 “Nối vào GET /tasks và cập nhật docs/api.md” | A dự kiến thêm test tự động so sánh nội dung trước và sau từng lần đọc. B dùng các lệnh gọi thử và giữ 6 test cũ, thuận tiện để đọc nhanh kết quả khi duyệt diff. |

**Đọc số đo.** Ba tiêu chí công cụ chưa nhận ra ở B là 1, 2 và 13. Với hai tiêu chí đầu, Task 4 của B đã thử `q=  ĐĂNG   nhap `, gộp chữ hoa, thiếu dấu và khoảng trắng vào một truy vấn. Công cụ so chuỗi tham số nên không nhận đủ hai ví dụ riêng. Riêng tiêu chí 13 thực sự thiếu một lệnh cho mã người không tồn tại. Số đo phản ánh nội dung tài liệu, chưa chứng minh API đã chạy đúng.

## 3. Kết luận

- Kế hoạch A chia thành 5 task, nhiều hơn B một task vì tách kiểm tra ngày đến hạn khỏi lọc thành viên.
- Cả 4 task của B đều có kết quả mong đợi và không có tham chiếu ngược thứ tự, nên có thể kiểm riêng hàm xử lý chữ ngay từ đầu.
- Mức 19/19 của A so với 16/19 của B cho thấy A thuận tiện hơn khi cần đối chiếu từng lệnh với đặc tả.
- Lần sau mình sẽ giữ các lệnh của cả 19 tiêu chí và thêm một phép thử riêng cho chữ đ như Task 1 của B để tìm lỗi nhanh hơn.
