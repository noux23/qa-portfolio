# Bug Reports — saucedemo.com

Environment: Chrome (desktop), Windows 11 / Linux · Site: https://www.saucedemo.com/
Evidence screenshots live in [`screenshots/`](screenshots/).

---

## BUG-01 — [problem_user] Catalogue shows wrong product images

**Steps:**

1. Login as `problem_user` / `secret_sauce`
2. Observe `/inventory.html`

**Expected:** Each product shows its own image.

**Actual:** Products show a bulldog image instead of the product image.

**Severity:** Medium

**Evidence:**

![bug-01 screenshot](screenshots/bug-01.png)

**Linked test case:** TC-03

---

## BUG-02 — [problem_user] Last Name field does not accept input at checkout

**Steps:**

1. Login as `problem_user` / `secret_sauce`
2. Add an item to cart
3. Open cart → Checkout
4. Type into the Last Name field

**Expected:** Last Name accepts text; order can complete.

**Actual:** Last Name field stays empty; cannot proceed to checkout.

**Severity:** High

**Evidence:**

![bug-02 recording](screenshots/bug-02.gif)

[original webm](screenshots/bug-02.webm)

**Linked test case:** TC-04

---

## BUG-03 — [error_user] "Add to cart" does nothing

**Steps:**

1. Login as `error_user` / `secret_sauce`
2. Click "Add to cart" on any product

**Expected:** Item is added; cart badge increments.

**Actual:** No change; item not added.

**Severity:** High

**Evidence:**

![bug-03 recording](screenshots/bug-03.gif)

[original webm](screenshots/bug-03.webm)

**Linked test case:** TC-06

---

## BUG-04 — [error_user] Sorting has no effect

**Steps:**

1. Login as `error_user` / `secret_sauce`
2. Change the sort dropdown (e.g. "Price (low to high)")

**Expected:** Product list re-orders.

**Actual:** Order unchanged.

**Severity:** Medium

**Evidence:**

![bug-04 screenshot](screenshots/bug-04.png)

![bug-04 recording](screenshots/bug-04.gif)

[original webm](screenshots/bug-04.webm)

**Linked test case:** TC-07

---

## BUG-05 — [performance_glitch_user] Login takes ~10 seconds to load inventory

**Steps:**

1. Login as `performance_glitch_user` / `secret_sauce`
2. Click Login
3. Wait for `/inventory.html` to load

**Expected:** Inventory loads in normal time (<3 s).

**Actual:** Page appears stalled for ~10 seconds after clicking Login; inventory loads successfully afterwards.

**Severity:** Medium

**Evidence:**

![bug-05 recording](screenshots/bug-05.gif)

[original webm](screenshots/bug-05.webm)

**Linked test case:** TC-05

---

## BUG-06 — [visual_user] Checkout cannot be completed

**Steps:**

1. Login as `visual_user` / `secret_sauce`
2. Add an item; proceed to Checkout
3. TO COMPLETE: record exact failing step

**Expected:** Checkout form opens and order completes.

**Actual:** Checkout fails — TO COMPLETE (what happens exactly?)

**Severity:** High

**Evidence:**

![bug-06 screenshot](screenshots/bug-06.png)

**Linked test case:** TC-08

---

## BUG-07 — [standard_user] Checkout accepts non-numeric ZIP

**Steps:**

1. Login as `standard_user` / `secret_sauce`
2. Add an item → Checkout
3. Enter `abc` in Zip/Postal Code and continue

**Expected:** Invalid postal code rejected (suspected — depends on requirement).

**Actual:** Accepted; order continues.

**Severity:** Low

**Evidence:**

![bug-07 screenshot](screenshots/bug-07.png)

**Linked test case:** TC-09
