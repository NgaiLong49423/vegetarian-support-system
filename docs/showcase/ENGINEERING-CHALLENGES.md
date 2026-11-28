# Thách thức kỹ thuật và hướng giải quyết — Mâm Xanh

Tài liệu này tổng hợp các bài toán kỹ thuật nổi bật mà nhóm đã thiết kế và cài đặt trong mã nguồn, kèm ranh giới bằng chứng và các điểm còn tồn đọng trung thực tại baseline `fe7ade6a`.

## 1. Đánh giá ràng buộc ăn uống và an toàn dị ứng

- **Bài toán:** Người ăn chay có nhiều mức độ kiêng (thuần chay, không hành tỏi, dị ứng cụ thể, nguyên liệu không thích). Nếu chỉ lọc chuỗi đơn giản, hệ thống dễ bỏ sót hoặc không phân biệt được mức độ rủi ro.
- **Giải pháp trong mã nguồn:**
  - `DietaryConstraintEvaluator` và `DietarySafetyAssessmentService` phân tách rõ các nhóm: `allergen/avoid`, `vegetarian`, `dislike` và nguyên liệu chưa xác minh.
  - `MealPlanService` yêu cầu xác nhận rủi ro tường minh trong các luồng phù hợp thay vì âm thầm thêm món.
- **Bằng chứng & giới hạn:**
  - 8 unit test (`DietaryConstraintEvaluatorTest`, `NutritionCalculationServiceTest`) và `DietarySafetyAssessmentServiceTest` (1/1) PASS khi chạy Maven offline tại checkout `8fcf7fa9`.
  - Giới hạn: đây là kiểm thử đơn vị dùng mock và đối chiếu tên tránh chính xác; không khẳng định phát hiện mọi dẫn xuất/nhiễm chéo và chưa chạy ca dị ứng UI trên stack demo do cần bảo toàn an toàn repeatable fixture.

## 2. Điều phối AI Agent có kiểm soát thao tác (QA / CONFIRM / AUTO)

- **Bài toán:** Cho phép trợ lý AI tương tác với công thức, lịch ăn và danh sách mua sắm mà không để AI tự ý ghi dữ liệu ngoài quyền hoặc vượt phạm vi.
- **Giải pháp trong mã nguồn:**
  - `AiChatController`, `AdkAssistantEngine` và `AdkShoppingPilotService` tổ chức phiên chat kèm kiểm tra scope, consent, lọc tool theo role và hỗ trợ các chế độ thực thi (`QA`, `CONFIRM`, `AUTO`).
- **Bằng chứng & điểm tồn đọng trung thực:**
  - Tồn tại vấn đề đã ghi nhận tại [BUG-123](../../.agents/outputs/bugs/BUG-123.md): test `AdkShoppingPilotServiceTest.partialFailureUsesJournalResultWhenCreateResponseWasLost` đang FAIL trên CI `develop` (`fe7ade6a`) và khi chạy local offline (nhận `FAILED` thay vì `PARTIAL_FAILURE` ở assertion dòng 504).
  - Provider Gemini live chưa được chạy kiểm chứng trong môi trường demo cách ly; chế độ `?demo` của Frontend dùng dữ liệu mẫu và không được tính là AI thật.

## 3. Tính toàn vẹn giao dịch thanh toán (payOS Webhook & Settlement)

- **Bài toán:** Giao dịch nâng cấp gói hoặc nạp AI Credit qua cổng thanh toán bên ngoài có nguy cơ xử lý trùng webhook, race condition hoặc sai lệch trạng thái khi đối soát đơn pending.
- **Giải pháp trong mã nguồn:**
  - `PaymentSettlementService` áp dụng transaction, khóa và kiểm tra trạng thái đơn hàng khi xử lý settlement và đối soát đơn chờ (PR #244).
- **Bằng chứng & giới hạn:**
  - Có mã nguồn và OpenAPI contract; chưa thực hiện gọi payOS thật hoặc kiểm thử thanh toán runtime trong đợt showcase cách ly.

## 4. Đồng bộ OpenAPI Contract và Quality Gates trong CI

- **Bài toán:** Đảm bảo Frontend, Backend và AI agent dùng chung một hợp đồng API chính xác và duy trì ngưỡng chất lượng code.
- **Giải pháp trong mã nguồn:**
  - Springdoc sinh `/v3/api-docs` tại runtime; script `scripts/export-openapi.ps1` xuất snapshot ra `docs/api/openapi.yaml` và CI kiểm tra khớp contract.
  - Frontend áp dụng `coverage-gate.mjs` (>80% cho lines, statements, functions, branches).
  - Backend áp dụng `JaCoCoCoverageGate.java` (>80% cho line, method, instruction; >65% cho branch). *(Lưu ý: ngưỡng branch >65% trong gate code hiện thấp hơn mức >80% ghi trong AGENTS.md và đã được ghi nhận trong đối chiếu tài liệu).*
- **Bằng chứng CI tại `develop` (`fe7ade6a`, run `46154906093`):**
  - `Docker Development`: PASS.
  - `CodeQL`: PASS trên PR #258 và #261.
  - `Frontend`: FAIL (1 test click timeout trong lần chạy CI).
  - `Backend`: FAIL (do `BUG-123`).
  - `Sonar`: FAIL tại gate đầu vào do FE/BE chưa pass.
