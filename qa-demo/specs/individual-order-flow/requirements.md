# Requirements: Individual Order, Login to Confirmation (end-to-end flow)

Jira: TBD (Epic and Stories created in Step 3)

Kind: end-to-end flow spec (QA). It composes six feature specs into one user journey and
adds the cross-step rules a tester checks end to end. It adds no new product behavior.

> Status: Draft v0.2 · Owner: QA (C2 assessment, Use case 1)
> v0.2 applies the agent review of 2026-12-09 (findings R1 to R26).
> Source specs: 004 login-session, 006 restaurant-browsing-menus, 005 cart,
> 003 allowance-expense-code-engine, 019 checkout, 020 order-confirmation.
> **Where this file and a source spec disagree, the source spec wins**, and within a source
> spec a later rule that supersedes or deviates from an earlier one wins (for example 019
> FR-112, FR-115 and FR-125 over FR-065, FR-067 and FR-070's presentation). Each FR cites its
> source. Delete this block on approval.

## Overview / Intent

A corporate employee signs in, picks a restaurant, builds a cart, pays with their company
allowance (topping up with a personal card when the order costs more), places the order, and
sees a confirmation. This is the most-used path in the product; if any step breaks, an employee
cannot get a meal, or the company or the employee is charged the wrong amount.

## Users & Roles

| Persona | What makes them different on this path |
| --- | --- |
| **P1 Employee with allowance** | Has an allowance for the selected expense type; no expense code needed |
| **P2 Employee, code required** | Their expense type, or their company on a company order, requires an expense code |
| **P3 Employee, personal expense** | Chooses Personal at checkout; no allowance, never an expense code |
| **P4 Company pays tax** | Company setting `corporate_bears_taxes` is on |

Use test accounts and MSW fixtures only. No real customer data in tests, tickets or logs.

## Screens & States

| Stage | Route | States to cover |
| --- | --- | --- |
| S1 Log in | `/login` | email step, password step, invalid email, wrong password, server error, return-to |
| S2 Browse and menu | restaurant list, then `/restaurants/{id}/{name}` | invalid order time, validation failed, menu loaded, menu load failed |
| S3 Item and cart | item window over the menu; cart preview | required options missing, added, no address, reprice failed |
| S4 Payment | checkout payment section | allowance covers, overage with card, expense code, personal, soft budget |
| S5 Checkout | `/checkout` | restaurant closed, closing soon, repricing, blocked press, interlock dialogs, placing, failed |
| S6 Confirmation | order confirmation page | allowance only, with card overage, company pays tax, reload |

## Behavior & Business Rules

### S1 Log in

- **FR-001 — Email first.** The login screen checks the email format before anything is sent;
  a malformed email shows "Please enter a valid email address" and sends no request.
  (004 FR-011)
- **FR-002 — Password login.** Valid credentials sign the user in. Wrong credentials and an
  inactive account both show "Incorrect username or password", so the screen never reveals
  whether an account exists. A server error shows "Something went wrong" / "Please try
  again." with no field error. (004 FR-011, FR-012)
- **FR-003 — Return to where they were.** A user sent to login from a protected page goes back
  to that page after signing in; otherwise they land on home. If the sign-in reloads the page,
  only the page's path is restored, not its query. (004 FR-016)

### S2 Browse a restaurant and its menu

- **FR-004 — Order time is checked on open.** Opening a restaurant from its card checks the
  order time first. Valid: the menu opens. Invalid: a dialog shows the server's header and
  message, with "View menu" to open it anyway, or close to stay on the list. If the check
  itself fails: the "Restaurant Unavailable" dialog ("The Restaurant does not accept orders at
  this time. Please choose a different time."). (006 FR-041)
- **FR-005 — Menu loads, or says it failed.** The menu shows its sections and item cards; a
  failed load shows "Error retrieving the requested restaurant" on the page, not a blank
  menu. (006 FR-050, FR-050b)

### S3 Item options and cart

- **FR-006 — Required options.** An item cannot be added while a required option group is
  unanswered; the window flags the missing groups, shows how many remain and scrolls to the
  first. (006 FR-063)
- **FR-007 — Item price.** Item total = (base price + sum of selected option price × option
  quantity) × item quantity. (006 FR-065)
- **FR-008 — Address before adding.** With no delivery address, adding an item shows
  "Please enter an address to start ordering." and adds nothing. (005 FR-003)
- **FR-009 — Repricing.** The cart is repriced by the server after every add, change, tip
  change, allowance-type change and address change. If repricing fails, the cart is cleared
  and an error dialog shows (the delivery-provider message, or the generic one). (005 FR-010,
  FR-013)
- **FR-010 — Order minimum.** A non-group cart can go to checkout only when it has items and
  subtotal + sales tax is **at least** the restaurant's order minimum (equal passes), for
  delivery and pickup alike. When short, checkout names the amount still needed.
  (005 FR-020, 019 FR-073)
- **FR-036 — Tip default.** Adding to an empty cart applies the default tip: the expense type's
  `default_tip`, else the company's default. (005 FR-003)

### S4 Allowance, expense code and card

- **FR-011 — Expense type.** Checkout lists the expense types available to the user and
  pre-selects one by a single rule: start from the types matching the order's expense-type
  category (all types if none match); then, if any available type has a `default_tip`, the type
  with the lowest one wins, across all available types. Changing the type
  reprices the order and clears any verified expense code. (019 FR-040, FR-041, FR-042)
- **FR-037 — Locked tip notice.** WHERE the newly selected type has `lock_default_tip` and its
  tip overrides a tip the user chose in the cart, the tip changes and the notice reads "Your
  expense type has a fixed N% tip, so we updated the tip for this order." The notice clears
  when the user picks a tip again, selects Personal, or the cart resets. (019 FR-042)
- **FR-012 — Allowance available.** The allowance a user can spend = the sum, over their
  allowances for the selected type, of (allowance − amount already used), never below 0. The
  allowance input shows the amount used against this cap (e.g. "$11.30 of $20.00").
  (003 FR-020, 019 FR-116)
- **FR-013 — Overage needs a card.** A card charge is needed only when
  `grandTotalWithoutPromo − allowance > 0` (minus credits when credits are used). When the total
  equals the allowance, no card is needed: the Overage row shows $0.00 and the card field reads
  "OUT-OF-POCKET PERSONAL CARD" without the required mark. (003 FR-022, 019 FR-116)
- **FR-014 — Overage card choice.** Only the user's own (non-company) saved cards are listed;
  an expired card shows "Expired" and cannot be selected. While a charge applies, the field
  reads "OUT-OF-POCKET PERSONAL CARD *". (019 FR-052, FR-116)
- **FR-015 — Soft budget is a warning, not a block.** When the order exceeds the expense
  type's soft budget, pressing place order shows a "Reminder" dialog: "You've exceeded the soft
  budget amount of $N for this expense type. You will still be able to place your order, but
  please check that you are in compliance with your company's meal ordering policy." "Place
  order" places it; closing the dialog returns to checkout without placing it. An allocation
  exactly equal to the soft budget counts as exceeding it. (003 FR-033, 019 FR-081.11)
- **FR-016 — Expense code required.** Never for a personal expense. On a company order, required
  when any of the user's allowances for the selected type requires a code; otherwise required
  when the company requires codes on company orders, or the company uses free-flowing codes.
  (003 FR-040, 019 FR-046)
- **FR-017 — Code verification.** A code is checked with the server. Valid: stored as verified.
  Invalid, or the check fails: "Invalid expense code. Please try again", never verified.
  Typing in the field clears the verified state. (003 FR-043a, 019 FR-047)
- **FR-018 — Expense note.** A note is required when the expense type or the verified code
  says so. (003 FR-045)
- **FR-019 — Personal expense.** Choosing Personal sets the allowance to 0, hides and clears
  the expense code, honor code and allowance amounts, and reprices; the user can switch back.
  (019 FR-044, 003 FR-023)

### S5 Checkout and placing the order

- **FR-028 — Restaurant open on entry.** Opening checkout checks the restaurant is open; if
  not, it shows the server's message, or "Oh no! The restaurant is not available." (019 FR-014)
- **FR-029 — Closing soon.** For an ASAP order, when the restaurant closes within 25 minutes
  (15 for a signed restaurant), a dialog names the close time, e.g. "8:00 PM". (019 FR-017)
- **FR-033 — Cart timer.** For an ASAP order, under 30 minutes before the last order time the
  summary counts down "<restaurant> stops accepting orders in …"; at the close it shows the
  closed message with a "Switch to future order" link. (019 FR-028)
- **FR-020 — Order summary.** In order: "Order summary (N items)" with item rows; Tip with
  10% / 15% / 20% / Custom (a fourth percentage is added only when the default tip is not one
  of those); Food & beverage, Delivery fee, Service fees, **Tax**; then PAYMENT BREAKDOWN with
  **Grand Total** (food, fees, tax, tip, and the card fee while a card is charged), **Allowance
  applied** (negative) and **Overage**; then **Out-of-pocket**. Tax shows **$0.00** when the
  company pays tax. (019 FR-065, FR-066, FR-115)
- **FR-035 — Amount on the button.** The place-order button carries the out-of-pocket amount,
  e.g. "Place delivery order $12.40"; the label varies by delivery, pickup and future order.
  (019 FR-074, FR-114)
- **FR-021 — What blocks placing the order.** Pressing place order does not send it while any
  of these hold (019 FR-070): address not confirmed or cross street missing; a required expense
  code missing, unverified, or not allowed for this expense type; a required expense note
  empty; honor code not acknowledged; a card charge applies and no card is chosen; the cart is
  below the order minimum or otherwise invalid; primary phone missing or under 10 digits; a
  secondary contact phone under 10 digits. The button stays enabled; a press flags **every**
  failing field at once, under the banner "Please fill out the required fields below", with
  these messages (019 FR-112; built strings in `platform/checkout/model/fieldErrors.ts`):

  | Field | Message |
  | --- | --- |
  | Delivery phone, honor code (empty) | "Required field" |
  | Delivery phone typed, under 10 digits | "Please provide a valid phone number" |
  | Expense code missing | "Expense code is required" |
  | Expense code entered, not verified | "Please verify your expense code" |
  | Expense code not allowed for the type | "This expense code can't be used with this expense type" |
  | Payment, card needed | "Please add a method of payment" |

  Focus moves to the first flagged field, top to bottom, and it scrolls into view; the banner
  is announced as an alert. (019 FR-112)
- **FR-038 — When the button is unavailable.** The button is unavailable only while the cart is
  repricing and while an order is being placed (busy state). With no delivery address the cart
  is never priced, so the button stays unavailable and "Please provide a delivery address"
  shows under it; no banner appears. (019 FR-112)
- **FR-030 — Card acknowledgement.** WHERE the company requires it, a card charge applies, and
  the user has never acknowledged it, pressing place order shows "Please review credit card
  details" instead of placing; the user acknowledges, then presses again. (019 FR-081.2)
- **FR-031 — No allowance on a company order.** When the allowance is $0 on a company order,
  pressing place order asks "You are placing an order without any allowance, which will be
  charged to your credit card on file. Do you want to proceed?" with "Proceed and charge credit
  card". Declining does not place it, and the question is not asked again that session.
  (019 FR-081.10)
- **FR-032 — What changed while checkout was open.** On a press, before sending: a future time
  that has passed or is under an hour away stops the order with "The time you chose for this
  order has passed or is less than an hour away. Please choose a new time."; an allowance that
  dropped below what the order takes stops it, re-splits, and shows the new amount to pay.
  (019 FR-125)
- **FR-022 — No double orders.** A second press while an order is in flight is ignored; the
  server also refuses a concurrent purchase with "Another order is already being processed for
  this user. Please wait a moment and try again." Protection against a lost response is not in
  place (019 Implementation status, FR-080a blocked). (019 FR-080)
- **FR-023 — A failed purchase.** A rejected purchase stops the loading state, lets the user
  try again, and shows the reason, e.g. "Items you added are unavailable" with the affected
  lines marked "Unavailable". The "Delivery quote has expired" branch cannot occur in Cantina
  and is not tested (019 deviations D-7). (019 FR-085)

### S6 Order confirmation

- **FR-024 — Confirmation content.** Each item shows as "{quantity}x {item name}" with options
  and price, then the money rows: Subtotal, Tip, Delivery fee, Service fees, **Taxes**,
  Allowance applied, the card overage row, **Total out-of-pocket**. Rows with a zero optional
  amount are dropped. When the company pays tax, Taxes is 0 with the note "*Sales tax is covered
  by your company". (020 FR-030 to FR-032, deviations D-7, D-13)
- **FR-025 — What the card paid.** Total out-of-pocket = max(0, grand total − allowance used).
  When the allowance covered the order it reads $0.00 and no card row shows. When a card paid
  an overage, the card row reads e.g. "Visa ••••4242 (overage)". (020 FR-038, D-13)
- **FR-026 — Cart cleared.** After the order is placed the cart is empty: items, totals,
  tip and credits are reset. (020 FR-010, FR-011)
- **FR-027 — Confirmation is one-time.** Reloading the confirmation page, or opening it
  directly, sends the user to home; the last order is not stored. (020 FR-003)

## API Endpoints & Data

Not restated here; each source spec owns its contract. The ones this flow passes through:
login (004 FR-012), restaurant and menu load (006 FR-011, FR-050), cart pricing (005 FR-011),
expense-code verification (003 FR-042), purchase (019 FR-082). Tests run against MSW mocks
(`yarn dev:mock`); the full journey is repeated once against the dev backend (`yarn dev`).

## Accessibility Requirements (WCAG 2.1 AA)

Each stage passes the axe scan already used in `e2e-tests/` (login, menu, checkout,
order confirmation). Every FR-021 message is reachable and readable by keyboard and screen
reader; focus behavior per FR-021.

## Test Data: boundary matrix

Amounts are examples for the mocks; what matters is the relation between them. Use a fixture
with **no card fee** for B4, or add the card fee to the expected charge.

| # | Case | Setup | Expected |
| --- | --- | --- | --- |
| B1 | Just under minimum | subtotal + tax = minimum − $0.01 | Blocked on press; shortfall $0.01 named |
| B2 | Exactly the minimum | subtotal + tax = minimum | Order can be placed |
| B3 | Total equals allowance | Grand Total = $25.00, allowance = $25.00 | Overage $0.00; card not required; confirmation Total out-of-pocket $0.00, no card row |
| B4 | Total one cent over | Grand Total = $25.01, allowance = $25.00, no card fee | Card required; Overage $0.01; confirmation "Visa ••••NNNN (overage)", out-of-pocket $0.01 |
| B5 | Allowance used up | allowance $25, already used $30 | Available shows $0, not −$5; press shows the no-allowance question (FR-031) |
| B6 | Soft budget equal | allocation = soft budget | Reminder dialog; "Place order" places the order |
| B7 | Soft budget one cent under | allocation = soft budget − $0.01 | No Reminder; order places |
| B8 | Company pays tax | `corporate_bears_taxes` on | Checkout Tax $0.00; confirmation Taxes 0 with "*Sales tax is covered by your company" |
| B9 | Removed (2026-12-09, review R5) | — | The "discount" is applied credits, which are out of scope |
| B10 | Only expired card saved | overage needed, card expired | Card shows "Expired", cannot be selected; press flags "Please add a method of payment" |
| B11 | Pickup just under minimum | pickup, subtotal + tax = minimum − $0.01 | Blocked like B1 (the minimum applies to pickup too) |

## Acceptance Criteria / Test Cases

### S1 Log in (FR-001 to FR-003)

- **AC-001** (FR-001) IF the user enters a malformed email, THEN THE SYSTEM SHALL show "Please
  enter a valid email address" and send no login request.
- **AC-002** (FR-002) WHEN the user signs in with valid test credentials, THE SYSTEM SHALL sign
  them in and show the home page.
- **AC-003** (FR-002) IF the password is wrong, THEN THE SYSTEM SHALL show "Incorrect username or
  password" and keep the user on the login screen.
- **AC-003a** (FR-002) IF the account is inactive, THEN THE SYSTEM SHALL show the same message as
  AC-003.
- **AC-003b** (FR-002) IF the login request fails with a server error, THEN THE SYSTEM SHALL show
  "Something went wrong" / "Please try again." with no field error.
- **AC-004** (FR-003) WHEN a signed-out user opens a restaurant menu link and then signs in,
  THE SYSTEM SHALL return them to that menu.

### S2 Browse (FR-004, FR-005)

- **AC-005** (FR-004) WHEN the user opens a restaurant whose order time is valid, THE SYSTEM
  SHALL open its menu.
- **AC-006** (FR-004) IF the order time is not valid, THEN THE SYSTEM SHALL show the server's
  message in a dialog; "View menu" SHALL open the menu, and closing SHALL stay on the list.
- **AC-006a** (FR-004) IF the order-time check request fails, THEN THE SYSTEM SHALL show the
  "Restaurant Unavailable" dialog.
- **AC-007** (FR-005) IF the menu fails to load, THEN THE SYSTEM SHALL show "Error retrieving the
  requested restaurant" on the page.

### S3 Item and cart (FR-006 to FR-010, FR-036)

- **AC-008** (FR-006) IF the user adds an item with a required option unanswered, THEN THE
  SYSTEM SHALL not add it, flag the missing group, show how many remain and scroll to it.
- **AC-009** (FR-007) WHEN the user picks options and a quantity, THE SYSTEM SHALL show
  (base + options) × quantity as the item total.
- **AC-010** (FR-008) IF the user has no delivery address and adds an item, THEN THE SYSTEM
  SHALL show "Please enter an address to start ordering." and leave the cart unchanged.
- **AC-011** (FR-009) WHEN the user adds an item, THE SYSTEM SHALL update the cart totals
  from the server.
- **AC-012** (FR-009) IF repricing fails, THEN THE SYSTEM SHALL clear the cart and show an
  error dialog.
- **AC-013** (FR-010, B1) IF subtotal + tax is $0.01 below the order minimum, THEN a press of
  place order SHALL not place it and SHALL name the $0.01 shortfall.
- **AC-014** (FR-010, B2) WHEN subtotal + tax equals the order minimum exactly, THE SYSTEM
  SHALL allow the order.
- **AC-014a** (FR-010, B11) IF a pickup order is $0.01 below the minimum, THEN THE SYSTEM SHALL
  block it as in AC-013.
- **AC-050** (FR-036) WHEN the user adds the first item to an empty cart, THE SYSTEM SHALL set
  the tip to the expense type's default tip, else the company default.

### S4 Allowance, code and card (FR-011 to FR-019, FR-037)

- **AC-015** (FR-011) WHEN the user opens checkout with two matching expense types whose default
  tips are 15% and 10%, THE SYSTEM SHALL pre-select the 10% type.
- **AC-016** (FR-011) WHEN the user changes the expense type, THE SYSTEM SHALL reprice the
  order and clear any verified expense code.
- **AC-017** (FR-037) WHERE the new type has `lock_default_tip` with a 10% tip and the user had
  chosen 20% in the cart, THE SYSTEM SHALL set the tip to 10% and show "Your expense type has a
  fixed 10% tip, so we updated the tip for this order."
- **AC-017a** (FR-037) WHEN the user then picks a tip again, THE SYSTEM SHALL clear the notice.
- **AC-018** (FR-012, B5) WHILE the user has used more than their allowance, THE SYSTEM SHALL
  show the available allowance as $0.00 in the allowance input, never a negative amount.
- **AC-019** (FR-013, B3) WHEN Grand Total equals the available allowance, THE SYSTEM SHALL show
  Overage $0.00 and the card field without the required mark.
- **AC-020** (FR-013, B4) WHEN Grand Total is $0.01 over the allowance (no card fee), THE SYSTEM
  SHALL show Overage $0.01 and mark the card field required.
- **AC-021** (FR-014, B10) WHILE the user's only saved card has expired, THE SYSTEM SHALL show
  it as "Expired" and not let the user select it.
- **AC-021a** (FR-014) THE SYSTEM SHALL list only the user's own cards for the overage, never a
  company card.
- **AC-022** (FR-015, B6) WHEN the allocation equals the soft budget and the user presses place
  order, THE SYSTEM SHALL show the "Reminder" dialog, and "Place order" SHALL place the order.
- **AC-022a** (FR-015) WHEN the user closes the Reminder dialog, THE SYSTEM SHALL return to
  checkout without placing the order.
- **AC-023** (FR-015, B7) WHEN the allocation is $0.01 below the soft budget, THE SYSTEM SHALL
  place the order with no Reminder.
- **AC-024** (FR-016, FR-021) IF a required expense code is empty at a press, THEN THE SYSTEM
  SHALL show "Expense code is required" on the field and not place the order.
- **AC-025** (FR-017) WHEN the user enters a valid code and verifies it, THE SYSTEM SHALL show it
  as verified and a press SHALL not flag the code field.
- **AC-026** (FR-017) IF the code is invalid, THEN THE SYSTEM SHALL show "Invalid expense code.
  Please try again" and leave it unverified.
- **AC-027** (FR-017) IF the verification request fails, THEN THE SYSTEM SHALL show the same
  error and SHALL NOT treat the code as verified.
- **AC-028** (FR-017, FR-021) WHEN the user edits a verified code and presses place order, THE
  SYSTEM SHALL show "Please verify your expense code".
- **AC-028a** (FR-021) IF the code is not allowed for the selected expense type, THEN a press
  SHALL show "This expense code can't be used with this expense type".
- **AC-029** (FR-018) WHILE an expense note is required and empty, a press SHALL not place the
  order and SHALL flag the note.
- **AC-030** (FR-019) WHEN the user chooses Personal, THE SYSTEM SHALL set Allowance applied to
  $0.00, hide the expense code and honor code, and reprice.
- **AC-030a** (FR-016, FR-019) WHILE Personal is selected for a P2 user, a press SHALL not flag
  any expense code field.
- **AC-031** (FR-019) WHEN the user switches from Personal back to an expense type, THE SYSTEM
  SHALL show the allowance input and Allowance applied again.

### S5 Checkout (FR-020 to FR-023, FR-028 to FR-035, FR-038)

- **AC-051** (FR-028) IF the restaurant is closed when the user opens checkout, THEN THE SYSTEM
  SHALL show the server's message, or "Oh no! The restaurant is not available."
- **AC-052** (FR-029) WHEN an ASAP order is opened at checkout 20 minutes before the restaurant
  closes, THE SYSTEM SHALL show a dialog naming the close time.
- **AC-053** (FR-033) WHILE an ASAP order is under 30 minutes from the last order time, THE
  SYSTEM SHALL show "<restaurant> stops accepting orders in …" counting down.
- **AC-032** (FR-020) THE SYSTEM SHALL show the summary rows in the FR-020 order, and Grand Total
  − Allowance applied SHALL equal Out-of-pocket.
- **AC-033** (FR-020, B8) WHERE the company pays tax, THE SYSTEM SHALL show Tax as $0.00.
- **AC-054** (FR-020) WHERE the default tip is 10%, 15% or 20%, THE SYSTEM SHALL show exactly
  10% / 15% / 20% / Custom; WHERE it is another value (e.g. 12%), THE SYSTEM SHALL add a 12%
  option in value order.
- **AC-055** (FR-035) THE SYSTEM SHALL show the Out-of-pocket amount on the place-order button.
- **AC-034** (FR-021) IF the user presses place order while any FR-021 condition holds, THEN THE
  SYSTEM SHALL not place the order, SHALL show "Please fill out the required fields below", and
  SHALL show the field's message from the FR-021 table. *(One test per condition.)*
- **AC-034a** (FR-021) IF two conditions hold at once (e.g. no phone and no expense code), THEN
  THE SYSTEM SHALL flag both fields on the same press.
- **AC-034b** (FR-021) IF the delivery phone has fewer than 10 digits, THEN THE SYSTEM SHALL
  show "Please provide a valid phone number" on that field.
- **AC-034c** (FR-021) WHEN a press flags fields, THE SYSTEM SHALL move focus to the first
  flagged field from the top and scroll it into view.
- **AC-056** (FR-038) WHILE the cart is repricing, THE SYSTEM SHALL make the place-order button
  unavailable.
- **AC-057** (FR-038) WHILE the order is being placed, THE SYSTEM SHALL show the button in a busy
  state.
- **AC-058** (FR-038) WHILE a delivery order has no address, THE SYSTEM SHALL keep the button
  unavailable and show "Please provide a delivery address" under it, with no banner.
- **AC-059** (FR-030) WHERE card acknowledgement is required and not yet given, a press with an
  overage SHALL show "Please review credit card details" and not place the order.
- **AC-060** (FR-031, B5) WHEN a company order has $0 allowance and the user presses place
  order, THE SYSTEM SHALL ask the no-allowance question; "Proceed and charge credit card" SHALL
  place it, and declining SHALL not.
- **AC-061** (FR-032) IF the chosen future time is under an hour away at the press, THEN THE
  SYSTEM SHALL send nothing and show "The time you chose for this order has passed or is less
  than an hour away. Please choose a new time."
- **AC-062** (FR-032) IF the allowance dropped since checkout opened, THEN a press SHALL send
  nothing, update the breakdown and say how much allowance is left.
- **AC-035** (FR-022) WHEN the user clicks place order twice quickly, THE SYSTEM SHALL send one
  purchase request. *(Concurrent clicks only; the lost-response case is a known open risk.)*
- **AC-036** (FR-022) IF the server answers 409 for a concurrent purchase, THEN THE SYSTEM
  SHALL show "Another order is already being processed for this user. Please wait a moment and
  try again."
- **AC-037** (FR-023) IF the purchase fails because items are unavailable, THEN THE SYSTEM SHALL
  stop the loading state, show "Items you added are unavailable", and mark the affected lines
  "Unavailable".

### S6 Confirmation (FR-024 to FR-027)

- **AC-038** (FR-024) WHEN the order is placed, THE SYSTEM SHALL show each item as
  "{quantity}x {item name}" with its options and price.
- **AC-039** — Removed (2026-12-09, review R5): tested a discount, which is applied credits
  (out of scope).
- **AC-040** (FR-024, B8) WHERE the company pays tax, THE SYSTEM SHALL show Taxes as 0 with
  "*Sales tax is covered by your company".
- **AC-041** (FR-025, B3) WHEN the allowance covered the whole order, THE SYSTEM SHALL show
  Total out-of-pocket $0.00 and no card row.
- **AC-042** (FR-025, B4) WHEN a card paid an overage, THE SYSTEM SHALL show the card row as
  "<brand> ••••<last 4> (overage)" and Total out-of-pocket = grand total − allowance used.
- **AC-043** (FR-026) WHEN the confirmation shows, THE SYSTEM SHALL have emptied the cart.
- **AC-044** (FR-027) WHEN the user reloads the confirmation page, THE SYSTEM SHALL send them to
  home.

### End-to-end journeys (Given / When / Then)

- **AC-045 Happy path, allowance covers all (P1).** Given a signed-out employee with a $25
  allowance, When they sign in, open a restaurant, and build a cart whose **Grand Total**
  (items, fees, tax and tip) is $20.00, and place the order, Then the confirmation shows the
  items and Total out-of-pocket $0.00, and the cart is empty.
- **AC-046 Overage with card (P1).** Given the same user, When the Grand Total is above $25,
  they choose a saved card and accept any card-acknowledgement dialog, Then the order places and
  the confirmation shows "<brand> ••••<last 4> (overage)" and the out-of-pocket amount.
- **AC-047 Expense code (P2).** Given a user whose type requires a code, When they place an
  order with a verified valid code, Then it succeeds; and with an invalid code, Then it is
  blocked with "Invalid expense code. Please try again".
- **AC-048 Personal expense (P3).** Given any employee, When they choose Personal and pay by
  card, Then Allowance applied is $0.00 and Out-of-pocket equals Grand Total.
- **AC-049 Company pays tax (P4).** Given a company that pays tax, When the order is placed,
  Then checkout shows Tax $0.00 and the confirmation shows Taxes 0 with "*Sales tax is covered
  by your company".

## Traceability

| Flow FR | Source spec FRs |
| --- | --- |
| FR-001 to FR-003 | 004 FR-011, FR-012, FR-016 |
| FR-004, FR-005 | 006 FR-041, FR-050, FR-050b |
| FR-006 to FR-010, FR-036 | 006 FR-063, FR-065; 005 FR-003, FR-010, FR-013, FR-020; 019 FR-073 |
| FR-011 to FR-019, FR-037 | 003 FR-020, FR-022, FR-023, FR-033, FR-040, FR-043a, FR-045; 019 FR-040 to FR-047, FR-052, FR-081.11, FR-116 |
| FR-020 to FR-023, FR-028 to FR-035, FR-038 | 019 FR-014, FR-017, FR-028, FR-065, FR-066, FR-070, FR-074, FR-080, FR-081, FR-085, FR-112, FR-114, FR-115, FR-125 |
| FR-024 to FR-027 | 020 FR-003, FR-010, FR-011, FR-030 to FR-032, FR-038; deviations D-7, D-13 |

## Out of Scope

- Group orders, catering and Passport (their own flows: 023, 024/025, 017).
- Login by Google, SAML or one-time link (004 FR-013 to FR-015); password login only.
- Meal sharers (splitting one order across several people), 003 FR-030 to FR-032.
- Adding a new card (019 FR-053), credits and discounts (005 FR-023); saved cards only.
- Order tracking after confirmation (spec 010).

## Open Questions

1. Which MSW fixtures give P2 (code required), P3 and P4 (company pays tax), a no-card-fee
   card for B4, and a restaurant near closing for AC-052 and AC-053? New fixtures may be needed.
2. Closed: the expense-code messages are the built strings in FR-021 (review R7).
3. Does AC-035 need the dev backend to prove only one order is created?
4. For the dev-backend run, use the team test restaurant "Deepti GO DS Rest - OloDispatch
   street food- Nomad" (id 1). Which test account has an allowance set up for it?
