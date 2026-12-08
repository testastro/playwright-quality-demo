# PROGRESS — Playwright 4-week learning project

> Dán toàn bộ file này vào chat ở đầu mỗi buổi học (prompt: "Continue. Here is my PROGRESS.md").
> Cuối mỗi buổi: tick checklist + thêm 1 dòng vào Session log + commit.

**Owner:** Hung Phan · **Start:** Sat 2026-10-31 · **End:** Fri 2026-11-27 · **Rhythm:** Mon–Sat, 14:00–15:30 (Sunday off)
**Week dates:** W1 31/10–06/11 · W2 07/11–13/11 · W3 14/11–20/11 · W4 21/11–27/11 (D1 = Saturday, D2–D6 = Mon–Fri)
**Current position:** Week 1 · Day 2
**Rule:** Behind schedule → cut Stretch, never MVP. Stuck > 20 min → ask Claude Code to debug.

---

## Checklist

### Week 1 — Foundations + UI (saucedemo.com) · MVP: 5 UI tests on GitHub
- [x] D1 Install Node LTS, VS Code + Playwright extension, Git · GitHub repo · `npm init playwright@latest` (TS, + GitHub Actions) · sample tests pass
- [x] D2 TypeScript basics via sample test (variables, functions, objects, import/export, async/await) · run codegen on saucedemo
- [x] D3 HTML + DevTools + locators · tests: **login success**, **locked-out user error**
- [x] D4 Git add/commit/push · tests: **add to cart (badge = 1)**, **remove from cart**
- [x] D5 Test: **complete checkout** · debug with UI mode + Trace Viewer · beforeEach
- [x] D6 Buffer + review + quiz
- [x] ✅ **Checkpoint W1:** 5 UI tests pass locally and are on GitHub
- [x] _Stretch:_ simple Page Object Model for login

### Week 2 — API testing with Playwright `request` (restful-booker) · MVP: 4 API tests
- [x] D1 HTTP basics (method, URL, status, headers, JSON) · first **GET** test
- [x] D2 Assert JSON body · **GET by id** + **404 negative** test
- [x] D3 **POST create booking** → verify with GET
- [x] D4 Auth token → **DELETE (or PUT)** booking
- [x] D5 Folders `tests/ui`, `tests/api` · `@smoke` tags · README v1
- [x] D6 Concept: **test pyramid** + review
- [x] ✅ **Checkpoint W2:** 5 UI + 4 API tests pass, organized, README v1
- [x] _Stretch:_ create data via API before a UI test

### Week 3 — CI/CD with GitHub Actions · MVP: tests run on push/PR, failing PR blocked
- [ ] D1 YAML basics · read generated workflow line by line · first CI run green
- [ ] D2 Break a test on purpose · read logs · download report artifact · fix
- [ ] D3 Branch → Pull Request → automatic check
- [ ] D4 Flaky tests: retries, trace on retry, quarantine tag, root cause
- [ ] D5 Branch protection + required status check (first quality gate)
- [ ] D6 Concept: **pipeline stages** + review
- [ ] ✅ **Checkpoint W3:** a PR with a failing test cannot be merged
- [ ] _Stretch:_ scheduled nightly full run

### Week 4 — Reporting, quality gate, story · MVP: report + gate rules + WHY.md + demo
- [ ] D1 HTML report artifact + GitHub job summary
- [ ] D2 Written gate rules · demo a blocked PR
- [ ] D3 Concept: **DORA metrics** and QA's influence
- [ ] D4 `docs/WHY.md` (1 page: context, options, choices, trade-offs, at scale)
- [ ] D5 README how-to-run + 5-minute demo script · rehearse once
- [ ] D6 Mock CTO interview on this repo (English)
- [ ] ✅ **Checkpoint W4:** repo public, CI green, demo rehearsed
- [ ] _Stretch:_ report on GitHub Pages · status badge

---

## Concepts — can I explain it in 60–90s in English?
| Concept | Not yet | Shaky | Confident |
|---|---|---|---|
| Pipeline stages | ☐ | ☐ | ☐ |
| Quality gate | ☐ | ☐ | ☐ |
| Test pyramid | ☐ | ☐ | ☐ |
| Flaky test handling | ☐ | ☐ | ☐ |
| DORA metrics | ☐ | ☐ | ☐ |

---

## Session log
### W1 D1 · 2026-10-31 · ~95 min
- Done: Node/VS Code/Git installed, Playwright project created, 6 sample tests pass, repo public on GitHub.
- Stuck / error: git email typo (fixed + amend); push rejected — token missing `workflow` scope (fixed).
- Learned: CI files need a separate `workflow` permission; UI error messages can be vague — read the raw terminal log.
### W1 D2 · 2026-11-02
- Done: read example.spec.ts line by line; TS basics (const, object, array); codegen login test on saucedemo with toHaveURL assertion — passes.
- Stuck / error: typo in password from codegen; test without expect still passed (false pass).
- Learned: test() = test case, await = wait for each step, expect = expected result; no assertion = no real test.
## W1·D3 — 2026-11-03 — Locators + 2 login tests
- Done: tests/ui/login.spec.ts — 2 tests pass (valid login, locked-out user) using getByRole/getByPlaceholder/getByTestId; removed sample files.
- Stuck: expect('error') passed a string instead of a locator; VS Code auto-added a wrong import.
- Learned: locator priority (role > placeholder/label > test id > avoid CSS); positive + negative tests; refactor without changing results.
## W1·D4 (2026-11-04) Done: tests/ui/cart.spec.ts – add to cart (badge=1), remove (badge hidden); 6 passed; pushed.
- Stuck: steps placed directly in test.describe (no test()) → "No tests found"; GitHub push error once (retry OK).
- Learned: git status → add → commit → push; every test must set up its own data (independent tests).
## W1·D5 (2026-11-05) — Done
- Done: checkout E2E test; login moved to beforeEach in cart.spec.ts; used UI mode + Trace Viewer; 5 UI tests (15 passed on 3 browsers), pushed.
- Stuck: first run failed – missed the cart-icon click; getByText is case-insensitive/partial → use getByRole('heading').
- Learned: read errors as Expected vs Actual; trace separates "wrong test" from "app bug".
## W1·D6 — Ôn tập + Checkpoint tuần 1 (2026-11-06) ✅
- Done: Suite 15 passed; quiz 8 câu; Stretch POM: pages/LoginPage.ts, dùng trong test login success.
- Stuck: Click Login 2 lần (trong POM + trong test) → timeout "element detached from DOM" → xoá dòng trùng.
- Learned: POM = SOP dùng chung, sửa 1 chỗ thay vì nhiều file. Cần ôn: playwright.config.ts (projects, testIdAttribute), codegen phải thêm expect.
- Checkpoint W1: ĐẠT (5 UI test trên GitHub).

## W2·D1 (08/11) — Done: tests/api/booking.spec.ts GET /booking pass (status 200, list not empty); baseURL; project "api" → suite 16 passed.
- Stuck: /booking/2 trên browser trả 418 vì header Accept: text/html → hiểu vai trò của header.
- Learned: API test = kiểm tầng dưới UI, nhanh & ổn định hơn; kiểm status trước khi đọc body; test phải fail được mới đáng tin.
## W2·D2 - Done: 2 API test mới (GET /booking/:id kiểm field, unknown id → 404); suite api 3 passed.
- Stuck: Viết test GET by id (lấy id từ list + template literal); nhầm list[999999999] (vị trí) với id.
- Learned: res.json() + toHaveProperty (kể cả field lồng nhau), positive vs negative test, đọc lỗi Expected/Received, expected result lấy từ spec.
## W2·D3 · 2026-11-10 · POST tạo dữ liệu rồi verify — Done
- Done: POST /booking → lấy bookingid → GET /booking/:id → toEqual(bookingData); test data tách thành const bookingData. Suite api 4 passed.
- Stuck: thiếu `{` sau `data:` (2 lớp ngoặc options/body); khai báo biến giữa lời gọi post; xoá mất `});` cuối test.
- Learned: request body/payload, round-trip test (ghi rồi đọc lại), toEqual so cả object vs toBe so một giá trị, test data dùng chung.
## W2·D4 – Auth token + DELETE (2026-11-11)
- Done: POST /auth → token; test DELETE (create → delete 201 → GET 404); credentials via process.env. Suite api 6 passed.
- Stuck: thiếu `});` cuối test; trùng tên const `response` khi copy-paste; đặt 404 sai bước (DELETE trả 201).
- Learned: token = "visitor badge"; 403 = no permission; status 200 không đủ – phải kiểm body; không hard-code password (Git history giữ mãi).
## W2·D5 — 2026-11-12
- Done: ran tests by layer (api 6 passed/3s, ui 15 passed/17s); @smoke on 4 tests (8 passed/5.2s); README v1 on GitHub
- Stuck: README first draft over-claimed (CI, terms I can't explain yet) → trimmed
- Learned: smoke = fast critical-path feedback; README = executive summary, only claim what you can explain
## W2·D6 — Test pyramid + Checkpoint W2 (2026-11-13) ✅
- Done: Pyramid (UI 5 / API 6 / Unit = dev team owns). Timing chromium: API ~0.47s/test, UI ~0.72s/test. Quiz W2. Stretch: fast-login via cookie. Checkpoint W2: PASSED.
- Stuck: forgot test.only/forbidOnly and --project vs --grep; typo in filename (fast-loin) again.
- Learned: Layer ≠ purpose (smoke cuts across layers). Setup via shortcut, verify via UI.
## W3·D2 — Done: CI đỏ có chủ đích (Productz) → đọc log + tải artifact playwright-report (3 failed/21 passed) → sửa → CI xanh 24 passed.
- Stuck: chưa nhớ thứ tự các step trong workflow (đã ôn lại bằng ví dụ phòng test trống).
- Learned: artifact, retries trên CI, stop the line, revert, phân loại lỗi (product/test/env).
## W3·D3 — Done: branch → PR #1 → CI green (24 passed) → merged.
- Stuck: confused `pull` (download code) with `pull_request` (merge request).
- Learned: PR = change request with automatic checks; main stays green.
## W3·D4 — Done: fake flaky test (20% fail), --repeat-each, retries → "flaky" label, @flaky quarantine + --grep-invert, root cause = uncontrolled data.
- Stuck: forgot tag syntax ({ tag: '@...' }), forgot why branch push doesn't trigger CI.
- Learned: retry-pass is still flaky; fix the input, don't hide with retries.
## W3·D5 — Done: branch protection on main (require PR + required check `test`, no bypass); PR #4 failing test was blocked → fixed → merged. Checkpoint W3 passed. Screenshot: docs/images/pr-blocked-by-gate.png
- Stuck: forgot --grep vs --grep-invert; thought CI re-ran because of the gate (it re-runs on every push to an open PR).
- Learned: a gate nobody can bypass is proven only when it blocks something; overrides need a named role + reason + log.
## W3·D6 — Pipeline stages + Checkpoint W3 (2026-11-20)
- Done: mapped 7 stages (trigger→install→build→test→report→gate→deploy) to repo; docs/PIPELINE.md with owners; docs/SYNTAX.md (8 patterns). Checkpoint W3 passed.
- Stuck: build ≠ install browsers; merge ≠ deploy; gate must be BEFORE deploy.
- Learned: owner = a role, not a tool; gates go before risky steps, monitoring after deploy.
## W4·D1 (21/11) Done — list/html/json reporters, CI job summary (24 passed/0/0) + artifact; actions @v4 → @v7 (Node 24).
- Stuck: YAML indentation (run: deeper than if:); almost opened PR in the wrong repo; template literal backticks.
- Learned: report per audience (list → CI log, html → debugger, summary → manager); 24 = test runs, not test cases.
## W4·D2 · Quality gate rules + blocked PR demo — 24/11 (planned 23/11)
- Done: docs/QUALITY_GATE.md (any failing test in required check blocks merge; Lead/QAM can override); compared rules with branch protection settings; rehearsed blocked-PR demo.
- Stuck: … (chị điền: chỗ nào khó sáng nay, nếu không có ghi "none")
- Learned: a gate is only real if it's automated, required, and override needs a written reason + follow-up ticket.
## W4·D3 · DORA metrics — 24/11
- Done: 4 DORA metrics + how QA affects each; docs/DORA.md (5 lines incl. flaky risk) merged via PR.
- Stuck: lead time definition (commit → production, not regression time); forgot to save file before commit → empty file, redid on new branch.
- Learned: QA impacts all 4 metrics — fast automated tests make releases cheap; gate lowers CFR; nightly + trace cut time to restore; flaky tests hurt all.
## W4·D4 (25/11) – Done: docs/WHY.md (Context, Options, Decisions, Trade-offs, At team scale), PR #15 merged.
- Stuck: couldn't name the 3-browser trade-off alone; WHY.md mostly drafted with tutor help.
- Learned: trade-off pattern "We get X, but we pay Y"; WHY.md answers the CTO's "why" in advance.

## R1 – Syntax review (2026-11-29 → 11-30)
- Done: quiz 2/5 → wrote 8 syntax patterns from blank (scratch.ts + skeleton.spec.ts 1 passed), explained cart.spec.ts, CHEATSHEET Syntax.
- Stuck: brackets mix-up ({ } vs ( ) vs [ ]), `Const` capital, unsaved file before running.
- Learned: test isolation — each test gets a fresh page, so login lives in beforeEach.
### R2 – UI commands (30/11)
- Done: viết lại từ trang trắng login (2), cart + beforeEach (2), checkout (1) — tất cả pass, 2 gợi ý; CHEATSHEET mục UI.
- Stuck: đoán test id (error_message, checkout_complete_container); gõ sai tên file card.spec.ts.
- Learned: getBy = TÌM, toHave = KIỂM; đừng đoán locator → Pick locator; getByRole > getByTestId > CSS.
## R3 (02/12) – CLI + debug + config
- Done: 12 lệnh CLI (grep/grep-invert/project/ui/headed/repeat-each/retries/trace/show-report/codegen), 7 khoá config, fail → UI mode → git restore
- Stuck: nhóm lệnh debug/công cụ (headed, repeat-each, show-report, codegen); show-report cần thư mục không phải file
- Learned: CI khác máy local (máy sạch, chậm, thiếu biến) → Log → Trace → Compare → Fix → Green
## R4 (02/12) – API: GET + assertion
- Done: tự viết 3 test API từ trang trắng (GET list 200, GET by id toHaveProperty, unknown id 404) – 3 passed; 8 status code
- Stuck: quiz json()/toHaveProperty, bảng status code; đóng test }; ; quên baseURL
- Learned: 401 = ai? (authentication), 403 = không được phép (authorization); API test nhanh + ổn định → pyramid
## R5 — API: POST/PUT/PATCH/DELETE + token + negative (04/12 + 06/12)
- **Done:** Chuỗi auth → POST → GET → PATCH → DELETE 201 → GET 404 + negative DELETE không token → 403, 2 passed. Thí nghiệm PUT thiếu field fail vs PATCH pass. Nói 60s tự nói trước, nói lại đủ 4 ý.
- **Stuck:** Đặt tên test; kiểm `expect` trên nhầm response (POST thay vì DELETE); DELETE thiếu id → 404. 2 lần gợi ý.
- **Learned:** PUT = thay toàn bộ, PATCH = sửa một phần; negative auth test = kiểm security; `--project` theo testDir; biến mờ = chưa expect (false pass).
## R6 — 2026-12-08 · API test design + test data
- Done: checklist 6 loại cho POST /booking; tự viết test thiếu firstname (phát hiện bug 500 thay vì 400) + test tự tạo/tự dọn data có token; process.env (API_PASSWORD=wrong → 403); nói 60s 2 lần.
- Stuck: test.use thiếu { baseURL: }; thiếu await khi GET (.resolves) → "Request context disposed"; quên PUT vs PATCH.
- Learned: expected lấy từ spec, không từ hành vi hiện tại; mỗi test tự tạo và tự dọn data; password qua biến môi trường.