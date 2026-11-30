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