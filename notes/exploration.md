# Exploration notes — saucedemo.com

Password for all users: `secret_sauce`.

| User | Login result | Observed behaviour |
|---|---|---|
| `standard_user` | Success | Inventory loads; add to cart, remove, sort and checkout work. ZIP accepts letters (`abc`). No quantity control (>1 not possible). |
| `locked_out_user` | Failed | Cannot reach `/inventory.html`; error message shown on login. |
| `problem_user` | Success | Catalogue shows bulldog images instead of product images. Checkout: Last Name field does not accept input; cannot proceed. |
| `performance_glitch_user` | Stalled | Page stalls loading into `/inventory`; reload unreliable. Needs timed re-check (15s). |
| `error_user` | Success | Can reach inventory; Add to cart does nothing; sort does not change order. |
| `visual_user` | Success | Add/remove and sort work; checkout fails — record exact step. |

## Charter

I will test login, catalogue, cart and checkout across the six demo profiles for an online shop.
