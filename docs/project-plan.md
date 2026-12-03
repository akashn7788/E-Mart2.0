# e-MART: Project Plan

**Version:** 1.0  
**Last updated:** 3 Dec 2026  
**Status:** Setup complete, database design in progress

## 1. Goal

I am rebuilding e-MART, an online store originally built as a CDAC group project, as a solo full-stack application from scratch. The target is a functional, tested and deployed MVP by **15 Dec 2026**, where I can explain every layer from the React UI down to the database.

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React (JavaScript, Vite), HTML, CSS |
| Backend | ASP.NET Core Web API (.NET 10 LTS), C# |
| Data access | Entity Framework Core 10 (Code First, migrations) |
| Database | Microsoft SQL Server |
| Authentication | JWT |
| API testing | Postman |
| Source control | Git and GitHub |
| Hosting | Microsoft Azure |

### Stack decisions

- **.NET 10 instead of .NET 8:** .NET 8 reached end of support on 10 Nov 2026. .NET 10 is the current LTS release. The SDK is pinned in `global.json` (rollForward `latestFeature`).
- **Layered monolith instead of microservices:** a single deployable API with clear layers is the right size for this scope. Microservices would add network, deployment and data-consistency complexity without a real benefit here.
- **JavaScript instead of TypeScript:** keeps the frontend learning curve focused on React itself for this MVP. TypeScript is a candidate for a later iteration.

## 3. MVP Scope

### Must have
- User registration and login (JWT)
- Category and subcategory browsing
- Product list with brand and price-range filters
- Cart: add item, change quantity, remove item
- Checkout with member price vs cardholder price, and e-points (earn and redeem), executed in a database transaction
- Simulated payment
- Printable invoice page
- Deployment to Azure

### If time permits
- Invoice emailed to the customer
- Invoice as PDF
- Store pickup selection

### Out of scope
- Legacy browser support (IE6, Netscape) listed in the original BRD
- Multilingual site
- e-MART card application form
- Static pages (About, Careers, Partners, Contact)
- Admin panel
- Real payment gateway

## 4. Milestones

| Date | Milestone | Status |
|---|---|---|
| 3 Dec | Requirements review, tool setup, Git repository | ✅ Done |
| 4 Dec | Database design review, ER diagram | |
| 5 Dec | Solution structure, entities, DbContext, migrations, seed data, catalog APIs | |
| 6 Dec | Registration, password hashing, JWT, cart API | |
| 7 Dec | Checkout and e-points rules design | |
| 8 Dec | Checkout API with transaction | |
| 9 Dec | React project setup, routing | |
| 10 Dec | Product listing UI connected to the API | |
| 11 Dec | Login UI and token handling | |
| 12 Dec | Cart, checkout and invoice UI; end-to-end flow | |
| 13 Dec | Global exception handling, unit tests, Azure deployment | |
| 14 Dec | Fixes, README, documentation | |
| 15 Dec | MVP complete | |

## 5. Open Points in the Requirements

- The original database design is marked by its author as neither final nor complete. I will review it against the BRD and document my own design.
- **e-points:** the BRD says cardholders earn e-points equal to 10% of the purchase amount, but does not define whether points are earned on the part of a purchase paid with points.
- **Invoice:** the BRD says the invoice should *preferably* be a PDF; the synopsis requires an emailed copy. Both are in "if time permits".

## 6. Development Environment

- Windows 11
- .NET SDK 10.0.400
- Node.js 26, npm 11
- SQL Server Express, SSMS
- Visual Studio 2026, VS Code
- Git 2.54
