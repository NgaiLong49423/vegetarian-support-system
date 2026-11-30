<div align="center">
  <img src="image/logo.png" alt="Mâm Xanh Logo" width="140" />
  <h1>Mâm Xanh — Vegetarian Support System</h1>
  <p><b>Nền tảng hỗ trợ xây dựng chế độ ăn chay cá nhân hóa, theo dõi dinh dưỡng tham khảo và trợ lý AI thông minh.</b></p>
  <p>
    <sub>Dự án môn SWP391 tại FPT University • Nhóm 5 thành viên • React / TypeScript • Java 21 / Spring Boot • SQL Server • Google ADK</sub>
  </p>
</div>

## Giới thiệu Mâm Xanh (About the Product)

**Mâm Xanh** là nền tảng web hỗ trợ mỗi người xây dựng và duy trì chế độ ăn chay phù hợp với lựa chọn, sở thích và nhu cầu đã khai báo. Thay vì chỉ tra cứu món ăn, người dùng có thể nối các bước **khám phá công thức → chọn món theo hồ sơ → lập thực đơn → xem dinh dưỡng tham khảo → chuẩn bị danh sách mua sắm** trong cùng một sản phẩm.

Mâm Xanh hướng đến người đang hoặc mới bắt đầu ăn chay; người có sở thích, nguyên liệu cần tránh hoặc dị ứng cần lưu ý; người bận rộn muốn sắp xếp bữa ăn; và chuyên gia ẩm thực chay muốn chia sẻ công thức. Đây là các nhóm người dùng mục tiêu, không phải vai trò phân quyền trong hệ thống.

### Những khó khăn Mâm Xanh hỗ trợ

| Khó khăn thường gặp | Cách Mâm Xanh hỗ trợ |
|---|---|
| Khó tìm món hợp kiểu ăn chay và khẩu vị | Tìm kiếm, lọc, lưu công thức và khai báo hồ sơ ăn uống để tham khảo khi chọn món. |
| Khó nhận biết nguyên liệu có thể xung đột với hồ sơ | Đối chiếu nguyên liệu công thức với thông tin dị ứng, kiêng tránh và sở thích đã khai báo để đưa ra cảnh báo phù hợp. |
| Khó hình dung dinh dưỡng khi tự ghép các món | Lập lịch ăn ba bữa và xem các ước tính dinh dưỡng dựa trên dữ liệu nguyên liệu hiện có. |
| Tốn thời gian chuyển thực đơn thành việc đi chợ | Tổng hợp nguyên liệu từ kế hoạch ăn vào danh sách mua sắm để người dùng tiếp tục quản lý. |

### Năng lực sản phẩm

| Năng lực | Giá trị cho người dùng |
|---|---|
| Công thức và hồ sơ ăn uống | Khám phá, lọc và lưu món; ghi nhận kiểu ăn chay, sở thích và nguyên liệu cần tránh. |
| Cảnh báo theo nguyên liệu | Hiển thị cảnh báo khi công thức có nguyên liệu được đối chiếu với hồ sơ cá nhân; đây là hỗ trợ tham khảo, không phải xác nhận món ăn an toàn. |
| Trợ lý AI | Hỗ trợ gợi ý từ công thức công khai hiện có theo hồ sơ đủ điều kiện, có xét kiểu ăn chay và nguyên liệu cần tránh đã khai báo; giải đáp cách sử dụng/nghiệp vụ hệ thống; và điều hướng đến trang chức năng phù hợp. Người dùng vẫn cần kiểm tra công thức; việc dùng ngữ cảnh cá nhân tuân theo cơ chế xác nhận và quyền truy cập của hệ thống. |
| Kế hoạch và dinh dưỡng | Quản lý thực đơn theo ngày/tuần với ba bữa mỗi ngày và xem chỉ số dinh dưỡng ước tính để tham khảo. |
| Danh sách mua sắm và cộng đồng | Gom nguyên liệu cho việc mua sắm; theo dõi chuyên gia và khám phá công thức do chuyên gia chia sẻ. Hệ thống cũng quản lý gói dịch vụ, hạn mức AI và AI Credit. |

**Giá trị cốt lõi:** *Ăn chay dễ dàng hơn, chủ động hơn và phù hợp hơn với mỗi cá nhân.*

> **Lưu ý phạm vi:** Đây là sản phẩm học thuật được phát triển trong môn SWP391 (demo nội bộ, chưa phải bản thương mại production-ready). Các chỉ số dinh dưỡng mang tính ước tính tham khảo; cảnh báo dị ứng hỗ trợ kiểm tra theo dữ liệu khai báo và không thay thế tư vấn y khoa.

<p align="center">
  <img src="docs/showcase/screenshots/desktop/home.png" alt="Giao diện trang chủ Mâm Xanh" width="920" /><br />
  <sub><i>Giao diện trang chủ Mâm Xanh (<code>/</code>, Guest, 1920×1080) chụp trên stack Docker Compose <code>mamxanh-dev</code>.</i></sub>
</p>

---

## 01 · Khám phá & Quản lý Công thức (Recipe Discovery)

Người dùng dễ dàng tìm kiếm món chay theo trường phái (*Thuần chay*, *Có trứng*, *Có sữa*...), thời gian nấu, tra cứu **209 nguyên liệu**, xem định lượng kèm dinh dưỡng tham khảo từng khẩu phần và lưu công thức yêu thích.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/explore.png" alt="Khám phá công thức chay" /><br />
      <sub><b>Khám phá công thức</b> — Tìm kiếm & lọc đa tiêu chí (<code>/kham-pha</code>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/recipe-detail-nutrition.png" alt="Chi tiết công thức và dinh dưỡng" /><br />
      <sub><b>Chi tiết công thức & dinh dưỡng</b> — Định lượng & macro/vi chất tham khảo</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/ingredient-catalog.png" alt="Danh mục nguyên liệu" /><br />
      <sub><b>Danh mục 209 nguyên liệu</b> — Phân loại & tìm kiếm trực quan</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/saved-recipes.png" alt="Công thức đã lưu" /><br />
      <sub><b>Công thức đã lưu</b> — Quản lý bộ sưu tập cá nhân</sub>
    </td>
  </tr>
</table>

---

## 02 · Trợ lý AI Thông minh (Intelligent AI Assistant)

Backend tích hợp **Internal AI Agent** (`AiChatController`, `AdkAssistantEngine`, `AdkShoppingPilotService`) với cơ chế **xác nhận phạm vi dữ liệu (Consent)** trước khi gửi ngữ cảnh cá nhân, hiểu ngữ cảnh bài công thức đang mở, điều hướng thao tác và gợi ý món ăn phù hợp hồ sơ ăn chay/dị ứng.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/ai-personalized-1.png" alt="AI cá nhân hóa đề xuất món ăn giàu protein" /><br />
      <sub><b>AI cá nhân hóa món ăn</b> — Gợi ý theo chế độ Thuần chay & danh sách tránh</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/ai-personalized-2.png" alt="AI đề xuất món an toàn với hồ sơ dị ứng" /><br />
      <sub><b>Xác nhận phạm vi & an toàn</b> — Hỏi consent trước khi gợi ý qua Gemini</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/ai-navigation.png" alt="AI điều hướng và hướng dẫn thao tác" /><br />
      <sub><b>AI điều hướng thông minh</b> — Hướng dẫn thao tác ngay trên trang Đi chợ</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/ai-recipe-context.png" alt="AI hiểu ngữ cảnh bài công thức" /><br />
      <sub><b>AI hiểu ngữ cảnh công thức</b> — Đính kèm nguyên liệu & cách chế biến bài đang xem</sub>
    </td>
  </tr>
</table>

> **Trạng thái trung thực của AI:** Các màn hình trên chụp từ phiên demo có cấu hình Gemini API local. Test phục hồi kết quả AI Shopping (`AdkShoppingPilotServiceTest.partialFailureUsesJournalResultWhenCreateResponseWasLost`) hiện đang FAIL trên CI `develop` và đã được ghi nhận tại [BUG-123](.agents/outputs/bugs/BUG-123.md).

---

## 03 · An toàn & Cá nhân hóa Chế độ ăn (Dietary Safety & Personalization)

`DietaryConstraintEvaluator` và `DietarySafetyAssessmentService` đối chiếu công thức với hồ sơ cá nhân để tách bạch ba mức độ: **Dị ứng / cần tránh** (đỏ), **Không phù hợp kiểu ăn chay** (cam) và **Nguyên liệu không thích** (vàng) — hiển thị cả cảnh báo tổng thể đầu trang lẫn nhãn trên từng dòng nguyên liệu.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/dietary-warning-overall.png" alt="Cảnh báo dị ứng, kiểu ăn chay và sở thích tổng thể" /><br />
      <sub><b>Cảnh báo tổng thể</b> — Tách rõ mức độ dị ứng, kiểu ăn chay và sở thích</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/dietary-warning-ingredients.png" alt="Cảnh báo trên từng nguyên liệu" /><br />
      <sub><b>Cảnh báo từng nguyên liệu</b> — Gắn nhãn trực tiếp trên bảng định lượng</sub>
    </td>
  </tr>
</table>

---

## 04 · Lập kế hoạch Ăn uống Thông minh (Smart Meal Planning)

Kết nối liền mạch từ **AI đề xuất thực đơn theo nhu cầu dinh dưỡng**, **Lịch ăn cá nhân 3 bữa**, **Phân tích dinh dưỡng tổng thể trong ngày** đến **Danh sách mua sắm** tự động gom nhóm nguyên liệu.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/ai-meal-suggestion.png" alt="AI đề xuất thực đơn theo nhu cầu dinh dưỡng" /><br />
      <sub><b>AI đề xuất thực đơn</b> — Tự phân bổ 3 bữa kèm ước tính kcal & vi chất</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/meal-planner.png" alt="Quản lý lịch ăn cá nhân" /><br />
      <sub><b>Quản lý lịch ăn cá nhân</b> — Điều chỉnh từng bữa theo lịch tuần (<code>/ke-hoach</code>)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/nutrition-analytics.png" alt="Phân tích dinh dưỡng tổng thể" /><br />
      <sub><b>Phân tích dinh dưỡng</b> — Theo dõi năng lượng, macro & phân bổ bữa ăn</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/shopping-list.png" alt="Tổng hợp danh sách mua sắm" /><br />
      <sub><b>Tổng hợp nguyên liệu mua sắm</b> — Gom nhóm 34 nguyên liệu từ 7 món ăn</sub>
    </td>
  </tr>
</table>

---

## 05 · Hệ sinh thái Chuyên gia & Cộng đồng (Expert & Community Ecosystem)

Người dùng có thể theo dõi **Chuyên gia ẩm thực chay** được phê duyệt; chuyên gia sử dụng trình soạn thảo công thức có định lượng chuẩn và nút **Soạn với Trợ lý AI / AI gợi ý viết mô tả**.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/expert-community.png" alt="Cộng đồng chuyên gia ẩm thực chay" /><br />
      <sub><b>Cộng đồng chuyên gia</b> — Danh mục chuyên gia & tính năng Theo dõi</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/showcase/screenshots/desktop/create-recipe.png" alt="Đăng công thức mới với trợ lý AI" /><br />
      <sub><b>Công cụ xuất bản công thức</b> — Biểu mẫu chuẩn hóa & hỗ trợ soạn thảo AI</sub>
    </td>
  </tr>
</table>

---

## 06 · Quản lý Gói dịch vụ & Thanh toán AI (AI Subscription & Billing)

Hệ thống phân tách gói **FREE / PLUS / PRO**, theo dõi hạn mức token AI theo thời gian thực và hỗ trợ nạp **AI Credit** qua cổng thanh toán payOS VietQR (`PaymentSettlementService`).

<p align="center">
  <img src="docs/showcase/screenshots/desktop/ai-subscription-billing.png" alt="Quản lý gói AI và hạn mức token" width="850" /><br />
  <sub><i>Trang Nâng cấp gói AI — Theo dõi mức sử dụng token (41%), AI Credit và bảng giá gói FREE / PLUS / PRO.</i></sub>
</p>

---

## Phân quyền theo vai trò

| Vai trò | Khả năng chính (theo SRS & mã nguồn) | Mức độ kiểm chứng hiện tại |
|---|---|---|
| **Guest** | Khám phá công thức, xem nguyên liệu/bình luận, hỏi đáp AI cơ bản theo rate limit kỹ thuật | Đã kiểm chứng FE–BE–SQL tại `/`, `/kham-pha`, `/dang-nhap` |
| **Customer (Member)** | Quản lý hồ sơ dinh dưỡng/sở thích, lưu công thức, lập lịch ăn, xem dinh dưỡng tham khảo, danh sách mua sắm, AI Agent | Đã kiểm chứng qua luồng demo đầy đủ + 64 unit tests |
| **Expert** | Được cấp quyền qua duyệt đơn chuyên gia hoặc Admin cấp trực tiếp; đăng/sửa Recipe Post | Đã kiểm chứng UI đăng công thức, hồ sơ chuyên gia & 25 unit/MockMvc tests |
| **Admin** | Quản lý danh mục nguyên liệu/đơn vị, cấu hình AI, hậu kiểm báo cáo, quản lý tài khoản | Có mã nguồn, OpenAPI & unit test `AdminCatalogServiceTest` PASS |

Xem thêm tại [Tổng quan sản phẩm](docs/showcase/PRODUCT-OVERVIEW.md) và [Thư viện ảnh đầy đủ](docs/showcase/DEMO-GALLERY.md).

---

## Kiến trúc hệ thống & Điểm nhấn kỹ thuật

<p align="center">
  <img src="docs/diagrams/C4%20Container%20Diagram/C4%20Container%20Diagram%20%E2%80%93%20Vegetarian%20Support%20System.drawio.png" alt="Sơ đồ C4 Container Diagram — Mâm Xanh" width="850" /><br />
  <sub><i>C4 Container Diagram do nhóm thiết kế: Frontend (React/TypeScript) → Backend Modular Monolith (Spring Boot / Java 21) → SQL Server, Azure Blob Storage và các dịch vụ tích hợp ngoài.</i></sub>
</p>

| Lớp / Khu vực | Công nghệ xác nhận trong manifest & docs | Ghi chú kiến trúc |
|---|---|---|
| **Frontend** | React, TypeScript, Vite, Axios | SPA responsive (Light/Dark mode); không giữ secret; tách biệt ranh giới tin cậy |
| **Backend** | Java 21, Spring Boot 4.1.1, Maven, Spring Security (Stateless JWT) | Modular Monolith chia theo capability (`auth`, `recipe`, `mealplan`, `shopping`, `nutrition`, `subscription`, `admin`) |
| **Database** | Microsoft SQL Server, Spring Data JPA/Hibernate, Flyway | Schema 22 bảng quản lý qua Flyway migrations (`db/migration/`) |
| **AI & Tích hợp** | Google Gen AI / ADK 1.13.0, Google Identity Services, payOS (VietQR), Brevo SMTP, Azure Blob Storage | Phụ thuộc biến môi trường; lỗi provider được xử lý tách biệt |

**Bài toán kỹ thuật nổi bật:** Đánh giá ràng buộc ăn uống đa tầng, điều phối AI Agent theo chế độ `QA/CONFIRM/AUTO`, đối soát giao dịch thanh toán (`PaymentSettlementService`) và đồng bộ OpenAPI snapshot tự động ([docs/api/openapi.yaml](docs/api/openapi.yaml)). Xem chi tiết tại [Kiến trúc hệ thống](docs/showcase/SYSTEM-ARCHITECTURE.md) và [Thách thức kỹ thuật](docs/showcase/ENGINEERING-CHALLENGES.md).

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

> **Lưu ý:** Đã kiểm chứng build và khởi động toàn bộ stack Docker Compose (`docker compose --env-file app/mamxanh-backend/.env up --build --detach --wait`, exit 0) trên mã nguồn hiện tại: SQL Server, Backend (`http://localhost:8080/v3/api-docs` HTTP 200, `/api/v1/recipes/discovery` HTTP 200) và Frontend (`http://localhost:5173/` HTTP 200) đều đạt trạng thái `healthy`. Xem hướng dẫn chi tiết tại [CONTRIBUTING.md](CONTRIBUTING.md#docker-development), [Frontend README](app/mamxanh-frontend/README.md) và [Backend README](app/mamxanh-backend/README.md). Không đưa credential thật vào repository.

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
