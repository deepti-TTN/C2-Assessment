# Test plan: Individual order flow (login → confirmation)

| Field | Value |
| --- | --- |
| **Spec** | `qa-demo/specs/individual-order-flow/requirements.md` v0.3 |
| **Epic** | [CAC-1](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-1) |
| **Plan version** | v2, demo set (2026-12-09). v1 had 73 test cases for all 68 ACs; see git history. |
| **Scope** | 18 basic test cases, at least two per stage, covering 18 of 68 ACs |

**Why these 18:** each one is a core step of the journey or a money boundary, shows a visible
result on screen, and needs only a simple API stub. TC ids are numbered TC-001 to TC-018 for
this set. v1 ids, used in the "Test plan v1" comments on the Jira Stories, map as follows:
TC-007→004, 010→005, 012→006, 016→007, 017→008, 025→009, 026→010, 029→011, 034→012,
045→013, 049→014, 065→015, 068→016, 070→017, 071→018 (TC-001 to TC-003 unchanged).

**Environment:** Cantina `yarn dev` with the mock layer off (`VITE_ENABLE_MSW=false`); every API
call is stubbed per test with Playwright `page.route`, using Cantina's
`fixtures/e2e-fixtures.json`. "Stub:" in Preconditions names the response a test changes.
Personas P1–P4 per spec. Test identity: **Test User** / fixture accounts only.

---

## S1 Log in — [CAC-3](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-3)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-001 | AC-001 | Malformed email blocked before request | Negative | P1 | On `/login` | 1. Enter "test-user@" as email. 2. Continue. | "Please enter a valid email address"; no login API call. | Medium | Auto |
| TC-002 | AC-002 | Valid password login reaches home | Positive | P1 | Stub: login success | 1. Enter valid email. 2. Enter valid password. 3. Submit. | Signed in; home page shown. | Medium | Auto |
| TC-003 | AC-003 | Wrong password shows error | Negative | P1 | Stub: login 400 | 1. Valid email. 2. Wrong password. 3. Submit. | "Incorrect username or password"; remain on login. | Medium | Auto |

---

## S2 Browse a restaurant and its menu — [CAC-2](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-2)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-004 | AC-005 | Valid order time opens menu | Positive | P1 | Stub: order time valid | 1. Sign in. 2. Open a restaurant card. | Menu opens. | Medium | Auto |
| TC-005 | AC-007 | Menu load failure message on page | Negative | P1 | Stub: menu request fails | 1. Open the restaurant menu route. | "Error retrieving the requested restaurant" on the page; not a blank menu. | Medium | Auto |

---

## S3 Item options and cart — [CAC-5](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-5)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-006 | AC-009 | Item total formula | Positive | P1 | Item with priced options | 1. Select options. 2. Set quantity 2. | Displayed total = (base + options) × 2. | Medium | Auto |
| TC-007 | AC-013 | **B1** $0.01 below minimum blocks the order | Boundary | P1 / **B1** | Stub: subtotal + tax = minimum − $0.01 | 1. Go to checkout. 2. Press place order. | Order not placed; $0.01 shortfall named. | Medium | Auto |
| TC-008 | AC-014 | **B2** Exactly at minimum is allowed | Boundary | P1 / **B2** | Stub: subtotal + tax = minimum | 1. Go to checkout. 2. Place order. | Order can be placed. | Medium | Auto |

---

## S4 Allowance, expense code and card — [CAC-4](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-4)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-009 | AC-019 | **B3** Total equals allowance — no card required | Boundary | P1 / **B3** | Stub: Grand Total $25.00; allowance $25.00 | 1. Open checkout payment. | Overage $0.00; card field "OUT-OF-POCKET PERSONAL CARD" without required mark. | High | Auto |
| TC-010 | AC-020 | **B4** One cent over allowance — card required | Boundary | P1 / **B4** | Stub: Grand Total $25.01; allowance $25.00; no card fee | 1. Open checkout payment. | Overage $0.01; card field "OUT-OF-POCKET PERSONAL CARD *". | High | Auto |
| TC-011 | AC-022 | **B6** Soft budget equal — Reminder, then place | Boundary | P1 / **B6** | Stub: allocation = soft budget | 1. Press place order. 2. On the Reminder, press "Place order". | "Reminder" dialog shows; "Place order" places the order. | High | Auto |
| TC-012 | AC-026 | Invalid expense code message | Negative | P2 | Stub: code verify returns invalid | 1. Enter a code. 2. Verify. | "Invalid expense code. Please try again"; code not verified. | High | Auto |

---

## S5 Checkout and placing the order — [CAC-6](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-6)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-013 | AC-032 | Order summary adds up | Positive | P1 | Priced cart on checkout | 1. Review the order summary. | Rows in FR-020 order; Grand Total − Allowance applied = Out-of-pocket. | High | Auto |
| TC-014 | AC-034 | Missing delivery phone blocks the order | Negative | P1 | Phone empty; other fields valid | 1. Press place order. | "Please fill out the required fields below"; phone shows "Required field"; no order placed. | High | Auto |
| TC-015 | AC-035 | Double-click sends one purchase | Positive | P1 | Valid checkout | 1. Double-click place order quickly. | Exactly one purchase request sent. | High | Auto |

---

## S6 Order confirmation — [CAC-7](https://tothenew-team-hh6zd1bh.atlassian.net/browse/CAC-7)

| TC id | AC id(s) | Title | Type | Persona / boundary | Preconditions & test data | Steps | Expected result | Priority | Automation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-016 | AC-038 | Confirmation line items format | Positive | P1 | Stub: placed order with options | 1. Land on confirmation. | Each item "{quantity}x {item name}" with options and price. | High | Auto |
| TC-017 | AC-041 | **B3** Allowance covers — $0 out-of-pocket | Boundary | P1 / **B3** | Stub: allowance covers the full order | 1. Place order. 2. View confirmation. | Total out-of-pocket $0.00; no card row. | High | Auto |
| TC-018 | AC-042 | **B4** Card overage row | Boundary | P1 / **B4** | Stub: $0.01 overage; saved card | 1. Place order. 2. View confirmation. | Card row "&lt;brand&gt; ••••&lt;last 4&gt; (overage)"; Total out-of-pocket = grand total − allowance used. | High | Auto |

---

## Suggested demo order

1. **Login works and fails clearly:** TC-002, TC-003.
2. **Allowance boundary, end to end:** TC-009 → TC-017 (allowance covers it, $0 to pay), then
   TC-010 → TC-018 (one cent over, card pays $0.01).
3. **A rule the agent review corrected:** TC-011 (soft budget warns, it does not block).
4. **Checkout guards:** TC-014 (missing phone), TC-015 (no double order).

## Not in the demo set

All 50 other ACs keep their v1 test cases in git history (commit `da10735`): S1 AC-003a,
AC-003b, AC-004; S2 AC-006, AC-006a; S3 AC-008, AC-010 to AC-012, AC-014a, AC-050; S4
AC-015 to AC-018, AC-021, AC-021a, AC-022a, AC-023 to AC-025, AC-027 to AC-031 (with
a-variants); S5 AC-033, AC-034a to AC-034c, AC-036, AC-037, AC-051 to AC-062; S6 AC-040,
AC-043, AC-044.

## Questions for the spec

| AC / area | Question |
| --- | --- |
| AC-029 | Expense note: the FR-021 table gives no inline error string. Which message should a test assert? |
| AC-062 | No exact copy for "how much allowance is left". Assert the breakdown numbers only? |
| FR-021 | A short **secondary** phone: the table gives a message only for the delivery phone. |

## Summary

| Metric | Count |
| --- | --- |
| **Total test cases** | **18** |
| **Positive** | 6 |
| **Negative** | 5 |
| **Boundary** | 7 (B1, B2, B3 ×2, B4 ×2, B6) |
| **Priority High** | 10 (S4–S6) |
| **Priority Medium** | 8 (S1–S3) |
| **Auto** | 18 |
| **ACs covered** | 18 / 68 |
