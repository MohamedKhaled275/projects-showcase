# Projects Showcase

> Production and client projects I've built as a Flutter Developer.
> The source code is private (company/client work), so this repo documents **what I built, how I built it, and the decisions behind it**.

**Projects:** [Ankh](#ankh-car-marketplace) · [Tamkeen SRS](#tamkeen-srs) · [Buynuk](#buynuk) · [SunsetStay](#sunsetstay)

---

## How I Structure My Apps

Across these projects I follow the same foundations:

```text
Presentation   →   Domain   →   Data
(UI + Cubit)       (Use cases,    (Repository impl,
                    entities,      remote data sources
                    repository     with Dio, models)
                    contracts)
```

- **State management:** Cubit / BLoC
- **Dependency injection:** GetIt + Injectable
- **Networking:** RESTful APIs (Dio) with JSON handling
- **UI:** Flutter ScreenUtil, reusable custom widgets, Google Fonts
- **Workflow:** Git/GitHub, code reviews, collaboration with cross-functional teams

---

## Ankh Car Marketplace

**Period:** 05/2025 – 04/2026 · **Type:** Team project at Nplanet

A full-featured car marketplace where users can list, buy, and manage vehicles.

**Key features**
- Vehicle listing, browsing, and management
- Inspection requests and reports
- Multiple REST API integrations for product listings and inspection flows

**What I worked on**
- Implemented the feature layers with Clean Architecture and Cubit
- Integrated the REST APIs for listings, inspection requests, and reports
- Built responsive UI components with ScreenUtil and Google Fonts
- Applied dependency injection with GetIt & Injectable for modularity and testability

**Tech:** `Flutter` `Dart` `Cubit` `Clean Architecture` `GetIt` `Injectable` `REST APIs`

| Screen 1 | Screen 2 | Screen 3 |
|---|---|---|
| ![](assets/ankh-1.png) | ![](assets/ankh-2.png) | ![](assets/ankh-3.png) |

---

## Tamkeen SRS

**Period:** 10/2025 – 12/2025 · **Type:** Enterprise mobile app

The mobile version of Tamkeen SRS (Service Request System), an enterprise resource management platform.

**Key features**
- Business modules: Sales, Purchasing, Inventory, CRM, and Accounting
- **ZATCA e-invoicing** integration
- Multi-company management
- User roles with secure authentication
- Arabic localization

**What I worked on**
- Built business modules inside a scalable, modular mobile architecture
- Integrated REST APIs to sync with the backend ERP system for real-time, consistent data
- Designed responsive interfaces optimized for mobile performance
- Focused on data security, performance, and usability

**Tech:** `Flutter` `Dart` `Cubit` `Clean Architecture` `REST APIs`

| Screen 1 | Screen 2 | Screen 3 |
|---|---|---|
| ![](assets/tamkeen-1.png) | ![](assets/tamkeen-2.png) | ![](assets/tamkeen-3.png) |

---

## Buynuk

**Period:** 01/2026 – 02/2026 · **Type:** Client e-commerce app

A client-facing e-commerce app for smartphones, smart watches, and mobile/hardware accessories.

**Key features**
- Product listings and categories
- Cart management and orders
- User accounts
- Secure online payment integration

**What I worked on**
- Implemented Clean Architecture with Cubit for a scalable, testable codebase
- Integrated REST APIs across the full purchasing flow
- Built the payment method integration for online transactions
- Designed a responsive UI optimized for different screen sizes and devices

**Tech:** `Flutter` `Dart` `Cubit` `Clean Architecture` `REST APIs` `Payments`

| Screen 1 | Screen 2 | Screen 3 |
|---|---|---|
| ![](assets/buynuk-1.png) | ![](assets/buynuk-2.png) | ![](assets/buynuk-3.png) |

---

## SunsetStay

**Period:** 04/2026 – 07/2026 · **Type:** Production-ready property rental app

**Key features**
- Authentication and CRUD operations
- Property images with multipart uploads
- In-app payments with **Paymob Unified Checkout**, handling success/failure callbacks through WebView
- **Firebase Remote Config** for remote configuration and a maintenance mode
- Google Maps integration
- Arabic & English localization

**What I worked on**
- Built the app with Clean Architecture, Cubit/BLoC, and GetIt + Injectable
- Integrated REST APIs with Dio (auth, CRUD, data retrieval, image upload)
- Built reusable, responsive UI components with ScreenUtil
- Debugged and resolved Android build, Gradle, dependency, and version compatibility issues for production releases

**Tech:** `Flutter` `Dart` `Cubit` `Dio` `Firebase` `Paymob` `Google Maps`

| Screen 1 | Screen 2 | Screen 3 |
|---|---|---|
| ![](assets/sunsetstay-1.png) | ![](assets/sunsetstay-2.png) | ![](assets/sunsetstay-3.png) |

---

## Let's Talk

I'm happy to walk through the architecture and technical decisions of any of these projects.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamed-khaled-7b154922b)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohamedkhaled272901@gmail.com)
