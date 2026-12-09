# GreenBasket

A Bangladesh-focused marketplace prototype that connects household gardeners with buyers looking for homegrown produce, flowers, saplings, and ornamental plants.

GreenBasket is a single-page frontend prototype built with HTML, CSS, and vanilla JavaScript. Its feature scope follows the Group 5 WBS and risk/cost planning workbook.

## What the prototype covers

- Buyer and seller registration flows with a demo OTP preview
- Product browsing by category, search, seller area, organic status, and price
- Product comparison across sellers
- Cart, checkout, order status, delivery, and self-pickup flows
- Seller profiles, listings, and verification screens
- Reviews, complaints, and an administration interface

## Project baseline

The planning workbook defines five epics, 18 features, 74 tasks, 87 story points, and 359 estimated hours across a six-month plan. See [the project plan](docs/PROJECT_PLAN.md) for the roadmap, risk themes, and prototype boundaries.

## Run locally

No build tools or package installation are required. Open index.html in a modern browser.

The repository is also configured for GitHub Pages. The site is available at:

<https://khadija-aarty.github.io/Green_Basket/>

## Repository layout

    .
    ├── index.html
    ├── README.md
    ├── .gitignore
    └── docs/
        └── PROJECT_PLAN.md

## Prototype limitations

This is a frontend demonstration, not a production marketplace. Buyer and seller demo accounts are saved in localStorage in the current browser, so they persist on that browser but do not sync across devices. Other marketplace data resets on refresh. OTP is displayed as a demo value; there is no production server-side authentication, document storage, payment processing, notifications, or courier integration. Do not enter real passwords, identity documents, or payment details.

Detailed budget figures remain in the team's planning workbook and are not duplicated in this public repository.
