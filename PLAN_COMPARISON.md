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

### Đối chiếu từng lệnh HTTP

Đặc tả có 19 tiêu chí nhưng có 20 lệnh GET vì tiêu chí cuối kiểm cả danh sách gốc lẫn `done=maybe`. Khi tìm nguyên văn từng lệnh GET trong tài liệu, kế hoạch A có 20/20, kế hoạch B có 5/20. Bảng chính ở trên vẫn dùng số của `compare-plans` vì công cụ tìm tên và giá trị tham số trong văn bản, kể cả trong ví dụ kiểm tra hàm.

| Tiêu chí | Cách A kiểm | Cách B kiểm | Ý nghĩa khi đọc kết quả |
|---|---|---|---|
| 1–5 | Task 2 gọi API năm lần, mỗi lần thay đổi cách nhập | Task 1 thử `foldText`, Task 3 thử `filterTasks` và Task 4 gọi API bằng một chuỗi gộp | Nếu chuỗi gộp thất bại, tách từng biến thể để xác định lỗi do dấu hay khoảng trắng |
| 6–7 | Task 2 gửi ô rỗng và từ khóa không khớp | Task 3 thử ô rỗng trên hàm, Task 4 gọi API với từ khóa không khớp | Hai kết quả phải khác nhau, một bên đủ sáu việc, một bên mảng rỗng |
| 8–10 | Task 3 thêm lần lượt người, trạng thái và tên | Task 3 thử người đi cùng trạng thái. Task 4 có lệnh GET đúng tiêu chí 10 | Thử thêm riêng mã 3 để phát hiện vô tình mặc định `done=false` |
| 11–12 | Task 4 gọi API với hai mốc và từng mốc riêng | Task 3 thử hai mốc và mốc cuối. Task 4 có GET đúng tiêu chí 11 | Xem #4 có bị loại khi chỉ truyền ngày cuối hay không |
| 13 | Task 3 gọi API với mã 9 | Chưa có ví dụ cho mã hợp lệ nhưng không tồn tại | Đây là lệnh nên bổ sung đầu tiên cho B |
| 14–18 | Task 1 kiểm mã lỗi qua HTTP | Task 2 chủ yếu kiểm hàm phân tích. Task 4 kiểm đường dẫn gõ nhầm ở tiêu chí 18 | Hà cần mã lỗi trên phản hồi HTTP, nên kiểm cả bước chuyển lỗi của hàm thành `INVALID_QUERY` |
| 19 | Task 1 kiểm hai yêu cầu cũ. Task 5 kiểm test và dữ liệu | Task 4 kiểm `done=maybe`, chạy test và xem trạng thái Git | Gọi thêm `GET /tasks` để kiểm danh sách đầy đủ sau khi nối route |

### Ba lệnh nên bổ sung cho kế hoạch B

Chạy từ thư mục repo sau khi triển khai. Đây là kết quả mong đợi theo đặc tả.

| Tiêu chí | Lệnh | Kết quả |
|---|---|---|
| 1 | `node scripts/try-request.js GET "/tasks?q=đăng nhập"` | HTTP 200, #1 và #5 |
| 2 | `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` | HTTP 200, #1 và #5 |
| 13 | `node scripts/try-request.js GET "/tasks?assignee_id=9"` | HTTP 200, `[]` |

## 3. Kết luận

- Kế hoạch A chia thành 5 task, nhiều hơn B một task vì tách kiểm tra ngày đến hạn khỏi lọc thành viên.
- Cả 4 task của B đều có kết quả mong đợi và không có tham chiếu ngược thứ tự, nên có thể kiểm riêng hàm xử lý chữ ngay từ đầu.
- Mức 19/19 của A so với 16/19 của B cho thấy A thuận tiện hơn khi cần đối chiếu từng lệnh với đặc tả.
- Lần sau mình sẽ giữ các lệnh của cả 19 tiêu chí và thêm một phép thử riêng cho chữ đ như Task 1 của B để tìm lỗi nhanh hơn.
