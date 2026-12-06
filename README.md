# Mangilik As — Restaurant Management Web Application

A responsive, multi-page web application for a traditional Kazakh restaurant (**"Mangilik As"** — *Eternal Food*), built with semantic HTML5, modern CSS3, Bootstrap 5.3, and Vanilla JavaScript. The platform provides interactive menu browsing, table reservations, online food ordering with persistent cart state, and an internal staff operations dashboard.

---

## Live Demo & Documentation

- **Live Application:** [Mangilik As on Netlify](https://restaurantmanagementsystemproject.netlify.app/) 
- **QA Artifacts:** [QA_DOCUMENTATION.md](./QA_DOCUMENTATION.md) 
- **Source Repository:** [GitHub — Set001YT](https://github.com/Set001YT/restaurantmanagementsystemproject)

---

## Application Architecture & Pages

The application consists of **6 interconnected pages** sharing a unified sticky navigation bar, responsive footer, and consistent design tokens:

### 1. Home Page (`index.html`)
- **Hero Section:** Full-width banner with primary Call-to-Action (CTA) routing to table reservations.
- **Brand Story:** Overview of the restaurant's culinary heritage paired with interior photography.
- **Featured Dishes:** Responsive card grid highlighting signature Kazakh dishes (*Kazakh Et*, *Kazy*, *Kuyrdak*) with pricing in KZT and quick menu navigation.
- **Customer Testimonials:** Verified guest reviews with 5-star ratings.

### 2. Interactive Menu (`menu.html`)
- **Category Filtering:** Instant client-side filtering across *All*, *Appetizers*, *Main Courses*, *Desserts*, and *Drinks*.
- **Live Search:** Real-time, case-insensitive keyword search across dish titles and descriptions.
- **Add-to-Cart Integration:** Direct item addition with visual feedback and state synchronization.
- **Pricing Comparison Table:** Structured semantic data table summarizing portion sizes, preparation times, and prices.

### 3. Table Reservations (`reservations.html`)
- **Booking Form:** Date picker, time slot selector, guest count input, and customer contact fields.
- **Interactive Floor Layout:** Visual table selection interface allowing guests to choose preferred seating zones.
- **Cancellation Policy & Validation:** Client-side form validation blocking empty required fields and invalid formats, paired with booking terms.

### 4. Online Ordering & Cart (`order.html`)
- **Persistent Cart State:** Powered by browser `localStorage` so selected dishes and quantities survive page reloads.
- **Dynamic Quantity Controls:** Increment (`+`), decrement (`-`), and item removal with automatic boundary handling.
- **Real-Time Financial Calculations:** Automatic calculation of item subtotals, tax rates, and delivery/pickup fees.
- **Checkout Flow:** Delivery vs. pickup toggle, special kitchen instructions field, and order confirmation state.

### 5. Staff Operations Dashboard (`staff.html`)
- **Daily KPI Metrics:** Summary cards displaying active order count, daily revenue, and table occupancy percentage.
- **Live Order Queue:** Interactive order management interface allowing staff to accept incoming orders and update statuses (`Pending` → `Preparing` → `Ready`).
- **Table Status Grid & Staff Schedule:** Real-time visual map of occupied/available tables and a structured shift schedule table.

### 6. Contact & About (`contact.html`)
- **Culinary Team:** Chef profiles styled with CSS Grid.
- **Location & Hours:** Address details (`29 Satpayev St., Astana`), operating hours, and contact channels.
- **Inquiry Form:** Validated contact form for customer feedback and event inquiries.

---

## Tech Stack & Engineering Highlights

| Layer | Technologies & Implementation Details |
| :--- | :--- |
| **Markup** | Semantic **HTML5** (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), accessible form labels, structured data tables |
| **Styling** | **CSS3** (CSS Grid for multi-card layouts, Flexbox for alignment and navbars, CSS Custom Properties for color theming `#d4611e` / `#2c3e50`, keyframe transitions) |
| **Framework** | **Bootstrap 5.3** (responsive 12-column grid system, utility classes, mobile-first breakpoints) |
| **Client Logic** | **Vanilla JavaScript (ES6+)** — DOM manipulation, event delegation, array filtering/search, `localStorage` persistence, client-side form validation |
| **Deployment** | **Netlify** — Continuous static hosting with instant asset delivery |

### Responsive Breakpoints
The layout is engineered and tested across standard device viewports:
- **Desktop (`> 992px`):** Multi-column CSS Grid layouts, expanded horizontal navigation, full data tables.
- **Tablet (`768px – 992px`):** Adaptive 2-column card grids, adjusted spacing and typography scaling.
- **Mobile (`< 576px`):** Single-column stacked layouts, collapsible mobile navigation, touch-friendly controls.

---

## QA Testing & Verification

This project was systematically tested from a manual QA perspective to ensure functional accuracy, data integrity, and cross-device compatibility. Full documentation is maintained in [QA_DOCUMENTATION.md](./QA_DOCUMENTATION.md).

- **Functional & State Testing:** Verified cart persistence across sessions (`localStorage`), real-time tax/delivery math, and dynamic menu search/filtering combinations.
- **Form & Boundary Testing:** Validated required fields, negative/zero guest counts, and edge cases across reservation, order, and contact forms.
- **Responsive & Cross-Browser UI Testing:** Inspected layout behavior in Chrome DevTools across Desktop (`1440×900`), Tablet (`768×1024`), and Mobile (`375×812`) viewports to eliminate horizontal overflow and layout shifts.

---

## Project Structure
```
mangilik-as-frontend/
├── index.html              # Home page (hero, story, featured dishes, reviews)
├── menu.html               # Interactive menu with category filters & live search
├── reservations.html       # Table booking form & visual seating layout
├── order.html              # Shopping cart, real-time calculations & checkout
├── staff.html              # Internal staff dashboard, order queue & shift schedule
├── contact.html            # Chef profiles, location info & contact inquiry form
├── QA_DOCUMENTATION.md     # Manual test cases, UI checklist & bug reports
└── README.md               # Project documentation
```

---

## Local Setup

1. **Clone the repository:**
```bash
git clone https://github.com/Set001YT/mangilik-as-frontend.git
cd mangilik-as-frontend
```

2. **Run locally:**
Open index.html directly in any modern browser, or launch via VS Code Live Server extension (http://127.0.0.1:5500). 
No build step or external package installation is required.

## Future Roadmap

- **Full-Stack Integration:** Connect the frontend SPA to the [Kazakh Restaurant REST API](https://github.com) (`Node.js / Express / MongoDB`) for real database persistence, JWT authentication, and RBAC-protected staff/admin routes.
- **Payment Gateway:** Integrate online payment processing for delivery orders.
- **Automated E2E Tests:** Add Playwright or Cypress end-to-end test suites covering critical checkout and reservation flows.


## Author

- **Name:** Asset Iglikov
- **Education:** B.Sc. in Software Engineering, Astana IT University (AITU)
- **GitHub:** [Set001YT](https://github.com/Set001YT)
