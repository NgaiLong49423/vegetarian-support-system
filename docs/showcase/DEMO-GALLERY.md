# Thư viện hình ảnh giao diện — Mâm Xanh

Toàn bộ ảnh dưới đây là ảnh chụp màn hình thật của ứng dụng Frontend ở chế độ giao diện sáng (Light mode) kết nối Backend và SQL Server (không sử dụng ảnh tạo sinh bằng AI). Mỗi ảnh đều ghi rõ route, vai trò đăng nhập, điều kiện môi trường và giới hạn bằng chứng.

## 1. Trang giới thiệu (`/`) — Guest

![Trang chủ Mâm Xanh](screenshots/desktop/home.png)

- **Route / Actor:** `/`, Guest (`1920×1080`, Light mode)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Chụp trên stack Docker Compose `mamxanh-dev` (Frontend, Backend, SQL Server healthy) sau khi build mã nguồn mới nhất.

## 2. Khám phá công thức (`/kham-pha`) — Guest

![Khám phá công thức Mâm Xanh](screenshots/desktop/explore.png)

- **Route / Actor:** `/kham-pha`, Guest (`1920×1080`, Light mode)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Tải dữ liệu công thức seed từ Backend API (`/api/v1/recipes/discovery` HTTP 200) cùng bộ lọc trường phái ăn chay, thể loại món, thời gian và nguyên liệu; chờ tải ảnh hoàn tất trước khi chụp.

## 3. Trang chủ thành viên (`/trang-chu`) — Customer seed

![Trang chủ thành viên Mâm Xanh](screenshots/desktop/member-home.png)

- **Route / Actor:** `/trang-chu`, Customer seed (`1920×1080`, Light mode)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Sau khi đăng nhập bằng tài khoản `demo-customer@mamxanh.local`; hiển thị thanh tìm kiếm nguyên liệu, bộ lọc chế độ ăn, lối tắt góc bếp và các thẻ điều hướng lịch ăn/dinh dưỡng/khẩu vị.

## 4. Lịch ăn tuần (`/ke-hoach`) — Customer seed

![Lịch ăn tuần Mâm Xanh](screenshots/desktop/meal-planner.png)

- **Route / Actor:** `/ke-hoach`, Customer seed (`1920×1080`, Light mode)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Hiển thị lịch ăn 3 bữa (Sáng, Trưa, Tối) cho tuần seed `23/11/2026 - 29/11/2026` cùng các thao tác chuyển/thay món, tạo danh sách mua sắm và xem dinh dưỡng cả tuần.

## 5. Danh sách mua sắm (`/di-cho`) — Customer seed

![Danh sách mua sắm Mâm Xanh](screenshots/desktop/shopping-list.png)

- **Route / Actor:** `/di-cho`, Customer seed (`1920×1080`, Light mode)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Danh sách `"Đi chợ tuần này"` trên stack `mamxanh-dev` hiển thị các mặt hàng phân nhóm theo `Đậu & Chế phẩm`, `Rau củ` và `Nhóm khác`.

## 6. Đăng nhập (`/dang-nhap`) — Guest

![Màn hình đăng nhập Mâm Xanh](screenshots/desktop/login.png)

- **Route / Actor:** `/dang-nhap`, Guest (`1920×1080`)
- **Ngày / Baseline:** 2026-11-29 / `8fcf7fa9a18d6e3b5bf50241b4fbd646b16e7cf2`
- **Điều kiện & Giới hạn:** Stack Compose FE/BE/SQL healthy; form để trống. Chỉ chứng minh giao diện đăng nhập hiển thị, chưa chứng minh Google OAuth live.
