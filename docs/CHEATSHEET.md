# Playwright Cheatsheet

## Syntax
| Pattern | Example | Use for · my common mistake |
|---|---|---|
| const | `const username = 'standard_user';` | Fixed value · text needs quotes `' '` |
| template literal | `` `Hello ${username}` `` | Insert a variable into text · backtick, not `'` · `${variable}` not `${'value'}` |
| object | `const user = { username: 'standard_user', password: 'secret_sauce' };` | Group related data by label (test data row) · `{ }` not `( )` · `:` not `=` · read: `user.username` |
| array | `const users = ['standard_user', 'locked_out_user'];` | Ordered list of same-type items · `[ ]` · first = `users[0]` · count = `users.length` |
| arrow function | `const greet = (name: string) => { return `Hello ${name}`; };` | Reusable step with input → output (like an SOP) · call: `greet('Hung')` |
| async / await | `const wait = async () => { await page.goto('/'); };` | `async` = this function has steps to wait for · `await` = wait here · missing await → false pass/fail |
| import / export | `export class LoginPage {}` → `import { LoginPage } from '../pages/LoginPage';` | Share code between files · `{ }` · no export → "has no exported member" |
| test + expect | `test('name', async ({ page }) => { await page.goto(url); await expect(page).toHaveTitle('Swag Labs'); });` | One test case = steps + check · every browser step and every expect needs `await` |

**Always:** lowercase `const` · Cmd+S before running (watch for ● on the tab)

## UI

Khuôn chung: `await <TÌM phần tử>.<THAO TÁC>();` · `await expect(<CÁI CẦN KIỂM>).<KIỂM>(<mong đợi>);`
getBy = TÌM · toHave/toBe/toContain = KIỂM

### Mở trang
- `await page.goto('https://www.saucedemo.com');` → mở trang web

### TÌM (locator) — ưu tiên từ trên xuống
- `page.getByRole('button', { name: 'Login' })` → tìm theo vai trò + tên người dùng nhìn thấy (bền nhất, giống cách người dùng thấy)
- `page.getByPlaceholder('Username')` → tìm ô nhập theo chữ mờ gợi ý bên trong
- `page.getByText('Products')` → tìm theo chữ hiển thị (khớp một phần, dễ bắt nhầm → cẩn thận)
- `page.getByTestId('login-button')` → tìm theo data-test do dev gắn (dùng khi không có role/tên rõ ràng). ĐỪNG ĐOÁN tên → Pick locator / Inspect

### Thao tác
- `.fill('standard_user')` → điền chữ vào ô
- `.click()` → bấm

### KIỂM (assertion)
- `expect(page).toHaveURL(/inventory/)` → URL trang chứa chữ (dùng `page`, không cần getBy)
- `expect(<locator>).toBeVisible()` → phần tử đang hiện
- `expect(<locator>).toHaveText('1')` → chữ trong phần tử ĐÚNG BẰNG
- `expect(<locator>).toContainText('locked out')` → chữ trong phần tử CÓ CHỨA (phân biệt hoa/thường)
- `expect(<locator>).toHaveCount(0)` → số phần tử tìm thấy = 0 (biến mất hẳn)
- `expect(<locator>).not.toBeVisible()` → `not` = đảo ngược mọi kiểm (không hiện)

### Precondition
- `test.beforeEach(async ({ page }) => { ...login... });` → chạy TRƯỚC MỖI test trong describe

## CLI + config
| Muốn | Lệnh |
|---|---|
| Chạy tất cả / 1 file | `npx playwright test` / `... test tests/ui/login.spec.ts` |
| Theo project / tag / trừ tag | `--project=api` / `--grep @smoke` / `--grep-invert @flaky` |
| Debug | `--ui` · `--headed` · `--trace on` |
| Soi flaky | `--repeat-each=5` · `--retries=2` |
| Báo cáo / sinh code | `npx playwright show-report [thư mục]` · `npx playwright codegen <url>` |

Config (mặc định cho mọi lần chạy; CLI ghi đè 1 lần):
testDir · projects · retries · reporter · use: { baseURL, testIdAttribute, trace }

## API 1 (GET)
test('...', async ({ request }) => {
  const response = await request.get(`/booking/${id}`);
  expect(response.status()).toBe(200);
  const body = await response.json();
  expect(body).toHaveProperty('firstname');
});
Status: 200 OK · 201 Created · 204 No Content · 400 sai dữ liệu · 401 chưa xác thực (ai?) · 403 không có quyền · 404 không thấy · 500 lỗi server
## API 2 — POST / PUT / PATCH / DELETE + token
| Mẫu | Dùng làm gì |
|---|---|
| `async ({ request }) =>` | Test API dùng `request`; test UI dùng `page` (fixture = đồ nghề phát sẵn) |
| `request.post('/auth', { data: { username, password } })` | Lấy token → `(await res.json()).token` |
| `request.post('/booking', { data: bookingData })` | Tạo mới → `(await res.json()).bookingid` |
| `request.put(url, { data: {...bookingData, firstname: 'Linh'}, headers })` | Thay TOÀN BỘ (gửi đủ field) |
| `request.patch(url, { data: { firstname: 'Linh' }, headers })` | Sửa MỘT PHẦN (chỉ field cần đổi) |
| `request.delete(url, { headers })` | Xoá → restful-booker trả 201, GET lại → 404 |
| `headers: { 'Cookie': \`token=${token}\` }` | Gửi token (restful-booker dùng Cookie) |
| `...bookingData` | Chép hết field của object vào object mới |
| Negative auth | Gửi DELETE KHÔNG headers → expect 403 (chuẩn HTTP: 401; expected lấy theo spec) |
| Khuôn tên test | `'đối tượng: hành động → kết quả'` — vd `'booking: delete without token → 403'` |
## API test design (checklist cho 1 endpoint)
| Loại | Ví dụ POST /booking → kỳ vọng |
|---|---|
| Positive | body đủ → 200 + bookingid + GET khớp |
| Negative | thiếu firstname / totalprice "abc" → 400 |
| Auth | không token → 200 (POST public theo spec) · DELETE không token → 403 |
| Boundary | totalprice -1 → 400 · 0 theo spec · 1 → 200 |
| JSON structure | toHaveProperty('bookingid'), booking.firstname… |
| Cleanup | cuối test DELETE (Cookie token) → 201 |
- Test data: mỗi test tự tạo + tự dọn · password qua process.env (CI: secrets)
