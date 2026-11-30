> **Document:** Repository Layout and Document Register  
> **File:** `docs/README.md`  
> **Version:** v4.6.0
> **Created:** 2026-06-14  
> **Last Updated:** 2026-11-30
> **Status:** Active  

# Repository Layout and Document Register

This is the maintained placement policy for all five team members and every agent. Read AGENTS.md for task routing. GitHub Projects manages progress; this repository stores code, requirements, durable decisions and verification assets.

## Documentation Language Policy

Phần văn xuôi và nội dung giải thích trong **tài liệu phát triển nội bộ** phải được viết chủ yếu bằng tiếng Việt để cả nhóm có thể đọc, rà soát và duy trì thống nhất.

Hai ngoại lệ bắt buộc phải dùng **tiếng Anh**:

- Toàn bộ nội dung trong `CHANGELOG.md`, gồm heading, `Status`, `Scope`, `Added`, `Changed`, `Fixed` và mô tả từng mục.
- Toàn bộ Git commit message, gồm subject/description, body và footer do người đóng góp tự viết. Conventional Commit `type`, `scope` và các token chuẩn như `BREAKING CHANGE`, `Closes` hoặc `Refs` giữ đúng cú pháp kỹ thuật.

Không trộn câu tiếng Việt vào changelog entry hoặc commit message. Nếu phát hiện changelog entry lịch sử chưa phải tiếng Anh, phải chuẩn hóa entry đó bằng editorial translation, giữ nguyên ngày, trạng thái, ID, version, liên kết và ý nghĩa lịch sử.

Giữ các technical term đã được sử dụng phổ biến bằng tiếng Anh khi dịch sang tiếng Việt làm giảm độ chính xác hoặc gây khó khăn khi đối chiếu với code, công cụ và official documentation. Các ví dụ gồm `Backend`, `Frontend`, `Pull Request`, `Issue`, `Acceptance Criteria`, `Definition of Done`, `Test Strategy`, `Integration Test`, `Coverage`, `Mock`, `REST API`, `OpenAPI`, `JWT`, `Source of Truth`, các giá trị lifecycle status và các thuật ngữ tương tự. Việc giữ thuật ngữ tiếng Anh không có nghĩa toàn bộ câu hoặc phần giải thích phải viết bằng tiếng Anh.

Tài liệu nộp chính thức cho trường hoặc giảng viên chỉ được viết hoàn toàn bằng tiếng Anh khi tài liệu đó được project decision-maker **phân loại rõ là academic submission**. Việc phân loại phải được ghi trong metadata, document register hoặc một quyết định dự án có thẩm quyền; không được suy diễn chỉ từ tên file hoặc loại tài liệu.

Các tên loại tài liệu như SRS, Architecture, Test Strategy hoặc API Documentation không tự tạo yêu cầu viết bằng tiếng Anh. Nếu chưa được phân loại là academic submission, chúng tuân theo chính sách tài liệu phát triển nội bộ ở trên.

Tên công nghệ, identifier, code, command, path, lifecycle status, tên nguồn/tài liệu bên ngoài và đoạn trích dẫn có thể giữ nguyên ngôn ngữ gốc khi cần bảo toàn khả năng truy vết hoặc đối chiếu. Khi chỉnh sửa, phải giữ nguyên ý nghĩa, decision status và thuật ngữ đã được project xác lập.

Phần này là Source of Truth cho ngôn ngữ tài liệu, `CHANGELOG.md` và Git commit message của repository. Các file governance khác chỉ được dẫn tới đây và nêu ngắn gọn quy tắc thực thi, không lặp lại toàn bộ policy.

## Document Metadata Policy

Phân loại theo mục đích và nguồn thẩm quyền trước khi kiểm tra hoặc chỉnh metadata; tên `README` một mình không quyết định category.

- **Category A — Presentation and reader-facing:** README giới thiệu sản phẩm hoặc workspace, CHANGELOG, CONTRIBUTING, product overview, showcase, gallery, release notes, hướng dẫn sử dụng và PR template. Không thêm khối metadata quản lý tài liệu ở đầu, cuối hoặc dưới dạng bảng thay thế; không yêu cầu document version hoặc version bump. Dùng Git history, PR và register khi cần truy xuất. Nội dung release, license, ngày hoặc thông tin cần thiết cho người đọc vẫn giữ theo ý nghĩa của chúng.
- **Category B — Governed and authoritative:** SRS, PRD, các định nghĩa FR/BR/NFR, kiến trúc, technology stack, test strategy, ADR, chính sách quản trị, register và tài liệu có yêu cầu vòng đời. Giữ metadata có giá trị quản trị. Bắt buộc `Version`, `Created`, `Last Updated`, `Status` để nhận diện vòng đời và lần sửa có kiểm soát. `Document` và `File` là tùy chọn vì tiêu đề và đường dẫn Git thường đã cung cấp thông tin; `Owner`, `Related Docs` và baseline cũng tùy chọn khi có căn cứ. Các trường tùy chọn đã tồn tại được giữ khi còn hữu ích, không xóa hàng loạt. Không bịa ngày hoặc phiên bản, bảo toàn baseline và lịch sử.
- **Category C — Machine-readable and agent-specific:** YAML frontmatter của `SKILL.md`, cấu hình agent, OpenAPI, issue form YAML, bug metadata và dữ liệu phục vụ tự động hóa. Giữ nguyên cấu trúc và trường chức năng theo schema tương ứng; không áp dụng quy tắc xóa header của A.

Một file có thể chứa nhiều loại thông tin: phân loại theo vai trò và bảo vệ dữ liệu chức năng. Tài liệu chưa đủ căn cứ được ghi nhận để quyết định, không xóa metadata. Các tài liệu `docs/diagrams/` vẫn chịu ranh giới bảo vệ theo AGENTS.md; các README hướng dẫn quy ước ở đó và index/use-case contract là tài liệu quản trị, không tự phân loại A theo tên file. Archive đã đóng băng được giữ nguyên như bằng chứng lịch sử. Không phân loại tài nguyên runtime/knowledge base là A chỉ vì có tên README.

**Document version** thuộc vòng đời tài liệu Category B; **application version** là phiên bản phát hành sản phẩm, không suy ra từ metadata tài liệu. `Status`/`Scope` của từng changelog entry là nội dung lịch sử và phải được bảo toàn; không nhầm chúng với header Category A.

## Where a new file belongs

| Location | Allowed purpose | Examples and boundaries |
|---|---|---|
| Repository root | Entry points and root-level tooling only | README.md, AGENTS.md, CONTRIBUTING.md, CHANGELOG.md, LICENSE, .gitignore; new build/tool configs require a real root-level consumer |
| app/mamxanh-frontend/ | Frontend source, tests, assets and configuration | React component, Playwright test, package.json and tool configuration; place files by the app's established feature structure |
| app/mamxanh-backend/ | Backend source, tests, configuration and migrations | Java classes/tests, pom.xml, and the implemented Flyway baseline migration |
| database/ | Database usage guide, deliberate SQL snapshot, demo seed and diagnostic queries | `schema.sql` is the manual bootstrap snapshot synchronized with the implemented Flyway baseline migration; Flyway owns executable migration history |
| docs/requirements/ | Maintained product and software requirements | PRD owns high-level product intent; root SRS owns current scope, context and stable-ID registries; docs/requirements/srs/ owns detailed FR, BR, and NFR specifications |
| docs/architecture/ | Current high-level system structure and selected technology baseline | ARCHITECTURE owns runtime boundaries; TECHNOLOGY-STACK owns technology purpose, rationale, trade-offs and TBD choices |
| docs/testing/ | Project-level verification strategy | Strategy and quality evidence policy, not a test-case catalog or claim that tests exist |
| docs/api/ | Maintained API integration guide and OpenAPI contract | Generated OpenAPI owns runtime endpoint contract; committed `openapi.yaml` is the generated snapshot validated against runtime in CI; API.md owns shared integration conventions |
| docs/decisions/ | Durable project/workflow decisions and rationale | Numbered ADR with context, decision, consequences and unresolved points |
| docs/demo/ | Local demo runbooks and sample data for demonstrations | Keep sample credentials environment-backed; never store passwords or password hashes in demo files |
| docs/diagrams/Activity/ | Maintained activity diagram source and exports | Name by feature; link to the relevant SRS identifiers |
| docs/diagrams/UseCase/ | Maintained use-case diagram source and exports | Name by module; do not invent a second requirement source |
| docs/diagrams/ERD/ | Data-model diagram source and exports | Sync with approved model/migrations |
| docs/diagrams/C4 Container Diagram/ | Maintained C4 container diagram source and exports | Sync with runtime architecture and container boundaries |
| docs/showcase/ | Reader-facing product showcase documents, architecture overview and screenshots (Category A) | Keep aligned with verified baseline evidence; no administrative metadata headers |
| docs/research/ | Reusable, source-backed findings | Record research date and applicability; research does not approve a requirement |
| .github/ISSUE_TEMPLATE/ | Issue form configuration | Intake forms; not copies of live Issues |
| .github/ | GitHub configuration and PR template | labels.yml, pull_request_template.md; workflows only when authorized |
| .agents/skills/ | Reusable agent procedures and their own references/templates | Each skill lives in one folder with SKILL.md; no product requirements here |
| .agents/repo-contract.yml | Machine-readable routing and maintenance contract | Keep aligned with this register and AGENTS.md |
| .agents/outputs/<task>/ | Agent-generated artifacts, ignored by default | Explicitly requested drafts/exports are temporary; `.agents/outputs/bugs/` is the narrow tracked exception for one-file-per-bug records and its metadata index, but remains non-authoritative agent output |
| OS temporary directory | Disposable verification artifacts and local backups | Keep these out of project documentation |

Backend source subdirectories, migration location and frontend feature structure must follow the actual scaffold once it exists; this policy does not create a new application architecture.

Examples: a recipe form belongs in app/mamxanh-frontend/, its API service in app/mamxanh-backend/, an AI entitlement or technical rate-limit rule in SRS, an integration boundary in ARCHITECTURE, and a durable provider-selection rationale in docs/decisions/. Task status belongs on its GitHub Issue/Project item.

## Maintained document register

Only entries below are maintained documentation. Read entries by task, not as a mandatory reading list.

| Path | Function and authority | Read when |
|---|---|---|
| ../AGENTS.md | Portable agent entry point, read scope and skill routing | Starting a new agent session |
| ../README.md | Product overview and implementation state | General onboarding |
| ../CONTRIBUTING.md | Operational Git/Issue/PR/release rules | Contributing or reviewing changes |
| ../CHANGELOG.md | Historical changes, not current progress | Updating notable changes or investigating history |
| README.md | File placement and document registry | Creating/moving files or routing documentation |
| requirements/PRD.md | High-level product summary, Requirements / Implementation Baseline v2.0.0 | Product intent and scope |
| requirements/SRS.md | Root software requirements specification, current scope, actors, system context, stable-ID registries and cross-cutting information; Requirements / Implementation Baseline v2.0.0 | Scoping, routing, identifying current requirements, or reading system context |
| requirements/srs/FUNCTIONAL-REQUIREMENTS.md | Detailed FR definitions, triggers, preconditions, exceptions, and canonical acceptance criteria; Requirements / Implementation Baseline v2.0.0 | Implementing or verifying functional behavior and acceptance criteria |
| requirements/srs/BUSINESS-RULES.md | Detailed BR definitions, rationale, constraints, and business logic; Requirements / Implementation Baseline v2.0.0 | Implementing or verifying business rules and constraints |
| requirements/srs/NON-FUNCTIONAL-REQUIREMENTS.md | Detailed NFR definitions, measurable targets, quality constraints, and verification criteria; Requirements / Implementation Baseline v2.0.0 | Architecture, performance, security, reliability, or quality assurance work |
| requirements/use-cases/README.md and `*.md` | Use Case Specification contract, module index, actor/system interactions and Acceptance Coverage mappings; FR remains the owner of required behavior and canonical Acceptance Criteria | Designing, implementing or testing actor-goal flows |
| archive/requirements/v1/ | Frozen historical Requirements Baseline v1; not a current implementation source | Comparing historical requirements or investigating past decisions |
| architecture/ARCHITECTURE.md | High-level runtime parts, boundaries, communication paths, trust boundaries and architectural constraints | Architecture or cross-component integration work |
| architecture/BACKEND-PACKAGE-STRUCTURE-PROPOSAL.md | Approved Backend package structure specification; mandatory architectural standard for all Backend source code and package placement | Planning, implementing or reviewing any Backend package, class or vertical slice |
| architecture/TECHNOLOGY-STACK.md | Selected technologies, purpose, rationale, benefits, trade-offs and unresolved choices | Dependency or technology decisions |
| testing/TEST-STRATEGY.md | Project-level test levels, evidence boundaries, traceability, coverage interpretation and completion relationship | Test planning, quality gates or verification design |
| api/API.md | Cross-team API integration guide, Springdoc runtime authority, YAML export and CI snapshot-validation workflow, Scalar usage, shared conventions and authentication flow, Active | Frontend/Backend integration, API contract or manual API testing |
| api/openapi.yaml | Generated and committed Springdoc runtime OpenAPI snapshot; CI checks it against the running Backend | Inspecting or integrating with the current API contract |
| decisions/001-team-workflow.md | Branch/release decision and rationale | Workflow changes |
| decisions/002-five-member-team-operating-agreement.md | Team responsibilities and coordination | Team process |
| decisions/WORKFLOW-SOURCES.md | Evidence behind workflow conventions | Reconsidering a workflow decision |
| research/similar-products-benchmark.md | Dated external research, non-authoritative | Relevant product comparison |
| research/ai-streaming-sse-evaluation.md | Technical architecture, feasibility, and trade-off evaluation for AI Assistant SSE Streaming; Active | Planning or implementing real-time streaming for AI chat |
| demo/DEMO_ACCOUNTS.txt | Local demo account identifiers and fixture overview; password is supplied through the Backend environment, not stored in this file | Preparing a local demo |
| demo/bai-dang-cong-thuc-demo.txt | Illustrative recipe-post sample for manual entry through the Expert UI | Demonstrating recipe authoring |
| diagrams/Activity/README.md | Activity diagram conventions | Creating/updating activity diagrams |
| diagrams/UseCase/README.md | Use-case diagram conventions | Creating/updating use-case diagrams |
| diagrams/ERD/README.md | ERD workspace guide and current data-model scope; see the guide for artifact-specific status | Creating/updating the data model |
| diagrams/ERD/data-dictionary.md | Data Dictionary & Traceability Matrix for the 22-table model, including column definitions, FR/BR/UC/AC traceability and database constraints | Designing or implementing the database, columns, FKs, constraints and indexes |
| diagrams/C4 Container Diagram/README.md | C4 container diagram conventions and current diagram review findings; Under Review | Creating/updating container architecture |
| showcase/PRODUCT-OVERVIEW.md | Reader-facing product overview (Category A) | Reviewing product value and role capabilities |
| showcase/SYSTEM-ARCHITECTURE.md | Reader-facing system architecture summary (Category A) | Reviewing runtime boundaries and AI Agent structure |
| showcase/ENGINEERING-CHALLENGES.md | Reader-facing technical challenges and known limits (Category A) | Reviewing technical depth and CI/test evidence |
| showcase/TEAM-CONTRIBUTIONS.md | Team members and verified contribution links (Category A) | Reviewing team attribution |
| showcase/DEVELOPMENT-HISTORY.md | Git-verified development milestones (Category A) | Reviewing project timeline |
| showcase/DEMO-GALLERY.md | Verified frontend screenshot gallery (Category A) | Reviewing visual demo evidence |
| ../app/mamxanh-frontend/README.md | Frontend setup/state, Playwright commands and contribution guidance | Frontend work |
| ../app/mamxanh-backend/README.md | Backend setup/state and contribution guidance | Backend work |
| ../database/README.md | SQL/Flyway ownership and database state | Database work |
| ../.github/pull_request_template.md | PR evidence and release checklist template | Opening or reviewing a PR |

Paths above are relative to docs/. Skill procedures are registered separately in AGENTS.md and are not onboarding documents. Generated output, scratch files and unknown files are excluded.

## Creating, moving and retiring documents

1. Check whether an existing registered document owns the information. Update that document instead of creating a duplicate.
2. Choose an allowed folder. If none fits, propose the concrete location and purpose before adding a new maintained category; do not use root as a fallback.
3. For a new durable document, classify it under the Document Metadata Policy and add a register entry with purpose, authority and read trigger in the same change. Add document metadata only when required by its category. Use a descriptive kebab-case filename; numbered prefixes are reserved for ordered ADRs.
4. Update incoming relative links when moving a document. For Category B, update File metadata, preserve Created and adjust document version when warranted; Category A has no document-version requirement. Preserve Category C schemas.
5. When a worksheet/draft has fulfilled its purpose, retain confirmed decisions in the authoritative document, remove navigation/Related Docs references and delete only with user authorization. Historical changelog entries may mention retired paths without making them reading targets.
6. An unregistered file is ignored for documentation discovery, not automatically deleted, rewritten, catalogued or metadata-standardized.
7. Return audit results in chat. Do not recreate reports directories because an old skill example mentions them. Explicitly requested exports go under `.agents/outputs/<task>/` and never enter this register; the separately governed `.agents/outputs/bugs/` exception is managed by `bug-recording` and is not maintained project documentation.

## Evidence-triggered future documents

Do not create empty documents to complete a checklist. A future authorized documentation task may create and register:

- `development/DEVELOPMENT.md` only after real frontend/backend scaffolds and verified day-to-day development, build, test and migration commands exist.
- `setup/SETUP.md` only after a clean checkout can be configured, started and verified end-to-end with tested steps.
Until each trigger is satisfied, workspace READMEs and implementation artifacts may record verified local facts without pretending that a maintained cross-project guide exists.

## Progress and evidence

GitHub Issues/Projects own assignments, estimates, dates, status and blockers. Linked PRs own review and verification evidence. No per-member reports, weekly report files or parallel local progress tracker are required. Long-lived technical decisions extracted from discussion belong in ADRs; progress snapshots do not.
