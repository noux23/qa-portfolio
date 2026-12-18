# Test Cases — saucedemo.com

Password for all demo users: `secret_sauce`.
Site: https://www.saucedemo.com/

| ID | Title | Steps | Expected | Actual | Result |
|---|---|---|---|---|---|
| TC-01 | standard_user login | Login as `standard_user` / `secret_sauce` | Lands on `/inventory.html`; 6 products shown | Logged in; inventory loads; add to cart + checkout work | Pass |
| TC-02 | locked_out_user login | Login as `locked_out_user` / `secret_sauce` | Login blocked, error shown, `/inventory` unreachable | Error message shown; cannot reach `/inventory` | Pass |
| TC-03 | problem_user catalogue images | Login as `problem_user` | Product images match the products | Bulldog images shown instead of product images | **Fail** — BUG-01 |
| TC-04 | problem_user checkout form | Login as `problem_user` → add item → Cart → Checkout → fill form | First name, Last name, Zip all accept input; order completes | Last Name field does not accept input; cannot proceed | **Fail** — BUG-02 |
| TC-05 | performance_glitch_user login | Login as `performance_glitch_user` | Inventory loads in normal time (<3 s) | Login succeeds only after ~10 s wait; page appears stalled while loading | **Fail** — BUG-05 |
| TC-06 | error_user add to cart | Login as `error_user` → click "Add to cart" on any product | Item added; cart badge increments | Add to cart does nothing | **Fail** — BUG-03 |
| TC-07 | error_user sort | Login as `error_user` → change sort dropdown | Product order changes | Sort has no effect | **Fail** — BUG-04 |
| TC-08 | visual_user checkout | Login as `visual_user` → add item → Checkout | Checkout opens and completes | Checkout fails (record exact step + screenshot) | **Fail** — BUG-06 |
| TC-09 | ZIP accepts non-numeric | Login `standard_user` → add item → Checkout → ZIP = `abc` | Non-numeric ZIP rejected | Accepted, order proceeds | **Fail (suspected)** — BUG-07 |
| TC-10 | Empty username | Leave username blank → Login | Error: "Username is required" | Error shown | Pass |
| TC-11 | Wrong password | `standard_user` / wrong password | Error: "Username and password do not match" | Error shown | Pass |
| TC-12 | Logout | Login → menu → Logout | Returns to login page | Returns to login page | Pass |

## Observations (not defects)

- **No quantity control:** the UI only allows 1 unit of each product; no plus/minus in the cart. Treated as a design limitation, not a reported defect (no requirement known).
- **Per-user behaviour:** demo accounts are fixtures; username selects the profile. Not a defect.
