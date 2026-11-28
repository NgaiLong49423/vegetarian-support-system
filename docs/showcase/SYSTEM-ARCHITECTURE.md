# Kiến trúc hệ thống — Mâm Xanh

Tài liệu này tóm tắt cấu trúc runtime, ranh giới tin cậy và cách tổ chức mã nguồn thực tế của **Mâm Xanh** dựa trên [Architecture Document](../architecture/ARCHITECTURE.md), [Technology Stack](../architecture/TECHNOLOGY-STACK.md), [OpenAPI snapshot](../api/openapi.yaml) và mã nguồn hiện hành.

## Sơ đồ tổng quan (C4 Container Diagram)

![Sơ đồ C4 Container Diagram — Mâm Xanh](../diagrams/C4%20Container%20Diagram/C4%20Container%20Diagram%20%E2%80%93%20Vegetarian%20Support%20System.drawio.png)

*Sơ đồ C4 Container Diagram do nhóm thiết kế (nguồn tại [C4 Container Diagram/](../diagrams/C4%20Container%20Diagram/README.md)), mô tả ranh giới giữa Frontend, Backend (Modular Monolith), SQL Server, Azure Blob Storage và các dịch vụ tích hợp bên ngoài khi được cấu hình.*

## Các thành phần chính

| Thành phần | Công nghệ (theo manifest & docs) | Trách nhiệm cốt lõi | Ranh giới tin cậy |
|---|---|---|---|
| **Frontend (SPA)** | React, TypeScript, Vite, Axios | Giao diện người dùng, định tuyến, biểu mẫu, hiển thị lịch ăn/dinh dưỡng, nhúng YouTube player | Không lưu secret; không thay thế validation hoặc authorization ở Backend |
| **Backend** | Java 21, Spring Boot 4.1.1, Maven, Spring Security (Stateless JWT) | Xác thực, phân quyền theo role/ownership, điều phối nghiệp vụ, đánh giá ràng buộc ăn uống, AI Agent & tích hợp ngoài | Mọi rule nghiệp vụ, quota và kiểm tra quyền bắt buộc thực thi tại server |
| **Database** | Microsoft SQL Server, Spring Data JPA/Hibernate, Flyway | Nguồn dữ liệu quan hệ chính (22 bảng trong mô hình hiện tại), quản lý schema bằng Flyway migrations | Chỉ Backend truy cập trực tiếp qua JDBC |
| **Media & External** | Azure Blob Storage, Google Gemini (ADK 1.13.0 / Gen AI SDK), Google Identity Services, payOS, Brevo | Lưu ảnh công thức & hồ sơ chuyên gia (container riêng tư), AI Agent, đăng nhập Google, thanh toán VietQR, email | Hoạt động phụ thuộc cấu hình môi trường; lỗi provider được xử lý tách biệt |

## Kiến trúc Modular Monolith ở Backend

Backend được triển khai thành một ứng dụng Spring Boot duy nhất nhưng chia tách rõ theo **business capability** (`auth`, `recipe`, `mealplan`, `shopping`, `nutrition`, `subscription`, `admin`...), tuân thủ chuẩn cấu trúc tại [Backend Package Structure Proposal](../architecture/BACKEND-PACKAGE-STRUCTURE-PROPOSAL.md).

Bên trong mỗi module áp dụng phân lớp:

```text
React View
  -> Spring MVC Controller (REST/JSON, Bean Validation)
  -> Service (Nghiệp vụ, Transaction, Security/Ownership check)
  -> Repository (Spring Data JPA)
  -> Entity / Model
  -> SQL Server (Flyway-managed schema)
```

## Kiến trúc AI Agent nội bộ

Thay vì gọi LLM đơn thuần, Backend tích hợp một **Internal AI Agent** điều phối nhiều bước với ranh giới an toàn rõ ràng:

- **Phân loại phạm vi (`classifyScope`):** Tách câu hỏi hợp lệ, ngoài phạm vi và nhạy cảm.
- **Session & Consent Store:** Lưu ngữ cảnh phiên trong RAM (TTL 30 phút) và quản lý trạng thái đồng ý của người dùng.
- **Dynamic Prompt & Policy Loader:** Nạp system prompt và các policy (`scope`, `safety`, `security`, `response-style`) từ `classpath:ai/`.
- **Knowledge Base Retriever:** Tra cứu kho tri thức ẩm thực nội bộ đã phê duyệt.
- **Tool Registry & Execution Modes:** Lọc công cụ theo role (`GUEST`, `CUSTOMER`, `EXPERT`) và kiểm soát thực thi theo 3 chế độ `QA`, `CONFIRM`, `AUTO`.

## Tài liệu tham chiếu chuyên sâu

- [Architecture Document](../architecture/ARCHITECTURE.md)
- [Technology Stack](../architecture/TECHNOLOGY-STACK.md)
- [Backend Package Structure Proposal](../architecture/BACKEND-PACKAGE-STRUCTURE-PROPOSAL.md)
- [OpenAPI Snapshot](../api/openapi.yaml) & [API Guide](../api/API.md)
- [Data Dictionary & ERD](../diagrams/ERD/data-dictionary.md)
