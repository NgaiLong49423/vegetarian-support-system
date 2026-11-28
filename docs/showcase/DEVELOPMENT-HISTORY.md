# Lịch sử phát triển dự án — Mâm Xanh

Các mốc dưới đây được trích xuất từ lịch sử Git thực tế trên nhánh `origin/develop` (tại commit `fe7ade6a`) và các Pull Request đã merge. Các mốc này ghi nhận sự kiện trong repository, không tự động suy diễn thành trạng thái nghiệm thu toàn bộ tính năng hay đóng góp cá nhân.

| Ngày | Mốc phát triển | Bằng chứng Git / GitHub |
|---|---|---|
| 2026-06-14 | Khởi tạo repository và cấu trúc thư mục dự án ban đầu | Commit `b22ddbd9`, `0b82b41b` |
| 2026-09-17 | Bổ sung build manifest Backend (`app/mamxanh-backend/pom.xml`) | Commit `2bbf52b1` |
| 2026-09-18 | Khởi tạo ứng dụng Frontend React/Vite (`app/mamxanh-frontend/package.json`) | Commit `fa0158f6` |
| 2026-09-19 | Thiết lập pipeline CI validation cho Frontend và Backend | Commit `8cb839b3` (`.github/workflows/ci.yml`) |
| 2026-10-02 | Chuẩn hóa Docker development stack và quality gate | Commit `2ff02543` (`docker-compose.yml`) |
| 2026-11-28 | Hợp nhất tài liệu baseline sản phẩm vào `develop` | [PR #258](https://github.com/NgaiLong49423/vegetarian-support-system/pull/258) (`1c2c6851`) |
| 2026-11-28 | Áp dụng chính sách phân loại Document Metadata A/B/C | [PR #261](https://github.com/NgaiLong49423/vegetarian-support-system/pull/261) (`fe7ade6a`) |

Chi tiết các đợt thay đổi theo từng phiên bản phát triển được lưu tại [CHANGELOG.md](../../CHANGELOG.md).
