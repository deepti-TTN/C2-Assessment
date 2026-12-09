# Requirements: Order History List (QA practice spec)

Jira: TBD (created in Step 3)

Kind: greenfield (practice spec written from observed behavior; the official spec is
`specs/010-order-tracking-history/requirements.md`, used only as the answer key in Step 2)

> Status: Draft v0.1 · Owner: QA (C2 assessment)
> Source: exploratory session on `yarn dev:mock`, 2026-12-09, mock user "Ada Lovelace"
> (MSW fixture data, one past order). Delete this block on approval.

## Overview / Intent

Order history lets a signed-in user see their past orders, narrow them down, mark favorites,
and jump to an order's details or reorder it. If it is wrong, users cannot find past orders,
reorder quickly, or reach support about an order.

## Users & Roles

- **Signed-in employee:** sees their own past orders. (Other roles not explored yet; see Open
  Questions.)

## Screens & States

Route: `/order-history`, reached from **Order History** in the left navigation (Manage group).

| State | What the user sees |
| --- | --- |
| Loading | A "Loading…" status before the list appears |
| Default | Page heading "Order History", subheading "View, modify or reorder orders", filters, then **Past orders** with All orders / Favorites tabs and order cards grouped under a month heading (e.g. "July 2026") |
| Favorites empty | "No favorite orders yet" under the Favorites tab |
| Order details | `/order-details/<id>`, title shows the status (e.g. "Delivered") |

## Behavior & Business Rules

- **FR-001 — Order card content.** Each past order shows as a card with: date and time
  (e.g. "Wed 7/15, 12:14 PM"), restaurant name, order type (e.g. Individual), order number
  (e.g. "Order #SHT08812630188"), item count and total (e.g. "1 Item • $14.27"), and the
  actions Favorite, Order details, Reorder and Order actions.
- **FR-002 — Grouped by month.** Cards are listed under a month and year heading.
- **FR-003 — Order type filter.** An **Order type** dropdown offers All (default), Individual,
  Group, Catering, Cafeteria and Passport. Choosing a type adds it to the URL
  (`?type=CATERING`) so the filtered view can be bookmarked or shared.
- **FR-004 — Date range filter.** A **Date range** control ("Select date") opens a calendar to
  limit orders by date.
- **FR-005 — Search.** A **Search orders** box searches orders. Once text is entered, a
  **Clear search** button appears and empties the box.
- **FR-006 — Tabs with counts.** **All orders (n)** and **Favorites (n)** tabs show how many
  orders each holds; the selected tab is marked with a check.
- **FR-007 — Favorite an order.** The heart button on a card adds the order to favorites or
  removes it. The Favorites count updates at once, and a status message announces
  "Added to favorite orders." or "Removed from favorite orders."
- **FR-008 — Order details.** **Order details** opens the order's details page at
  `/order-details/<id>`.
- **FR-009 — Order actions menu.** **Order actions** opens a menu; for a delivered individual
  order it holds **Contact support**.
- **FR-010 — Reorder.** **Reorder** starts a new order from a past one. (Destination not yet
  explored; see Open Questions.)

## API Endpoints & Data

Not explored in this practice spec. In mock mode the search text and type filter do not change
the returned orders, which shows filtering happens on the server, not in the browser.

## Accessibility Requirements (WCAG 2.1 AA)

- Every card button names its order in its accessible label (e.g. "Wed 7/15, 12:14 PM, Maguro
  Sushi, Order details").
- The favorite button's label says what it will do ("Add order from … to favorite orders" /
  "Remove order from … from favorite orders").
- Favorite changes are announced through a status (live) region.

## Acceptance Criteria / Test Cases

### Card and list (FR-001, FR-002)

- **AC-001** (FR-001) WHEN the user opens Order history, THE SYSTEM SHALL show each past order
  as a card with date and time, restaurant, order type, order number, item count and total.
- **AC-002** (FR-001) THE SYSTEM SHALL show Favorite, Order details, Reorder and Order actions
  buttons on every card.
- **AC-003** (FR-002) THE SYSTEM SHALL list cards under a heading naming the month and year
  of the orders below it.
- **AC-004** IF the order list fails to load, THEN THE SYSTEM SHALL show an error message with
  a way to try again. *(Not observed; needs a failing mock. See Open Questions.)*

### Filters and search (FR-003 to FR-005)

- **AC-005** (FR-003) THE SYSTEM SHALL default the Order type filter to All.
- **AC-006** (FR-003) WHEN the user selects an order type, THE SYSTEM SHALL add that type to
  the URL as `?type=<TYPE>`.
- **AC-007** (FR-003) WHEN the user opens a URL with `?type=<TYPE>`, THE SYSTEM SHALL show that
  type selected in the filter.
- **AC-008** (FR-003) WHEN the user selects an order type, THE SYSTEM SHALL show only orders of
  that type. *(Needs a backend or a smarter mock.)*
- **AC-009** (FR-004) WHEN the user opens the Date range control, THE SYSTEM SHALL show a
  calendar to pick dates.
- **AC-010** (FR-005) WHEN the user types in Search orders, THE SYSTEM SHALL show a Clear search
  button.
- **AC-011** (FR-005) WHEN the user clicks Clear search, THE SYSTEM SHALL empty the search box.
- **AC-012** (FR-005) IF a search matches no orders, THEN THE SYSTEM SHALL show an empty-results
  message. *(Not observed; mock ignores search.)*

### Tabs and favorites (FR-006, FR-007)

- **AC-013** (FR-006) THE SYSTEM SHALL show the number of orders on each tab, as
  "All orders (n)" and "Favorites (n)".
- **AC-014** (FR-007) WHEN the user favorites an order, THE SYSTEM SHALL raise the Favorites
  count by one and announce "Added to favorite orders."
- **AC-015** (FR-007) WHEN the user removes a favorite, THE SYSTEM SHALL lower the Favorites
  count by one and announce "Removed from favorite orders."
- **AC-016** (FR-007) WHILE the user has no favorite orders, THE SYSTEM SHALL show "No favorite
  orders yet" on the Favorites tab.
- **AC-017** (FR-007) WHEN the user favorites an order and reloads the page, THE SYSTEM SHALL
  still show it as a favorite. *(Not yet checked.)*

### Card actions (FR-008 to FR-010)

- **AC-018** (FR-008) WHEN the user clicks Order details, THE SYSTEM SHALL open
  `/order-details/<id>` for that order.
- **AC-019** (FR-009) WHEN the user opens Order actions on a delivered individual order, THE
  SYSTEM SHALL offer Contact support.
- **AC-020** (FR-010) WHEN the user clicks Reorder, THE SYSTEM SHALL start a new order with the
  past order's items. *(Destination not yet explored.)*

## Out of Scope

- Order details page content (only the link to it is covered).
- Editing or cancelling an order (spec 009, Order modifications).
- Real search and filter results (need a backend; covered later with `yarn dev`).

## Open Questions

1. How many orders show per page, and how does paging work? (Mock has only one order.)
2. What does the error state look like when the list fails to load (AC-004)?
3. What empty message shows when search or a filter matches nothing (AC-012)?
4. Do favorites persist after a reload (AC-017)?
5. Where does Reorder take the user, and what if the restaurant is closed (AC-020)?
6. Which Order actions appear for group, catering and upcoming orders?
7. Do corporate admins or other roles see anything different?
