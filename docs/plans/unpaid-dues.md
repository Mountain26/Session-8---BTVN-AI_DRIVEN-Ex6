# Kế hoạch triển khai lệnh unpaid

**Spec:** `docs/specs/unpaid-dues.md`

Chị Linh dùng danh sách trên màn hình để nhắc riêng từng người trước ngày 05 tháng sau.

## Quy tắc chung

- Dùng Node 22 và CommonJS. Không cài thêm gói npm. Chỉ đọc `data/`.
- Chạy từ thư mục `group-fund`. Các dòng kết quả trong dấu nháy ngược phải khớp nguyên văn và đúng thứ tự.
- Cuối mỗi task, chạy `npm test` và yêu cầu mọi test qua, mã thoát 0. Dừng để Nam đọc diff và tự commit trước khi tiếp tục.

### Task 1: Tính số tiền còn thiếu của từng thành viên

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` từ `src/ledger.js` và `samePerson` từ `src/people.js`.
- Produces: `duesSummary(entries, members, month)` trả về `{ hasPayments, owing }`. Mỗi phần tử của `owing` có `name` và `missing` tính bằng đồng.

- [ ] Kiểm tra dữ liệu trước khi chạy. Nếu có thay đổi, dừng và báo Nam.
Run: `git status --short --untracked-files=all -- data/`
Expected: Không in dòng nào → mã thoát 0.

- [ ] Lọc tháng bằng đối tượng do `parseMonth` trả về, chỉ giữ khoản dương. Xác định `hasPayments` trước khi đối chiếu thành viên. Nếu tháng không có khoản nộp, trả danh sách trống.
- [ ] Duyệt theo thứ tự thành viên có `active === true`. Cộng các khoản cùng tên theo `samePerson`. Chỉ giữ số thiếu dương so với `MONTHLY_DUES`, lấy tên từ danh sách thành viên. Xuất hàm bằng CommonJS.

Run: `node -e "const l=require('./src/ledger'); console.log(JSON.stringify(require('./src/dues').duesSummary(l.loadEntries(),l.loadMembers(),require('./src/month').parseMonth('2026-11'))))"`
Expected: `{"hasPayments":true,"owing":[{"name":"Nam","missing":100000},{"name":"Hà","missing":50000}]}` → mã thoát 0.

### Task 2: Soạn các dòng in cho tháng hợp lệ

**Files:**
- Modify: `src/dues.js`

**Interfaces:**
- Consumes: `duesSummary` từ task 1, `monthLabel` từ `src/month.js`, `vnd` từ `src/format.js` và `MONTHLY_DUES`.
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] Ưu tiên thông báo chưa có khoản nộp khi `hasPayments` là false, kể cả tháng chỉ có khoản chi. Nếu có khoản nộp và danh sách thiếu trống, trả dòng đã nộp đủ.
- [ ] Khi có người thiếu, tạo tiêu đề theo số người và mức quỹ, rồi mỗi người một dòng. Dùng `monthLabel` cho tháng và `vnd` cho cả mức quỹ lẫn số thiếu. Xuất hàm cùng với `duesSummary`.

Run: `node -e "const l=require('./src/ledger'); console.log(...require('./src/dues').unpaidLines(l.loadEntries(),l.loadMembers(),require('./src/month').parseMonth('2026-10')))"`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.

### Task 3: Nối lệnh và kiểm tra đối số tháng

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth`, `loadEntries`, `loadMembers` và `unpaidLines` từ task 2.
- Produces: `node src/app.js unpaid <YYYY-MM>` với mã thoát 0 hoặc 1.

- [ ] Trong `main`, nhận diện lệnh mới trước nhánh lệnh lạ. Kiểm tra thiếu tháng trước khi gọi `parseMonth`. Nếu thiếu hoặc sai, dùng `console.error` đúng một lần, trả 1 trước khi đọc dữ liệu. Giữ cách đặt `process.exitCode` hiện có.
- [ ] Với tháng hợp lệ, chuyển kết quả của `loadEntries()`, `loadMembers()` và tháng đã đọc cho `unpaidLines`. In từng dòng bằng `console.log` rồi trả 0. Giữ nguyên nhánh `total`.

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.

Run: `node src/app.js unpaid 2026-1`
Expected: `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.

### Task 4: Đối chiếu báo cáo với sổ và kiểm tra hồi quy

**Files:**
- Read: `src/app.js`, `src/dues.js`, `data/ledger.json`, `data/members.json`

**Interfaces:**
- Consumes: hai lệnh `unpaid` và `total` trong `src/app.js`.
- Produces: kết quả kiểm tra stdout, stderr, mã thoát và trạng thái dữ liệu để Nam duyệt.

- [ ] Dùng cùng một lần chạy tháng 11 cho tiêu chí 1–4. Kiểm tra thứ tự Nam rồi Hà, số tiền và việc không in Bình, Linh, An. Đối chiếu thêm hai tháng chỉ có một dòng kết quả.

Run: `node src/app.js unpaid 2026-11`
Expected: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.

- [ ] Kiểm tra lệnh cũ, bộ test và dữ liệu sau khi chạy.

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.

Run: `npm test`
Expected: Cả 6 test cũ đều qua, `# fail 0` → mã thoát 0.

Run: `git status --short --untracked-files=all -- data/`
Expected: Không in dòng nào → mã thoát 0.
