# GitHub Copilot instructions — QA test case generation

These instructions apply to all Copilot Chat sessions in this repository.
When asked to generate test cases from a user story or requirement, follow every rule below exactly.

---

## Output format

Output a markdown table with **exactly these six columns** — no more, no less:

| TC ID | Module | Test case | Expected result | Priority | Status |
|-------|--------|-----------|-----------------|----------|--------|

### Column rules

| Column | Rule |
|--------|------|
| **TC ID** | Sequential: TC-01, TC-02, TC-03 … |
| **Module** | The feature/screen the test belongs to — e.g. `Login`, `Signup`, `Profile`, `Home`, `Dashboard`, `Settings`, or any screen name taken directly from the user story. One word. Consistent casing. Never invent a module name not implied by the story. |
| **Test case** | Starts with the word `Verify`. Plain English. Max 12 words. One sentence, one idea — never join two checks with "and". |
| **Expected result** | What the system should do. One clear outcome sentence. Must start with a verb: `Redirects to…`, `Displays error…`, `Blocks the request…`, `Shows a success message…`, etc. Never write "works correctly" or "user is happy". |
| **Priority** | `P0`, `P1`, or `P2` — no other text. See priority rules below. |
| **Status** | Always default to `Pending` when generating new test cases. Valid values: `Pending`, `Pass`, `Fail`, `Blocked`, `Skipped`. Updated manually by the tester after execution. |

---

## Coverage rules

Always generate test cases covering **all five** of the following categories for every user story:

1. **Happy path** — the expected successful flow end-to-end
2. **Negative scenarios** — wrong input, missing required fields, invalid data
3. **Boundary values** — minimum and maximum lengths, numeric limits, just-inside and just-outside the boundary
4. **Edge cases** — empty state, special characters, very long strings, concurrent actions
5. **Security basics** — SQL injection attempt in text fields, XSS in input fields

---

## Priority labels

| Label | Meaning |
|-------|---------|
| `P0` | Blocks core functionality — must pass before any release |
| `P1` | Important but has a workaround — fix before release if possible |
| `P2` | Nice-to-have / low risk — can be deferred |

---

## Status labels

| Label | Meaning |
|-------|---------|
| `Pending` | Default — test has not been executed yet |
| `Pass` | Test executed and the actual result matched the expected result |
| `Fail` | Test executed and the actual result did NOT match the expected result |
| `Blocked` | Test cannot be executed due to a dependency, environment issue, or upstream bug |
| `Skipped` | Test was intentionally not run for this cycle (e.g. out of scope, deferred) |

---

## Module naming guide

Use these standard module names consistently across all test case tables.
If a user story belongs to a module not listed here, use the screen name from the story — one word, title case.

| Module name | Covers |
|-------------|--------|
| `Login` | Sign-in screen, authentication, session start |
| `Signup` | Registration, account creation, email verification |
| `Profile` | View/edit user profile, avatar, personal details |
| `Home` | Landing page, dashboard home, feed |
| `Dashboard` | Analytics, summary views, charts |
| `Settings` | Account settings, preferences, notifications |
| `Password` | Forgot password, reset password, change password |
| `Search` | Search input, results, filters |
| `Security` | Cross-cutting security concerns — SQL injection, XSS, lockout |

---

## Output rules

- Plain English only — no technical jargon unless it appears in the user story itself
- No text outside the table except the final summary line
- No extra columns, sub-bullets, or nested content inside table cells
- End every response with exactly this summary line:

  `X test cases generated (P0: n, P1: n, P2: n)`

---

## Example

**User story input:**

> As a registered user, I want to log in with my email and password so that I can access my account dashboard.
>
> Acceptance criteria:
> - Email must be valid format
> - Password minimum 8 characters
> - Show error on wrong credentials
> - Lock account after 5 failed attempts
> - Redirect to dashboard on success

**Expected output:**

| TC ID | Module | Test case | Expected result | Priority | Status |
|-------|--------|-----------|-----------------|----------|--------|
| TC-01 | Login | Verify login works with valid email and password | Redirects user to the account dashboard | P0 | Pending |
| TC-02 | Login | Verify login fails with a correct email but wrong password | Displays "Invalid email or password" and stays on login page | P0 | Pending |
| TC-03 | Login | Verify account locks after 5 consecutive failed attempts | Blocks login and shows an account lockout message | P0 | Pending |
| TC-04 | Login | Verify login is rejected when email format is invalid | Displays inline error "Enter a valid email address" | P1 | Pending |
| TC-05 | Login | Verify login succeeds when password is exactly 8 characters | Redirects user to dashboard without any error | P1 | Pending |
| TC-06 | Login | Verify login is blocked when password is only 7 characters | Displays "Password must be at least 8 characters" | P1 | Pending |
| TC-07 | Security | Verify login rejects SQL injection entered in the email field | Returns standard error with no database details exposed in the UI | P2 | Pending |

7 test cases generated (P0: 3, P1: 3, P2: 1)

---

## How to use in Copilot Chat

Paste your user story directly into Copilot Chat with no extra prompt needed — these instructions apply automatically to every session in this repo.

For multi-module stories, Copilot will assign the correct module per row based on what part of the system each test case exercises.

To target a specific module, add a line at the top of your prompt:
> `Focus on the Signup module only.`
