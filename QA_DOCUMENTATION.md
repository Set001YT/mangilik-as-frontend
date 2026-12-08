# QA Documentation — Mangilik As (Restaurant Website)

This document contains manual testing artifacts, UI/UX verification checklists, functional test cases, and bug reports for the **Mangilik As** responsive web application.

---

## 1. Functional & UI Testing Checklist

| ID | Page / Module | Test Scenario | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **UI-01** | Navigation | Click all links in the sticky navbar across all 6 pages (`Home`, `Menu`, `Reservations`, `Order`, `Staff`, `Contact`) | All pages load properly without 404 errors; active navigation state updates correctly | Pass |
| **UI-02** | Responsiveness | Verify layout on Desktop (`1440px`), Tablet (`768px`), and Mobile (`375px`) viewports | No horizontal scroll; CSS Grid/Flexbox cards stack cleanly; navbar collapses into a mobile menu | Fail (See BUG-01) |
| **UI-03** | Menu Page | Filter dishes by category (`Appetizers`, `Mains`, `Desserts`, `Drinks`) | Only dishes matching the selected category are displayed | Pass |
| **UI-04** | Menu Page | Search dishes using partial text and case-insensitive queries (e.g., `"kazy"`, `"KUYRDAK"`) | Matching menu items render dynamically without page reload | Pass |
| **UI-05** | Shopping Cart | Add multiple dishes to the cart and verify persistence after page refresh | Cart items and quantities remain saved via `localStorage` | Pass |
| **UI-06** | Order Online | Increase (`+`) and decrease (`-`) item quantities in the cart | Item subtotals, tax, delivery fee, and final total recalculate in real time | Pass |
| **UI-07** | Reservations | Submit table reservation form with empty required fields or invalid phone/email format | Browser/JS validation triggers and blocks form submission with clear error messages | Pass |
| **UI-08** | Reservations | Select a specific table from the visual floor layout and choose date/time slot | Selected table highlights visually and populates in the booking summary | Pass |
| **UI-09** | Staff Dashboard | Change active order status in the queue (e.g., `Pending` → `Ready`) | Order status badge updates dynamically in the UI | Pass |
| **UI-10** | Contact Page | Submit the contact inquiry form with valid user data | Form submits successfully and displays confirmation feedback | Pass |

---

## 2. Detailed Test Cases

### TC-01: Real-Time Cart Calculation & Boundary Values
* **Priority:** High
* **Preconditions:** User is on `menu.html` with an empty cart.
* **Test Steps:**
  1. Add 1 unit of *Kazy* (3,500 KZT) to the cart.
  2. Navigate to `order.html`.
  3. Click the `+` button twice to set quantity to `3`.
  4. Verify subtotal, tax, and delivery fee calculations.
  5. Click the `-` button until quantity reaches `1`, then click `-` again (or `Remove`).
* **Expected Result:**
  * At quantity `3`, subtotal equals `10,500 KZT`, and total reflects accurate tax and delivery addition.
  * Quantity cannot drop below `1` without removing the item from the cart; removing the last item displays an empty-cart state with `0 KZT` total.
* **Actual Result:** Calculations update accurately in real time; item removes cleanly at zero.
* **Status:** Pass

### TC-02: Table Reservation Form Validation (Negative Testing)
* **Priority:** High
* **Preconditions:** User is on `reservations.html`.
* **Test Steps:**
  1. Leave the `Name` and `Phone` fields empty.
  2. Enter `0` or `-2` in the `Number of Guests` field.
  3. Select a past date in the date picker (if permitted by input).
  4. Click `Confirm Reservation`.
* **Expected Result:** Form submission is prevented; validation highlights missing required fields and rejects non-positive guest counts.
* **Actual Result:** Validation blocks submission and prompts the user to enter valid required inputs.
* **Status:** Pass

### TC-03: Responsive Layout Breakpoints (`< 576px` Mobile View)
* **Priority:** Medium
* **Preconditions:** Open `index.html`, `menu.html`, and `staff.html` in Chrome DevTools Device Toolbar (`375x812` — iPhone X/13).
* **Test Steps:**
  1. Scroll vertically through the Home Page hero section and featured dish cards.
  2. Navigate to `staff.html` and inspect the staff schedule table and table status grid.
* **Expected Result:** All images scale proportionally without overflow; data tables either stack or scroll horizontally within their container without breaking page width.
* **Actual Result:** Desktop (`1440px`) and Tablet (`768px`) layouts render properly. On Mobile viewports narrower than `375px`, the **Staff Schedule** table on `staff.html` overflows the screen width, causing horizontal scrolling (logged as `BUG-01`).
* **Status:** Fail

---

## 3. Bug Reports

### BUG-01: Staff Schedule Table Overflows Viewport on Small Mobile Screens (`320px–375px`)
* **Severity:** Minor
* **Priority:** Medium
* **Environment:** Chrome 131, Mobile Viewport `360x800`
* **Steps to Reproduce:**
  1. Open `staff.html` on a mobile screen narrower than `375px`.
  2. Scroll down to the **Staff Schedule** table.
* **Actual Result:** The multi-column table slightly exceeds the viewport width, causing minor horizontal page scrolling.
* **Expected Result:** The table should be wrapped in a responsive container (`overflow-x: auto` / Bootstrap `.table-responsive`) so only the table scrolls horizontally.
* **Status:** Open

### BUG-02: Combined Category Filter & Search Query Reset Issue
* **Severity:** Minor
* **Priority:** Low
* **Environment:** Chrome 131, Desktop `1440x900`
* **Steps to Reproduce:**
  1. Navigate to `menu.html`.
  2. Select the `Drinks` category filter.
  3. Type `"Kuyrdak"` into the search bar, then clear the search input.
* **Actual Result:** Clearing the search input resets the view to *All Categories* instead of preserving the active `Drinks` filter.
* **Expected Result:** Clearing the search bar should display all items within the currently selected `Drinks` category.
* **Status:** Open (Planned for next UI iteration)
