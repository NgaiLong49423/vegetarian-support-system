<div align="center">
  <img src="image/logo.png" alt="Mâm Xanh Logo" width="140" />
  <h1>Mâm Xanh — Vegetarian Support System</h1>
  <p><b>Không gian hỗ trợ khám phá món chay, theo dõi dinh dưỡng tham khảo và lập kế hoạch bữa ăn hằng ngày.</b></p>
  <p>
    <sub>Dự án môn SWP391 tại FPT University • Nhóm 5 thành viên • Java 21 / Spring Boot • React / TypeScript • SQL Server • Google ADK</sub>
  </p>
</div>

**Mâm Xanh** là ứng dụng web được phát triển trong môn học SWP391 nhằm giải quyết ba nhu cầu thực tế của người theo đuổi lối sống ăn chay: tìm công thức phù hợp chế độ cá nhân, theo dõi dinh dưỡng tham khảo theo thực đơn và chuyển hóa lịch ăn thành danh sách mua sắm gọn gàng — kết hợp trợ lý AI nội bộ có cơ chế kiểm soát thao tác.

> **Lưu ý phạm vi:** Đây là sản phẩm học thuật đang ở giai đoạn demo nội bộ (chưa phải bản thương mại production-ready). Các kết quả tính toán dinh dưỡng mang tính ước tính tham khảo; cảnh báo dị ứng là hỗ trợ kiểm tra theo dữ liệu khai báo và không thay thế tư vấn y khoa.

<p align="center">
  <img src="docs/showcase/screenshots/desktop/home.png" alt="Giao diện trang chủ Mâm Xanh" width="900" /><br />
  <sub><i>Giao diện trang chủ Mâm Xanh (<code>/</code>, Guest, 1920×1080) chụp trên stack Docker Compose <code>mamxanh-dev</code> (FE–BE–SQL healthy).</i></sub>
</p>

---

## Từ ý tưởng bữa ăn đến kế hoạch cá nhân

### 1. Khám phá công thức và nguyên liệu món chay
Người ăn chay thường mất thời gian lọc món theo nguyên liệu có sẵn và biến thể ăn chay. Mâm Xanh tổ chức danh mục công thức công khai, hỗ trợ tìm kiếm, lọc theo trường phái ăn chay, thể loại món, thời gian nấu và nguyên liệu. Trên stack Docker Compose `mamxanh-dev`, trang `/kham-pha` gọi thành công API `discovery` (HTTP 200) và hiển thị danh mục món seed.

<p align="center">
  <img src="docs/showcase/screenshots/desktop/explore.png" alt="Giao diện khám phá công thức Mâm Xanh" width="850" /><br />
  <sub><i>Trang khám phá công thức (<code>/kham-pha</code>, Guest, 1920×1080) tải dữ liệu trực tiếp từ Backend API trên stack <code>mamxanh-dev</code>.</i></sub>
</p>

### 2. Hồ sơ chế độ ăn và theo dõi dinh dưỡng tham khảo
Mâm Xanh cho phép người dùng khai báo chế độ ăn chay, nguyên liệu dị ứng/tránh và mức độ không thích, đồng thời đánh giá ràng buộc an toàn (`allergen/avoid`, `vegetarian`, `dislike`, nguyên liệu chưa xác minh) qua `DietaryConstraintEvaluator` và `DietarySafetyAssessmentService`. Trong một lần kiểm tra tích hợp với tài khoản Customer seed, sau khi người dùng xác nhận phạm vi hỗ trợ, API `/api/v1/meal-plans/2026-11-23/nutrition` trả HTTP 200 và hiển thị các chỉ số ước tính.

<p align="center">
  <img src="docs/showcase/screenshots/desktop/nutrition.png" alt="Giao diện theo dõi dinh dưỡng Mâm Xanh" width="850" /><br />
  <sub><i>Màn hình theo dõi dinh dưỡng (<code>/dinh-duong</code>, Customer seed, 1920×1080) trên stack demo FE–BE–SQL. Giá trị mang tính ước tính cho dữ liệu mẫu, không thay thế kiểm định lâm sàng.</i></sub>
</p>

### 3. Từ lịch ăn tuần đến danh sách mua sắm
Ứng dụng kết nối lịch ăn 3 bữa (`/ke-hoach`) với danh sách mua sắm (`/di-cho`). Trên stack demo, tài khoản Customer seed đã đăng nhập (HTTP 200), tải lịch ăn 3 bữa theo tuần, tạo danh sách mua sắm mới (`POST /api/v1/shopping-lists` HTTP 201), thêm một mặt hàng custom và đọc lại thành công sau khi tải lại trang (`GET` HTTP 200). Thao tác sửa/xóa mặt hàng chưa được kiểm thử trong đợt demo này.

<p align="center">
  <img src="docs/showcase/screenshots/desktop/meal-planner.png" alt="Giao diện lịch ăn tuần Mâm Xanh" width="850" /><br />
  <sub><i>Lịch ăn 3 bữa theo tuần (<code>/ke-hoach</code>, Customer seed, 1920×1080) với nút tạo danh sách mua sắm và xem dinh dưỡng cả tuần.</i></sub>
</p>

<p align="center">
  <img src="docs/showcase/screenshots/desktop/shopping-empty.png" alt="Giao diện danh sách mua sắm Mâm Xanh" width="850" /><br />
  <sub><i>Danh sách mua sắm mới được tạo qua UI bởi tài khoản Customer seed (<code>/di-cho</code>, 1920×1080) và giữ nguyên trạng thái sau khi tải lại trang.</i></sub>
</p>

### 4. Trợ lý AI Agent nội bộ có kiểm soát thao tác
Thay vì chatbot thụ động, mã nguồn Backend (`AiChatController`, `AdkAssistantEngine`, `AdkShoppingPilotService`) tích hợp một AI Agent nội bộ với phân loại phạm vi, session & consent store, kho tri thức nội bộ và 3 chế độ thực thi (`QA`, `CONFIRM`, `AUTO`).

> **Trạng thái trung thực của AI:** Provider Gemini live chưa được chạy kiểm chứng trong môi trường demo cách ly. Chế độ `?demo` trên Frontend sử dụng dữ liệu mẫu, không phải AI thật. Test phục hồi kết quả AI Shopping (`AdkShoppingPilotServiceTest.partialFailureUsesJournalResultWhenCreateResponseWasLost`) hiện đang FAIL trên CI `develop` và đã được ghi nhận tại [BUG-123](.agents/outputs/bugs/BUG-123.md).

---

## Phân quyền theo vai trò

| Vai trò | Khả năng chính (theo SRS & mã nguồn) | Mức độ kiểm chứng hiện tại |
|---|---|---|
| **Guest** | Khám phá công thức, xem nguyên liệu/bình luận, hỏi đáp AI cơ bản theo rate limit kỹ thuật | Đã smoke FE–BE–SQL tại `/kham-pha`; chụp UI `/`, `/dang-nhap` |
| **Customer (Member)** | Quản lý hồ sơ dinh dưỡng/sở thích, lưu công thức, lập lịch ăn, xem dinh dưỡng tham khảo, danh sách mua sắm | Đã smoke login, lịch ăn, dinh dưỡng ước tính, tạo shopping list & thêm item |
| **Expert** | Được cấp quyền qua duyệt đơn chuyên gia hoặc Admin cấp trực tiếp; đăng/sửa Recipe Post | Có mã nguồn, OpenAPI & 25 unit/MockMvc tests PASS; chưa smoke runtime đầy đủ |
| **Admin** | Quản lý danh mục nguyên liệu/đơn vị, cấu hình AI, hậu kiểm báo cáo, quản lý tài khoản | Có mã nguồn, OpenAPI & unit test `AdminCatalogServiceTest` PASS; chưa smoke runtime đầy đủ |

Xem chi tiết sản phẩm tại [Tổng quan sản phẩm](docs/showcase/PRODUCT-OVERVIEW.md) và thư viện ảnh tại [Demo Gallery](docs/showcase/DEMO-GALLERY.md).

---

## Kiến trúc hệ thống & Điểm nhấn kỹ thuật

<p align="center">
  <img src="docs/showcase/architecture/system-overview.drawio.png" alt="Sơ đồ tổng quan kiến trúc Mâm Xanh" width="850" /><br />
  <sub><i>Kiến trúc tổng quan: Browser → Frontend (React/Vite) → Backend Modular Monolith (Spring Boot) → SQL Server và các tích hợp bên ngoài khi cấu hình.</i></sub>
</p>

| Lớp / Khu vực | Công nghệ xác nhận trong manifest & docs | Ghi chú kiến trúc |
|---|---|---|
| **Frontend** | React, TypeScript, Vite, Axios | SPA responsive; không giữ secret; tách biệt ranh giới tin cậy |
| **Backend** | Java 21, Spring Boot 4.1.1, Maven, Spring Security (Stateless JWT) | Modular Monolith chia theo capability (`auth`, `recipe`, `mealplan`, `shopping`, `nutrition`, `subscription`, `admin`) |
| **Database** | Microsoft SQL Server, Spring Data JPA/Hibernate, Flyway | Schema 22 bảng quản lý qua Flyway migrations (`db/migration/`) |
| **AI & Tích hợp** | Google Gen AI / ADK 1.13.0, Google Identity Services, payOS (VietQR), Brevo SMTP, Azure Blob Storage | Phụ thuộc biến môi trường; lỗi provider được xử lý tách biệt |

**Bài toán kỹ thuật nổi bật:** Đánh giá ràng buộc ăn uống đa tầng, điều phối AI Agent theo chế độ `QA/CONFIRM/AUTO`, đối soát giao dịch thanh toán (`PaymentSettlementService`) và đồng bộ OpenAPI snapshot tự động ([docs/api/openapi.yaml](docs/api/openapi.yaml)). Xem phân tích chi tiết và các giới hạn tại [Kiến trúc hệ thống](docs/showcase/SYSTEM-ARCHITECTURE.md) và [Thách thức kỹ thuật](docs/showcase/ENGINEERING-CHALLENGES.md).

---

## Chất lượng, Kiểm thử & Khởi chạy

### Trạng thái CI (Snapshot)
Tại commit `fe7ade6a` trên nhánh `develop` ([Actions run 46154906093](https://github.com/NgaiLong49423/vegetarian-support-system/actions/runs/46154906093), kiểm tra ngày 2026-11-29):
- **Docker Development:** PASS
- **CodeQL:** PASS (trên PR #258 và #261)
- **Frontend:** FAIL (1 test click timeout trong lần chạy CI)
- **Backend:** FAIL (`AdkShoppingPilotServiceTest` — [BUG-123](.agents/outputs/bugs/BUG-123.md))
- **Sonar:** FAIL tại gate đầu vào do FE/BE chưa pass

### Lệnh kiểm tra cục bộ (Windows PowerShell)

```powershell
# Backend (Java 21 + Maven Wrapper)
cd app/mamxanh-backend
.\mvnw.cmd clean verify

# Frontend (Node.js + Vite + Playwright)
cd app/mamxanh-frontend
npm ci
npm run lint
npm run build
npm run test:e2e
```

> **Lưu ý:** Đã kiểm chứng build và khởi động toàn bộ stack Docker Compose (`docker compose --env-file app/mamxanh-backend/.env up --build --detach --wait`, exit 0) trên mã nguồn hiện tại (`8fcf7fa9`): SQL Server, Backend (`http://localhost:8080/v3/api-docs` HTTP 200, `/api/v1/recipes/discovery` HTTP 200) và Frontend (`http://localhost:5173/` HTTP 200) đều đạt trạng thái `healthy`. Xem chi tiết cấu hình tại [CONTRIBUTING.md](CONTRIBUTING.md#docker-development), [Frontend README](app/mamxanh-frontend/README.md) và [Backend README](app/mamxanh-backend/README.md). Không đưa credential thật vào repository.

---

## Đội ngũ phát triển

Dự án được thực hiện bởi nhóm 5 thành viên trong môn **SWP391** (FPT University):

<div align="center">
  <table>
    <tr>
      <td align="center" width="20%">
        <a href="https://github.com/NgaiLong49423">
          <img src="https://github.com/NgaiLong49423.png?size=100" width="80" height="80" alt="Ngo Gia Long" style="border-radius: 50%;" /><br />
          <sub><b>Ngo Gia Long</b></sub>
        </a><br />
        <sub><a href="https://github.com/NgaiLong49423">@NgaiLong49423</a></sub><br />
        <sub><i>PM / BA / AI Agent & Fullstack</i></sub>
      </td>
      <td align="center" width="20%">
        <a href="https://github.com/ngocthom2212">
          <img src="https://github.com/ngocthom2212.png?size=100" width="80" height="80" alt="Dương Thị Ngọc Thơm" style="border-radius: 50%;" /><br />
          <sub><b>Dương Thị Ngọc Thơm</b></sub>
        </a><br />
        <sub><a href="https://github.com/ngocthom2212">@ngocthom2212</a></sub><br />
        <sub><i>Fullstack, PR Review & QA Lead</i></sub>
      </td>
      <td align="center" width="20%">
        <a href="https://github.com/onlyKaizz">
          <img src="https://github.com/onlyKaizz.png?size=100" width="80" height="80" alt="Truong Van Khai" style="border-radius: 50%;" /><br />
          <sub><b>Truong Van Khai</b></sub>
        </a><br />
        <sub><a href="https://github.com/onlyKaizz">@onlyKaizz</a></sub><br />
        <sub><i>Backend (DB, payOS, Storage, Shopping/AI)</i></sub>
      </td>
      <td align="center" width="20%">
        <a href="https://github.com/TonyDuongg">
          <img src="https://github.com/TonyDuongg.png?size=100" width="80" height="80" alt="Nguyen Hai Duong" style="border-radius: 50%;" /><br />
          <sub><b>Nguyen Hai Duong</b></sub>
        </a><br />
        <sub><a href="https://github.com/TonyDuongg">@TonyDuongg</a></sub><br />
        <sub><i>Backend (Google Auth & Email)</i></sub>
      </td>
      <td align="center" width="20%">
        <a href="https://github.com/Gao2511">
          <img src="https://github.com/Gao2511.png?size=100" width="80" height="80" alt="Nguyễn Hà Cao Kỳ" style="border-radius: 50%;" /><br />
          <sub><b>Nguyễn Hà Cao Kỳ</b></sub>
        </a><br />
        <sub><a href="https://github.com/Gao2511">@Gao2511</a></sub><br />
        <sub><i>UI/UX Design & Frontend</i></sub>
      </td>
    </tr>
  </table>
</div>

Xem chi tiết vai trò và bằng chứng đóng góp của từng thành viên tại [Thành viên và đóng góp](docs/showcase/TEAM-CONTRIBUTIONS.md). Quy ước phối hợp nhóm nằm tại [ADR-002](docs/decisions/002-five-member-team-operating-agreement.md) và [GitHub Project #15](https://github.com/users/NgaiLong49423/projects/15).

---

## Tài liệu chuyên sâu & Giấy phép

- **Hồ sơ sản phẩm:** [Tổng quan sản phẩm](docs/showcase/PRODUCT-OVERVIEW.md) • [Kiến trúc hệ thống](docs/showcase/SYSTEM-ARCHITECTURE.md) • [Thách thức kỹ thuật](docs/showcase/ENGINEERING-CHALLENGES.md) • [Thư viện ảnh](docs/showcase/DEMO-GALLERY.md) • [Lịch sử phát triển](docs/showcase/DEVELOPMENT-HISTORY.md)
- **Tài liệu kỹ thuật & quản trị:** [Danh mục tài liệu](docs/README.md) • [SRS](docs/requirements/SRS.md) • [PRD](docs/requirements/PRD.md) • [System Architecture](docs/architecture/ARCHITECTURE.md) • [Technology Stack](docs/architecture/TECHNOLOGY-STACK.md) • [OpenAPI Snapshot](docs/api/openapi.yaml) • [Test Strategy](docs/testing/TEST-STRATEGY.md)
- **Quy trình & lịch sử:** [CONTRIBUTING.md](CONTRIBUTING.md) • [CHANGELOG.md](CHANGELOG.md) • [LICENSE](LICENSE)
