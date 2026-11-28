# Thư viện hình ảnh giao diện — Mâm Xanh

Toàn bộ ảnh dưới đây là ảnh chụp màn hình thật của ứng dụng Frontend kết nối Backend và SQL Server (không sử dụng ảnh tạo sinh bằng AI). Mỗi ảnh đều ghi rõ route, vai trò đăng nhập, điều kiện môi trường và giới hạn bằng chứng.

## 1. Trang giới thiệu (`/`) — Guest

![Trang chủ Mâm Xanh](screenshots/desktop/home.png)

- **Route / Actor:** `/`, Guest (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Chụp trên stack Docker Compose `mamxanh-dev` (Frontend, Backend, SQL Server healthy) sau khi build mã nguồn mới nhất.

## 2. Khám phá công thức (`/kham-pha`) — Guest

![Khám phá công thức Mâm Xanh](screenshots/desktop/explore.png)

- **Route / Actor:** `/kham-pha`, Guest (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Tải dữ liệu công thức seed từ Backend API (`/api/v1/recipes/discovery` HTTP 200) cùng bộ lọc trường phái ăn chay, thể loại món, thời gian và nguyên liệu. Một số công thức seed chưa cấu hình URL ảnh nên hiển thị thẻ giữ chỗ.

## 3. Trang chủ thành viên (`/trang-chu`) — Customer seed

![Trang chủ thành viên Mâm Xanh](screenshots/desktop/member-home.png)

- **Route / Actor:** `/trang-chu`, Customer seed (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Sau khi đăng nhập bằng tài khoản `demo-customer@mamxanh.local`; hiển thị thanh tìm kiếm nguyên liệu, bộ lọc chế độ ăn, lối tắt góc bếp và các thẻ điều hướng lịch ăn/dinh dưỡng/khẩu vị.

## 4. Lịch ăn tuần (`/ke-hoach`) — Customer seed

![Lịch ăn tuần Mâm Xanh](screenshots/desktop/meal-planner.png)

- **Route / Actor:** `/ke-hoach`, Customer seed (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Hiển thị lịch ăn 3 bữa (Sáng, Trưa, Tối) cho tuần seed `23/11/2026 - 29/11/2026` cùng các thao tác chuyển/thay món, tạo danh sách mua sắm và xem dinh dưỡng cả tuần.

## 5. Theo dõi dinh dưỡng (`/dinh-duong`) — Customer seed

![Theo dõi dinh dưỡng Mâm Xanh](screenshots/desktop/nutrition.png)

- **Route / Actor:** `/dinh-duong`, Customer seed (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Sau khi xác nhận phạm vi hỗ trợ cho hồ sơ demo, API eligibility và `/api/v1/meal-plans/2026-11-23/nutrition` trả HTTP 200; giao diện hiển thị giá trị ước tính từ dữ liệu seed. Không chứng minh độ chính xác lâm sàng.

## 6. Danh sách mua sắm (`/di-cho`) — Customer seed

![Danh sách mua sắm Mâm Xanh](screenshots/desktop/shopping-empty.png)

- **Route / Actor:** `/di-cho`, Customer seed (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Tạo danh sách mua sắm rỗng mới qua UI (`POST /api/v1/shopping-lists` HTTP 201), `GET` trả HTTP 200 và hiển thị lại sau reload. Trong lần kiểm tra kế tiếp, tài khoản demo đã thêm thành công một mặt hàng custom (`POST /api/v1/shopping-lists/3/items` HTTP 201) và đọc lại sau reload; chưa kiểm thử sửa/xóa mặt hàng hoặc AI shopping trong đợt này.

## 7. Đăng nhập (`/dang-nhap`) — Guest

![Màn hình đăng nhập Mâm Xanh](screenshots/desktop/login.png)

- **Route / Actor:** `/dang-nhap`, Guest (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Stack Compose FE/BE/SQL healthy; form để trống; chặn request ngoài localhost. Chỉ chứng minh giao diện đăng nhập hiển thị, chưa chứng minh Google OAuth live.
