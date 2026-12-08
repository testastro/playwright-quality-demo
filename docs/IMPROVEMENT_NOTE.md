# Improvement notes

## R1 – Syntax (2026-11-30)
- Wrote `Const` → keywords are lowercase: `const`, `test`, `await`.
- Mixed brackets → object `{ }` · array `[ ]` · call a function `( )` · import `{ }`.
- Used `'...${x}'` → `${}` only works inside backticks; put the variable name, not the value.
- Ran code before saving (● on tab) → Cmd+S first; turn on Auto Save.
## R2 – UI commands (30/11)
- Đoán test id (error_message, checkout_complete_container) → ĐỪNG ĐOÁN: Pick locator / Inspect. Log "waiting for getBy..." = lỗi ở phần TÌM.
- Trộn getBy + toHave (getByHaveText) → getBy = TÌM, toHave = KIỂM. Khuôn: await expect( CÁI CẦN KIỂM ).toHave...( MONG ĐỢI );
- Gõ sai tên file lần 4 (card.spec.ts), chạy nhầm file → gõ vài chữ đầu + Tab; đọc tên trên tab VS Code trước khi chạy.
- Object dùng ; thay , · gõ tay test data (serect) · await(...) bọc ngoặc → phẩy giữa các nhãn; copy data; await không cần ngoặc.
## R3 (02/12) – CLI + config
- Quên --grep / --grep-invert → nhớ: Filter trong Excel / Filter ngược, viết liền không cách
- Lệnh = npx playwright test + [file/filter] + [--công tắc]; show-report và codegen KHÔNG có chữ test
- Lại viết expect page → nhớ "Chờ–Kiểm–Cái gì–Phải thế nào": await expect(page).toHaveURL(...)
- show-report cần THƯ MỤC, không phải file index.html; kéo thư mục vào terminal để dán đường dẫn
## R4 (02/12) – API GET
- Lại đóng test bằng }; → mở ( { thì đóng } ) : "đóng hộp trong trước"
- Quên baseURL khi chạy file API bằng project chromium → test.use({ baseURL: '...' }) ở đầu file
- status() = nhãn phong bì (không await) · json() = mở thư đọc (phải await)
- id "không tồn tại" phải thật lớn (999999999), không thì có ngày test fail vì data thật
## R5 — API CRUD + token (2026-12-06)
| Lỗi tôi hay mắc | Cách nhớ |
|---|---|
| Chạy `--project=api` cho file practice → "No tests found" | Project `api` chỉ tìm trong `tests/api` (testDir). File practice → `--project=chromium` |
| Chạy test khi file chưa lưu → kết quả cũ | Tab có chấm ● = chưa lưu → Cmd+S trước khi chạy |
| Gọi GET nhưng không `expect` → false pass | Biến bị mờ = chưa dùng = chưa kiểm gì |
| Kiểm 403 trên response của POST | Tên biến không đổi loại request. `expect` phải đặt trên đúng response cần kiểm |
| DELETE `/booking` không có id → 404 | Negative test cần 2 nhịp: POST lấy id → DELETE `/booking/${id}` không headers |
| Quên khác biệt PUT/PATCH | PUT = nộp lại cả bộ hồ sơ · **P**ATCH = **P**hần (phiếu đính chính) |
| Nói "can change" khi ý là không được phép | Câu security: nhấn **CANNOT** |
## R6
- test.use({ baseURL: '...' }) → luôn là object có nhãn, không truyền chuỗi trơn
- request.get / .json() → luôn có await ("hỏi server thì phải đợi"); status() có ngoặc
- Expected lấy từ spec: API trả 500 thay vì 400 → log bug, KHÔNG sửa test cho xanh
- PUT = nộp lại cả bộ hồ sơ (thiếu field → lỗi) · PATCH = tờ đính chính (sửa 1 field)
