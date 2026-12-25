**Spec:** `docs/specs/task-search-filter.md`

# Kế hoạch A · Lọc việc trên màn hình di động

Đây là bản tham khảo do Codex viết theo đặc tả có sẵn. Bài cá nhân yêu cầu người học tự viết kế hoạch đầu tiên. Các lệnh dưới đây dành cho giai đoạn triển khai, chạy ở thư mục gốc repo.

Mỗi task bắt đầu bằng một ca có thể phát hiện lỗi. Dùng `startApp` trên dữ liệu riêng cho test tự động. Mã #n trong kết quả thử là đối tượng đủ trường, theo thứ tự tệp gốc.

### Task 1: Chặn truy vấn sai trước khi đọc danh sách

**Files:**
- Create `src/utils/list-filters.js`
- Modify `src/routes/tasks.js`
- Create `test/list-validation.test.js`

**Interfaces:**
- Consumes: `URLSearchParams` của route, `parseFlag`, `parseId`, `isValidDate` và `sendError`.
- Produces: `readFilters` trả tập điều kiện có kiểu hoặc báo lỗi, route chuyển lỗi thành `400 INVALID_QUERY`.

- [ ] **Step 1**. Thêm test cho tên sai, mã rỗng, ngày giả và khoảng ngược. Đưa vào một truy vấn đồng thời có q không khớp và ngày sai để phát hiện trả nhầm mảng rỗng.
- [ ] **Step 2**. Chỉ chấp nhận q, done, assignee_id, due_from, due_to. Phân biệt vắng mặt với rỗng bằng `has`. Dùng ba hàm phân tích có sẵn, so sánh hai cận đã hợp lệ.
- [ ] **Step 3**. Gọi `readFilters` trước `readTasks`. Giữ nguyên lọc done và phản hồi mảng khi không truyền tham số.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 14)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 15)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 16)

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 17)

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 18)

Run: `node scripts/try-request.js GET /tasks`  
Expected: HTTP 200, đủ sáu việc. (AC 19)

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 19)

### Task 2: Khớp cụm từ tiếng Việt trên tiêu đề

**Files:**
- Modify `src/utils/list-filters.js`
- Modify `src/routes/tasks.js`
- Create `test/title-search.test.js`

**Interfaces:**
- Consumes: Task 1 cung cấp q hợp lệ. `cleanTitle` gộp khoảng trắng và trả null nếu tên trống.
- Produces: `searchKey` sinh chuỗi so sánh. `matchesFilters` xét done và q trên từng việc.

- [ ] **Step 1**. Thử tên có Đ hoa, ký tự dấu tổ hợp và khoảng trắng giữa cụm từ. Giữ bản đối chiếu của tên gốc.
- [ ] **Step 2**. Dùng `cleanTitle` với chuỗi dự phòng rỗng, đổi chữ thường, tách dấu NFD, bỏ dấu tổ hợp rồi đổi đ thành d ở cả tên và q.
- [ ] **Step 3**. Tính khóa tìm một lần trước vòng lọc. Dùng phép chứa chuỗi với title, bỏ qua q rỗng. Không ghi tên đã chuẩn hóa vào kết quả.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`  
Expected: HTTP 200, việc #1, #5. (AC 1)

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`  
Expected: HTTP 200, việc #1, #5. (AC 2)

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`  
Expected: HTTP 200, việc #1, #5. (AC 3)

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`  
Expected: HTTP 200, việc #4. (AC 4)

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`  
Expected: HTTP 200, việc #1, #5. (AC 5)

Run: `node scripts/try-request.js GET "/tasks?q="`  
Expected: HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6 như `GET /tasks`. (AC 6)

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`  
Expected: HTTP 200, `[]`. (AC 7)

### Task 3: Kết hợp người phụ trách với tên và trạng thái

**Files:**
- Modify `src/utils/list-filters.js`
- Create `test/assignee-search.test.js`

**Interfaces:**
- Consumes: Task 1 trả mã số dương. Task 2 có `matchesFilters`.
- Produces: Điều kiện thành viên kết hợp bằng phép VÀ với q và done.

- [ ] **Step 1**. Tạo hai việc cùng thành viên, khác trạng thái, và một việc trùng tên của thành viên khác.
- [ ] **Step 2**. Chỉ so sánh mã khi có bộ lọc. Không gọi kiểm tra người nhận như lúc tạo việc. Mã chưa có việc trả về mảng rỗng.
- [ ] **Step 3**. Thử riêng done=false để bắt trường hợp code bỏ nhầm giá trị false.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`  
Expected: HTTP 200, việc #1, #5. (AC 8)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`  
Expected: HTTP 200, việc #5. (AC 9)

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`  
Expected: HTTP 200, việc #3. (AC 10)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`  
Expected: HTTP 200, `[]`. (AC 13)

### Task 4: Xét hai biên hạn và loại việc chưa có hạn

**Files:**
- Modify `src/utils/list-filters.js`
- Create `test/due-search.test.js`

**Interfaces:**
- Consumes: Task 1 đã xác nhận từng mốc. Task 3 đã có phép giao điều kiện.
- Produces: `matchesFilters` hỗ trợ một hoặc hai cận ngày, giữ nguyên thứ tự đầu vào.

- [ ] **Step 1**. Tạo ca có hạn đúng ngày đầu, đúng ngày cuối, giữa khoảng và một việc hạn null. Đặt việc giữa khoảng ở cuối danh sách.
- [ ] **Step 2**. Chỉ khi có cận mới loại null. So sánh các chuỗi YYYY-MM-DD với từng mốc được gửi, chấp nhận bằng. Thêm ca chỉ có ngày đầu để kiểm tính đối xứng.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`  
Expected: HTTP 200, việc #2, #3, #5. (AC 11)

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`  
Expected: HTTP 200, việc #1, #2, #3, #5, #6 (việc #4 chưa có hạn). (AC 12)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`  
Expected: HTTP 200, việc #3, #6. (Bổ sung)

### Task 5: Ghi hợp đồng API và kiểm tra không ghi dữ liệu

**Files:**
- Modify `docs/api.md`
- Create `test/list-contract.test.js`

**Interfaces:**
- Consumes: Task 4 đã ghép các điều kiện trên GET /tasks.
- Produces: Bảng API cho Hà, test so sánh phản hồi và dữ liệu trước, sau mỗi lần đọc.

- [ ] **Step 1**. Ghi tên, giá trị hợp lệ, quy tắc chuỗi rỗng, hạn null và mã lỗi vào dòng GET /tasks. Thêm ví dụ tìm việc chưa xong trong tuần.
- [ ] **Step 2**. Kiểm tra sâu mảng trả về trên bản sao. Dùng `readTasks()` xác nhận cả truy vấn hợp lệ và sai đều không thay đổi dữ liệu. Đóng app khi kết thúc.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20"`  
Expected: HTTP 200, việc #3. (Kết hợp)

Run: `npm run check`  
Expected: Kiểm tên 0 lỗi, tất cả test qua, 0 thất bại. (AC 19)

Run: `git status --short data/`  
Expected: Không in dòng nào. (AC 19)
