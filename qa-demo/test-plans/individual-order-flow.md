# Test plan: Individual order flow (login → confirmation)

| Field | Value |
| --- | --- |
| **Spec** | `qa-demo/specs/individual-order-flow/requirements.md` v0.3 |
| **Epic** | [CAC-1](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-1) |
| **Date** | 2026-12-09 |
| **Scope** | 6 stages · 37 FRs · 68 ACs (excludes AC-039 Removed; no FR-034) |

**Environment:** MSW mocks (`yarn dev:mock`) unless noted. Personas P1–P4 per spec. Test identity: **Test User** / fixture accounts only.

---

## S1 Log in — [CAC-3](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-3)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-001 | AC-001 | Malformed email blocked before request | Negative | P1 | On `/login` | 1. Enter invalid email. 2. Submit email step. | "Please enter a valid email address"; no login API call. | Medium | Auto |
| TC-002 | AC-002 | Valid password login reaches home | Positive | P1 | MSW: valid Test User credentials | 1. Enter valid email. 2. Enter valid password. 3. Submit. | Signed in; home page shown. | Medium | Auto |
| TC-003 | AC-003 | Wrong password generic error | Negative | P1 | MSW: wrong password | 1. Valid email. 2. Wrong password. 3. Submit. | "Incorrect username or password"; remain on login. | Medium | Auto |
| TC-004 | AC-003a | Inactive account same as wrong password | Negative | P1 | MSW: inactive account fixture | 1. Valid email for inactive user. 2. Any password. 3. Submit. | Same message as TC-003. | Medium | Auto |
| TC-005 | AC-003b | Login server error banner | Negative | P1 | MSW: login 5xx | 1. Valid email/password. 2. Submit. | "Something went wrong" / "Please try again."; no field error. | Medium | Auto |
| TC-006 | AC-004 | Return to restaurant menu after login | Positive | P1 | Signed out; deep link to menu URL | 1. Open menu link (redirect to login). 2. Sign in with Test User. | Returned to that restaurant menu. | Medium | Auto |

---

## S2 Browse a restaurant and its menu — [CAC-2](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-2)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-007 | AC-005 | Valid order time opens menu | Positive | P1 | MSW: order time valid | 1. Sign in. 2. Open restaurant card. | Menu opens. | Medium | Auto |
| TC-008 | AC-006 | Invalid order time dialog View menu / close | Negative | P1 | MSW: invalid order time + server message | 1. Open restaurant. | Server message in dialog; "View menu" opens menu; close stays on list. | Medium | Auto |
| TC-009 | AC-006a | Order-time check failure Restaurant Unavailable | Negative | P1 | MSW: order-time API error | 1. Open restaurant. | "Restaurant Unavailable" dialog (per FR-004 copy). | Medium | Auto |
| TC-010 | AC-007 | Menu load failure message on page | Negative | P1 | MSW: menu 404/500 | 1. Navigate to restaurant menu route. | "Error retrieving the requested restaurant" on page; not blank menu. | Medium | Auto |

---

## S3 Item options and cart — [CAC-5](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-5)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-011 | AC-008 | Required options block add | Negative | P1 | Item with required option group | 1. Open item. 2. Add without required option. | Item not added; missing group flagged; count shown; scroll to first missing. | Medium | Auto |
| TC-012 | AC-009 | Item total formula | Positive | P1 | Item with priced options | 1. Select options and quantity. | Displayed total = (base + options) × quantity. | Medium | Auto |
| TC-013 | AC-010 | No address blocks add to cart | Negative | P1 | No delivery address | 1. Add item. | "Please enter an address to start ordering."; cart unchanged. | Medium | Auto |
| TC-014 | AC-011 | Add item triggers server repricing | Positive | P1 | Address set; MSW cart price | 1. Add item. | Cart totals match server response. | Medium | Auto |
| TC-015 | AC-012 | Repricing failure clears cart | Negative | P1 | MSW: reprice error | 1. Trigger reprice failure. | Cart cleared; error dialog shown. | Medium | Auto |
| TC-016 | AC-013 | **B1** Delivery $0.01 below minimum blocks place | Boundary | P1 / **B1** | Fixture: subtotal + tax = minimum − $0.01 | 1. Build cart. 2. Go to checkout. 3. Press place order. | Order not placed; $0.01 shortfall named. | Medium | Auto |
| TC-017 | AC-014 | **B2** Delivery exactly at minimum allowed | Boundary | P1 / **B2** | Fixture: subtotal + tax = minimum | 1. Build cart to minimum. 2. Complete checkout prerequisites. 3. Place order. | Order can be placed. | Medium | Auto |
| TC-018 | AC-014a | **B11** Pickup $0.01 below minimum blocked | Boundary | P1 / **B11** | Pickup; subtotal + tax = minimum − $0.01 | 1. Pickup cart. 2. Press place order at checkout. | Blocked like TC-016 (minimum applies to pickup). | Medium | Auto |
| TC-019 | AC-050 | Default tip on first cart item | Positive | P1 | Empty cart; expense type or company `default_tip` | 1. Add first item. | Tip = expense type default, else company default. | Medium | Auto |

---

## S4 Allowance, expense code and card — [CAC-4](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-4)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-020 | AC-015 | Pre-select expense type with lowest default tip | Positive | P1 | Two matching types: 15% and 10% defaults | 1. Open checkout. | 10% type pre-selected. | High | Auto |
| TC-021 | AC-016 | Change expense type reprices and clears code | Positive | P2 | Verified expense code on checkout | 1. Change expense type. | Order repriced; verified code cleared. | High | Auto |
| TC-022 | AC-017 | Locked default tip notice after type change | Positive | P1 | New type `lock_default_tip` 10%; cart had 20% | 1. Change to locked type. | Tip 10%; "Your expense type has a fixed 10% tip, so we updated the tip for this order." | High | Auto |
| TC-023 | AC-017a | Locked tip notice clears on re-pick | Positive | P1 | After TC-022 state | 1. Pick tip again. | Notice cleared. | High | Auto |
| TC-024 | AC-018 | **B5** Available allowance never negative | Boundary | P1 / **B5** | allowance $25, already used $30 | 1. Open checkout payment section. | Available allowance $0.00 in input, never negative. | High | Auto |
| TC-025 | AC-019 | **B3** Total equals allowance — no card required | Boundary | P1 / **B3** | Grand Total $25.00; available allowance $25.00 | 1. Open checkout payment. | Overage $0.00; card field "OUT-OF-POCKET PERSONAL CARD" without required mark. | High | Auto |
| TC-026 | AC-020 | **B4** One cent over allowance — card required | Boundary | P1 / **B4** | Grand Total $25.01; allowance $25.00; no card fee | 1. Open checkout payment. | Overage $0.01; card field "OUT-OF-POCKET PERSONAL CARD *". | High | Auto |
| TC-027 | AC-021 | **B10** Expired card labeled not selectable | Negative | P1 / **B10** | Overage; only expired saved card | 1. Open card selector. | Card shows "Expired"; cannot select. | High | Auto |
| TC-028 | AC-021a | Overage card list excludes company cards | Positive | P1 | MSW: mix of personal and company cards | 1. Open overage card list. | Only user's own (non-company) cards listed. | High | Auto |
| TC-029 | AC-022 | **B6** Soft budget equal — Reminder then place | Boundary | P1 / **B6** | allocation = soft budget | 1. Press place order. 2. On Reminder, press "Place order". | "Reminder" dialog; "Place order" places order. | High | Auto |
| TC-030 | AC-022a | Close soft budget Reminder without placing | Negative | P1 / **B6** | allocation = soft budget | 1. Press place order. 2. Close Reminder. | Back on checkout; order not placed. | High | Auto |
| TC-031 | AC-023 | **B7** One cent under soft budget — no Reminder | Boundary | P1 / **B7** | allocation = soft budget − $0.01 | 1. Place order (valid checkout). | Order places with no Reminder. | High | Auto |
| TC-032 | AC-024 | Empty required expense code on press | Negative | P2 | Code required; field empty | 1. Press place order. | "Expense code is required"; order not placed. | High | Auto |
| TC-033 | AC-025 | Valid expense code verifies | Positive | P2 | MSW: valid code | 1. Enter code. 2. Verify. 3. Press place order. | Code shown verified; place order does not flag code. | High | Auto |
| TC-034 | AC-026 | Invalid expense code message | Negative | P2 | MSW: invalid code | 1. Enter and verify invalid code. | "Invalid expense code. Please try again"; not verified. | High | Auto |
| TC-035 | AC-027 | Expense code verify API failure | Negative | P2 | MSW: verify 5xx | 1. Verify code. | Same error as TC-034; not verified. | High | Auto |
| TC-036 | AC-028 | Edited verified code must re-verify | Negative | P2 | Verified code | 1. Edit code. 2. Press place order. | "Please verify your expense code". | High | Auto |
| TC-037 | AC-028a | Expense code not allowed for type | Negative | P2 | Code disallowed for selected type | 1. Press place order. | "This expense code can't be used with this expense type". | High | Auto |
| TC-038 | AC-029 | Required expense note empty blocks place | Negative | P2 | Fixture: note required; empty note | 1. Press place order. | Order not placed; note field flagged. | High | Auto |
| TC-039 | AC-030 | Personal expense zero allowance hides codes | Positive | P3 | Checkout open | 1. Select Personal. | Allowance applied $0.00; expense code and honor code hidden; repriced. | High | Auto |
| TC-040 | AC-030a | Personal — no expense code flag for P2 | Positive | P3 | P2 user; Personal selected | 1. Press place order. | No expense code field flagged. | High | Auto |
| TC-041 | AC-031 | Leave Personal restores allowance UI | Positive | P3 | After Personal | 1. Select company expense type again. | Allowance input and Allowance applied visible again. | High | Auto |

---

## S5 Checkout and placing the order — [CAC-6](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-6)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-042 | AC-051 | Checkout when restaurant closed | Negative | P1 | MSW: restaurant closed on checkout entry | 1. Open `/checkout`. | Server message or "Oh no! The restaurant is not available." | High | Auto |
| TC-043 | AC-052 | Closing soon dialog names close time | Positive | P1 | ASAP order; MSW: closes in 20 minutes | 1. Open checkout at fixture time. | Dialog names close time (e.g. "8:00 PM"). | High | Auto-clock |
| TC-044 | AC-053 | Cart timer countdown before last order time | Positive | P1 | ASAP; &lt;30 min to last order time | 1. Open checkout. | "&lt;restaurant&gt; stops accepting orders in …" counting down. | High | Auto-clock |
| TC-045 | AC-032 | Order summary row order and out-of-pocket math | Positive | P1 | Priced cart on checkout | 1. Review summary. | FR-020 row order; Grand Total − Allowance applied = Out-of-pocket. | High | Auto |
| TC-046 | AC-033 | **B8** Company pays tax — checkout Tax $0.00 | Boundary | P4 / **B8** | `corporate_bears_taxes` on | 1. Open checkout summary. | Tax $0.00. | High | Auto |
| TC-047 | AC-054 | Tip chips 10/15/20/Custom or extra % | Positive | P1 | Fixtures: standard and 12% default tips | 1. Open checkout tip row for each fixture. | 10% / 15% / 20% / Custom only, or extra % in value order. | High | Auto |
| TC-048 | AC-055 | Place-order button shows out-of-pocket | Positive | P1 | Checkout with known out-of-pocket | 1. View place-order button. | Button label includes out-of-pocket (e.g. "Place delivery order $12.40"). | High | Auto |
| TC-049 | AC-034 | FR-021: missing delivery phone | Negative | P1 | Phone empty; other fields valid | 1. Press place order. | "Please fill out the required fields below"; phone "Required field"; no order. | High | Auto |
| TC-050 | AC-034 | FR-021: honor code empty | Negative | P1 | Honor code required; empty | 1. Press place order. | Banner + honor code "Required field". | High | Auto |
| TC-051 | AC-034 | FR-021: card charge no card selected | Negative | P1 / **B10** | Overage; no card chosen | 1. Press place order. | "Please add a method of payment". | High | Auto |
| TC-052 | AC-034 | FR-021: address not confirmed | Negative | P1 | Unconfirmed address fixture | 1. Press place order. | Banner; order not placed (address condition). | High | Auto |
| TC-053 | AC-034 | FR-021: cross street missing when required | Negative | P1 | Missing cross street fixture | 1. Press place order. | Banner; order not placed. | High | Auto |
| TC-054 | AC-034 | FR-021: secondary phone under 10 digits | Negative | P1 | Secondary phone 9 digits | 1. Press place order. | "Please provide a valid phone number" on that field. | High | Auto |
| TC-055 | AC-034a | Two FR-021 failures flagged together | Negative | P2 | e.g. no phone + no expense code | 1. Press place order. | Both fields flagged same press. | High | Auto |
| TC-056 | AC-034b | Primary phone under 10 digits | Negative | P1 | Phone 9 digits | 1. Press place order. | "Please provide a valid phone number". | High | Auto |
| TC-057 | AC-034c | Focus first flagged field top to bottom | Positive | P1 | Multiple invalid fields | 1. Press place order. | Focus on first flagged field; scrolled into view. | High | Manual — assistive-tech check for alert announcement per FR-021 |
| TC-058 | AC-056 | Place-order disabled while repricing | Positive | P1 | Slow reprice MSW | 1. Trigger reprice. 2. Observe button during request. | Place-order button unavailable. | High | Auto |
| TC-059 | AC-057 | Place-order busy while placing | Positive | P1 | MSW: slow purchase | 1. Press place order. | Button busy during in-flight order. | High | Auto |
| TC-060 | AC-058 | No address — button unavailable no banner | Negative | P1 | Delivery; address missing on checkout | 1. View checkout. | Button unavailable; "Please provide a delivery address" under button; no banner. | High | Auto |
| TC-061 | AC-059 | Card acknowledgement interlock | Negative | P1 | Company requires acknowledgement; overage | 1. Press place order. | "Please review credit card details"; order not placed. | High | Auto |
| TC-062 | AC-060 | **B5** Zero allowance proceed / decline dialog | Boundary | P1 / **B5** | Company order; $0 allowance available | 1. Press place order. 2a. "Proceed and charge credit card". 2b. Decline (separate run). | 2a places; 2b does not place. | High | Auto |
| TC-063 | AC-061 | Future time under one hour blocked | Negative | P1 | Future order &lt;1h away | 1. Press place order at fixture time. | "The time you chose for this order has passed or is less than an hour away. Please choose a new time." | High | Auto-clock |
| TC-064 | AC-062 | Allowance dropped since checkout opened | Negative | P1 | MSW: lower allowance on press | 1. Open checkout. 2. Press place order after allowance drop. | No purchase sent; breakdown updated; message states allowance left. | High | Auto |
| TC-065 | AC-035 | Double-click place sends one purchase | Positive | P1 | Valid checkout | 1. Double-click place order quickly. | One purchase request. | High | Auto |
| TC-066 | AC-036 | Concurrent purchase 409 message | Negative | P1 | MSW: purchase 409 | 1. Place order. | "Another order is already being processed for this user. Please wait a moment and try again." | High | Auto |
| TC-067 | AC-037 | Purchase fails items unavailable | Negative | P1 | MSW: unavailable items error | 1. Place order. | Loading stops; "Items you added are unavailable"; lines "Unavailable". | High | Auto |

---

## S6 Order confirmation — [CAC-7](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-7)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-068 | AC-038 | Confirmation line items format | Positive | P1 | Placed order with options | 1. Land on confirmation. | Each item "{quantity}x {item name}" with options and price. | High | Auto |
| TC-069 | AC-040 | **B8** Confirmation Taxes 0 company note | Boundary | P4 / **B8** | P4 company; order placed | 1. View confirmation taxes row. | Taxes 0 with "*Sales tax is covered by your company". | High | Auto |
| TC-070 | AC-041 | **B3** Allowance covers — $0 out-of-pocket | Boundary | P1 / **B3** | Allowance covers full order | 1. Complete order. 2. View confirmation. | Total out-of-pocket $0.00; no card row. | High | Auto |
| TC-071 | AC-042 | **B4** Card overage row and out-of-pocket | Boundary | P1 / **B4** | $0.01 overage; saved card | 1. Complete order. 2. View confirmation. | Card row "&lt;brand&gt; ••••&lt;last 4&gt; (overage)"; Total out-of-pocket = grand total − allowance used. | High | Auto |
| TC-072 | AC-043 | Cart empty after confirmation | Positive | P1 | Order just placed | 1. Open cart after confirmation. | Cart empty (items, totals, tip reset). | High | Auto |
| TC-073 | AC-044 | Reload confirmation redirects home | Negative | P1 | On confirmation page | 1. Reload page. | Sent to home. | High | Auto |

---

## Coverage matrix (AC → TC)

| AC | TC id(s) | AC | TC id(s) | AC | TC id(s) |
| --- | --- | --- | --- | --- | --- |
| AC-001 | TC-001 | AC-024 | TC-032 | AC-051 | TC-042 |
| AC-002 | TC-002 | AC-025 | TC-033 | AC-052 | TC-043 |
| AC-003 | TC-003 | AC-026 | TC-034 | AC-053 | TC-044 |
| AC-003a | TC-004 | AC-027 | TC-035 | AC-032 | TC-045 |
| AC-003b | TC-005 | AC-028 | TC-036 | AC-033 | TC-046 |
| AC-004 | TC-006 | AC-028a | TC-037 | AC-054 | TC-047 |
| AC-005 | TC-007 | AC-029 | TC-038 | AC-055 | TC-048 |
| AC-006 | TC-008 | AC-030 | TC-039 | AC-034 | TC-049–TC-054 |
| AC-006a | TC-009 | AC-030a | TC-040 | AC-034a | TC-055 |
| AC-007 | TC-010 | AC-031 | TC-041 | AC-034b | TC-056 |
| AC-008 | TC-011 | AC-038 | TC-068 | AC-034c | TC-057 |
| AC-009 | TC-012 | AC-040 | TC-069 | AC-056 | TC-058 |
| AC-010 | TC-013 | AC-041 | TC-070 | AC-057 | TC-059 |
| AC-011 | TC-014 | AC-042 | TC-071 | AC-058 | TC-060 |
| AC-012 | TC-015 | AC-043 | TC-072 | AC-059 | TC-061 |
| AC-013 | TC-016 | AC-044 | TC-073 | AC-060 | TC-062 |
| AC-014 | TC-017 | AC-015 | TC-020 | AC-061 | TC-063 |
| AC-014a | TC-018 | AC-016 | TC-021 | AC-062 | TC-064 |
| AC-050 | TC-019 | AC-017 | TC-022 | AC-035 | TC-065 |
| AC-017a | TC-023 | AC-036 | TC-066 |
| AC-018 | TC-024 | AC-037 | TC-067 |
| AC-019 | TC-025 |
| AC-020 | TC-026 |
| AC-021 | TC-027 |
| AC-021a | TC-028 |
| AC-022 | TC-029 |
| AC-022a | TC-030 |
| AC-023 | TC-031 |

**Boundary rows → dedicated TC:** B1 TC-016 · B2 TC-017 · B3 TC-025, TC-070 · B4 TC-026, TC-071 · B5 TC-024, TC-062 · B6 TC-029, TC-030 · B7 TC-031 · B8 TC-046, TC-069 · B10 TC-027, TC-051 · B11 TC-018.

---

## Questions for the spec

| AC / area | Question |
| --- | --- |
| AC-029 | Expense note field: exact inline error string not listed in FR-021 table — which message should automation assert? |
| AC-052, AC-053 | Which MSW fixtures pin restaurant close time and “last order time” for stable Auto-clock tests? |
| AC-062 | Exact UI copy for “how much allowance is left” not quoted — assert breakdown numbers only? |

---

## Summary

| Metric | Count |
| --- | --- |
| **Total test cases** | **73** |
| **Positive** | 26 |
| **Negative** | 34 |
| **Boundary** | 13 |
| **Priority High** | 54 (S4–S6) |
| **Priority Medium** | 19 (S1–S3) |
| **Auto** | 69 |
| **Auto-clock** | 3 (TC-043, TC-044, TC-063) |
| **Manual** | 1 (TC-057) |
| **ACs covered** | 68 / 68 |