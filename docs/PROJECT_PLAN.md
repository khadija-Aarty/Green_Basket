# GreenBasket project plan

## Purpose

GreenBasket is planned as an online marketplace for household gardeners in Bangladesh. It helps buyers discover locally grown produce and plants while giving sellers tools to manage listings, orders, and verification.

This document summarizes the planning baseline from the Group 5 WBS and risk/cost analysis workbook. It records estimates and intended scope; it is not a claim that the project has been delivered.

## Work breakdown baseline

| Measure | Baseline |
| --- | ---: |
| Planned duration | 6 months |
| Epics | 5 |
| Features | 18 |
| Tasks | 74 |
| Story points | 87 |
| Estimated effort | 359 hours |

## Epics

1. **User and Seller Management** — account registration, seller verification, and profiles.
2. **Product Catalog and Search** — listings, categories, search, filters, and comparison.
3. **Cart, Orders and Payment** — cart, checkout, payment options, and order tracking.
4. **Delivery and Logistics** — delivery zones, courier connection, and self-pickup.
5. **Reviews, Ratings and Admin Panel** — reviews, complaints, moderation, and reporting.

## Delivery sequence

- **Sprint 0:** refine the backlog and prepare the project.
- **Sprint 1:** registration, seller verification and profiles, and initial listings.
- **Sprint 2:** category browsing, search and comparison, cart, and cash-on-delivery checkout.
- **Sprint 3:** payment integration, order tracking, delivery zones, courier integration, and pickup.
- **Sprint 4:** ratings, reviews, and complaint handling.
- **Sprint 5:** moderation and sales/commission reporting.

The workbook schedules seller trust and the product catalog early because checkout, delivery, and reviews depend on them.

## Risk themes and responses

| Risk theme | Planned response |
| --- | --- |
| Key developer availability | Keep code reviewed and documented; pair on core backend work. |
| Payment provider approval delays | Request merchant and sandbox access early; retain cash on delivery as a launch fallback. |
| Limited integration experience | Run technical spikes before estimates and use provider sample code. |
| Seller identity-document handling requirements | Restrict access, encrypt stored documents, and define retention/deletion rules before launch. |
| Courier price or service changes | Keep the courier integration replaceable and offer self-pickup. |
| Launch traffic or service outage | Load-test before launch, use cloud scaling, and pilot in one Dhaka zone first. |

## Cost and control approach

The workbook organizes the budget into development, seller onboarding and marketing, hosting/SMS/storage, design and user testing, payment/courier setup, and project management. It also tracks expected monetary value, contingency reserve, and earned-value measures.

Exact financial estimates are intentionally kept in the team's workbook rather than published in this public repository. Revisit the estimates during backlog refinement and compare actual effort and spend with the baseline as work progresses.

## Frontend prototype status

The current index.html demonstrates the main buyer, seller, and admin journeys with sample catalog data. Production delivery still needs a backend and database, secure authentication, real OTP delivery, protected identity-document storage, payment gateway callbacks, courier APIs, notifications, and persistent reporting.

The HTML prototype displays demo OTP values in the page and keeps application data in memory. It is suitable for review and demonstration only; it must not be used to handle real credentials or customer data.
