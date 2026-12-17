# Nhắc nộp quỹ tháng

## User story

Là người giữ quỹ, chị Linh muốn xem trên màn hình ai chưa nộp đủ và mỗi người còn thiếu bao nhiêu, để nhắn nhắc riêng trước ngày 05 tháng sau.

## Tiêu chí chấp nhận

Chạy lệnh riêng `node src/app.js unpaid <YYYY-MM>` từ thư mục `group-fund` với sổ và danh sách thành viên hiện có. Mức quỹ mỗi người mỗi tháng là `MONTHLY_DUES` (100.000 đ). Mỗi đoạn kết quả trong dấu nháy ngược là một dòng, theo đúng thứ tự. Thành công chỉ in ra stdout, lỗi chỉ in ra stderr.

1. In theo thứ tự và tên trong danh sách thành viên. Nam chưa nộp, Hà nộp 50.000 đ nên còn thiếu một nửa mức quỹ. `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Cộng hai lần nộp 50.000 đ của Bình trong tháng. samePerson nhận ra “bình ” và “Bình” là cùng một người nên Bình đã đủ. `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
3. Chỉ cộng khoản dương. Linh nộp 150.000 đ, khoản chi 120.000 đ không làm Linh thiếu quỹ. `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
4. Chỉ xét thành viên có active bằng true khi chạy lệnh. An đã rời nhóm nên không có tên. `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
5. Mọi thành viên đang hoạt động đều nộp đủ. `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
6. Tháng chưa có khoản nộp dương chỉ in thông báo. `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
7. Thiếu tháng. `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
8. Tháng ngoài khoảng 01–12. `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
9. Tháng thiếu chữ số. `node src/app.js unpaid 2026-1` → `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
10. Lệnh chỉ đọc. Trước và sau các lần chạy, `git status --short --untracked-files=all -- data/` không in dòng nào → mã thoát 0.
11. Giữ nguyên phần cũ. `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0. `npm test` → cả 6 test cũ đều qua, `# fail 0` → mã thoát 0.

## Ngoài phạm vi

- Gửi tin nhắn nhắc nộp quỹ.
- Ghi hoặc sửa sổ quỹ và danh sách thành viên trong `data/`.
- Chuyển tiền nộp dư sang tháng sau.
- Tính nghĩa vụ nộp quỹ theo ngày vào hoặc rời nhóm.
- Xây dựng giao diện web.
