# Tổng quan sản phẩm — Mâm Xanh

**Mâm Xanh (Vegetarian Support System)** là ứng dụng web hỗ trợ người ăn chay khám phá công thức, theo dõi nhu cầu dinh dưỡng tham khảo, lập lịch ăn và quản lý danh sách mua sắm, kết hợp trợ lý AI nội bộ có kiểm soát thao tác. Đây là sản phẩm học thuật được nhóm 5 thành viên phát triển trong môn SWP391 tại FPT University.

## Bài toán và giá trị mang lại

Người theo đuổi lối sống ăn chay thường gặp khó khăn ở ba điểm:

1. **Khó tìm công thức phù hợp chế độ cá nhân:** Thực đơn chay có nhiều biến thể (thuần chay, có trứng/sữa...) cùng các nguyên liệu dễ gây dị ứng hoặc không hợp khẩu vị.
2. **Thiếu bức tranh dinh dưỡng khi tự lên thực đơn:** Việc ghép các món rời rạc dễ dẫn đến thiếu cân đối năng lượng hoặc nhóm chất tham khảo.
3. **Mất thời gian chuyển từ kế hoạch sang đi chợ:** Tổng hợp nguyên liệu từ lịch ăn tuần sang danh sách mua sắm thủ công dễ sai sót và trùng lặp.

Mâm Xanh giải quyết các bài toán này trong một không gian thống nhất:

- **Khám phá công thức và nguyên liệu:** Cung cấp danh mục món chay công khai, tìm kiếm, so sánh công thức và xem chi tiết nguyên liệu.
- **Hồ sơ chế độ ăn và đánh giá an toàn (ước tính/cảnh báo):** Cho phép khai báo chế độ ăn chay, nguyên liệu dị ứng/tránh và mức độ không thích; hệ thống phân biệt cảnh báo, yêu cầu xác nhận rủi ro và nguyên liệu chưa xác minh (không thay thế tư vấn y khoa hoặc cam kết ngăn chặn dị ứng tuyệt đối).
- **Lịch ăn tuần và dinh dưỡng tham khảo:** Quản lý thực đơn 3 bữa và hiển thị chỉ số dinh dưỡng ước tính theo lịch ăn sau khi người dùng xác nhận phạm vi hỗ trợ.
- **Danh sách mua sắm:** Tạo và quản lý danh sách mua sắm gắn với lịch ăn hoặc mặt hàng tự thêm.
- **Trợ lý AI Agent nội bộ:** Hỗ trợ hỏi đáp, gợi ý thực đơn và thao tác công cụ theo các chế độ `QA`, `CONFIRM`, `AUTO` cùng cơ chế consent và rate limit.

## Phân quyền theo vai trò

| Vai trò | Phạm vi chức năng chính (theo SRS & mã nguồn) | Trạng thái bằng chứng |
|---|---|---|
| **Guest** | Khám phá công thức công khai, xem nguyên liệu/bình luận, hỏi đáp AI cơ bản theo giới hạn tần suất kỹ thuật; xem chế độ minh họa (`?demo`) tách biệt | Đã smoke FE–BE–SQL cho `/kham-pha` và chụp `/`, `/dang-nhap` |
| **Customer (Member)** | Đăng nhập, quản lý hồ sơ dinh dưỡng/sở thích, lưu công thức, lập lịch ăn, xem dinh dưỡng tham khảo, quản lý danh sách mua sắm, tương tác bài viết | Đã smoke login, lịch ăn, dinh dưỡng ước tính (sau xác nhận phạm vi), tạo danh sách mua sắm & thêm mặt hàng |
| **Expert** | Được cấp quyền thông qua duyệt đơn chuyên gia hoặc Admin cấp trực tiếp; đăng/chỉnh sửa Recipe Post, theo dõi tác giả | Có mã nguồn, OpenAPI và unit test (`ExpertApplicationServiceTest`, `ExpertApplicationAuthorizationTest`); chưa smoke runtime đầy đủ |
| **Admin** | Quản lý danh mục nguyên liệu/đơn vị, cấu hình AI, duyệt báo cáo nội dung, quản lý người dùng và phân quyền | Có mã nguồn, OpenAPI và unit test (`AdminCatalogServiceTest`); chưa smoke runtime đầy đủ |

## Phạm vi và giới hạn hiện tại

- Sản phẩm đang ở giai đoạn **học thuật / demo nội bộ**, chưa phải bản thương mại production-ready.
- Các tích hợp dịch vụ ngoài (Google Gemini live, Google OAuth, payOS VietQR, Brevo SMTP, Azure Blob Storage) phụ thuộc cấu hình môi trường thực tế và không bật trong stack demo cách ly.
- Giá trị dinh dưỡng hiển thị mang tính tham khảo/ước tính; cảnh báo dị ứng là hỗ trợ kiểm tra theo dữ liệu đã khai báo, không thay thế kiểm định lâm sàng.
- Chi tiết yêu cầu nghiệp vụ xem tại [SRS](../requirements/SRS.md) và [PRD](../requirements/PRD.md).
