# Deliverable 4: PMV + Documentation

**Course:** ST0251 — 2026-2
**Project:** PriceWise
**Team members:** Juan Diego Cortés, Santiago Arellano Lopez, Juan José Acevedo Otálvaro (Scrum Master, Sprint 4), David Santiago Duarte Niño
**Repository:** https://github.com/Are0206/PriceWise

---

## 1. Validation of Product Vision and Course Requirements

### 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| Vision | A web application for grocery shoppers that centralizes price comparison across multiple supermarkets, so users save time and money. | Achieved | One catalog with 5,043 products and 6,540 current prices from 4 supermarkets (Carulla, D1, Jumbo, Éxito), imported from the Los Precios API (RF-38 to RF-40). The price comparison page (RF-8) shows every supermarket's price for a product, cheapest first. |
| Target group | Grocery shoppers who want to save time and money by comparing supermarket prices. | Achieved | No technical knowledge is needed: search, filters and lists work without an account, and the layout works on phones. Registered users also get favorites, reviews, price-drop alerts and the savings Wrapped. |
| Needs | Problems: scattered prices, comparing takes time, shoppers overspend. Benefits: save time, reduce expenses, make informed decisions. | Achieved | Scattered prices: one catalog and one search. Time: the shopping list computes the total at every supermarket at once (RF-2). Overspending: estimated savings against the most expensive supermarket (RF-3), price history, and favorite price-drop alerts. Informed decisions: supermarket statistics (RF-42), category analysis (RF-45), reviews and nutritional info. |
| Product | 21 features prioritized with MoSCoW (registration, search, comparison, lists, recommendation, filters, sorting, offer notifications, savings, nutrition, reviews, sharing, favorites; in-app purchases as Won't). | Mostly achieved (20 of 21) | Every Must and Should feature is implemented except "Search supermarkets" (RF-10, postponed: with only 4 supermarkets a list is enough). "Offer notifications" is partly covered by price-drop alerts on favorites (shown in the app, not pushed). In-app purchases stay out of scope by design. See 1.3. |
| Business goals | Centralize price information; help users reduce shopping costs; simplify price comparison; build a reliable, easy-to-use platform. | Achieved | Centralized: automatic import from the Los Precios API instead of manual entry. Reduce costs: savings per list and the Wrapped summary across lists. Simplify: one list, one answer ("buy everything here"). Reliable: 167 automated tests running in GitHub Actions on every push, production settings validated with `manage.py check --deploy`, and a full technical audit (`docs/audit/`). |

### 1.2. Data Analytics Requirement Validation

PriceWise turns the imported price data and the users' own lists into insights. All of them are computed on demand from the database; no external analytics service is used.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Cheapest supermarket and estimated savings (RF-2, RF-3) | Items and quantities of a shopping list; current price of each product at each supermarket | Total cost of the list at each supermarket, the cheapest one, and the savings against the most expensive one | Where to do the whole shopping trip |
| Price comparison and lowest price (RF-8, RF-32) | Current prices of one product at every supermarket | Ranking of supermarkets for that product and its lowest price | Where to buy a specific product |
| Price history chart (built on RF-40) | `PriceHistory`: dated price observations per product and supermarket (6,790 observations since 2026-10-29) | Price trend of a product at each supermarket over time | Whether to buy now or wait, and which store is consistently cheaper |
| Supermarket statistics dashboard (RF-42) | Prices grouped by category, number of products, user reviews per supermarket | Average price per category (bar chart), catalog size and average rating of each supermarket | Which supermarket to trust for a type of product |
| Category price analysis for lists (RF-45) | Items of a shopping list grouped by category, with their prices | Spend distribution of the list by category (chart) | Which categories drive the cost and where to cut back |
| Favorite price-drop alerts (built on RF-41) | Price when the product was marked as favorite vs. current lowest price | Which favorites got cheaper and by how much; count in the header | When to buy a product the user is watching |
| Savings Wrapped (new, RF-46) | All of a user's shopping lists, with the lowest and highest current price of each item | Total saved and percentage, cumulative "with vs. without PriceWise" chart, supermarket that won most often, category with most savings, product with the biggest price gap, shopper profile | How the user shops and how much PriceWise helps over time |

### 1.3. Project Requirements

Identifiers follow the GitHub issues, which are the team's backlog. Requirements from Deliverable 1 that never got their own issue are listed with their Deliverable 1 number (`D1-n`).

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| RF-1 | The PriceWise system shall provide users with the ability to create a shopping list within 2 seconds. (M) | Yes | 1 | Santiago Arellano |
| RF-2 | If a shopping list is completed then the PriceWise system shall recommend the most cost-effective supermarket within 2 seconds. (M) | Yes | 1 | Juan Diego Cortés |
| RF-3 | If a shopping list is completed then the PriceWise system shall calculate the estimated savings compared to the most expensive supermarket within 3 seconds. (M) | Yes | 1 | Juan Diego Cortés |
| RF-4 | The PriceWise system shall provide users with the ability to edit a shopping list and apply changes within 2 seconds. (M) | Yes | 1 | Santiago Arellano |
| RF-5 | The PriceWise system should provide users with the ability to delete a shopping list within 2 seconds. (S) | Yes | 2 | Juan José Acevedo |
| RF-6 | The PriceWise system shall provide users with the ability to search for products by name within 2 seconds. (M) | Yes | 1 | David Duarte |
| RF-7 | The PriceWise system shall provide users with the ability to search for products by supermarket within 2 seconds. (M) | Yes | 1 | David Duarte |
| RF-8 | If a user selects a product then the PriceWise system must compare the product prices across available supermarkets within 3 seconds. (M) | Yes | 1 | Juan José Acevedo |
| RF-9 | If a user selects a product then the PriceWise system must display the product details within 2 seconds. (M) | Yes | 1 | Juan José Acevedo |
| RF-10 | The PriceWise system shall provide users with the ability to search for supermarkets by name within 2 seconds. (M) | No (postponed) | — | — |
| RF-11 | If a shopping list is completed then the PriceWise system shall recommend the most cost-effective product within 2 seconds. (M) | No (postponed) | — | — |
| RF-12 | The PriceWise system should provide users with the ability to filter products by category within 2 seconds. (S) | Yes | 2 | Juan Diego Cortés |
| RF-13 | The PriceWise system should provide users with the ability to sort products by price in ascending or descending order within 2 seconds. (S) | Yes | 2 | Juan José Acevedo |
| RF-14 | The PriceWise system should provide users with the ability to filter products by a price range within 2 seconds. (S) | Yes | 2 | Santiago Arellano |
| RF-15 | The PriceWise system should provide users with the ability to share shopping lists with other users within 3 seconds. (S) | Yes | 2 | Juan Diego Cortés |
| RF-16 | The PriceWise system should provide users with the ability to save other users' shopping lists within 2 seconds. (S) | No (postponed) | — | Santiago Arellano |
| RF-17 | The PriceWise system should provide users with the ability to mark products as favorites within 1 second. (S) | Yes | 2 | David Duarte |
| RF-18 | The PriceWise system should provide users with the ability to delete shopping lists that were shared with them within 2 seconds. (S) | No (postponed) | — | David Duarte |
| D1-19 | If a shopping list is completed then the PriceWise system should calculate the total cost for each supermarket within 3 seconds. (S) | Yes (delivered with RF-2) | 1 | Juan Diego Cortés |
| D1-20 | The PriceWise system should display the supermarkets location within 2 seconds. (S) | Yes (as RF-44) | 4 | Santiago Arellano |
| D1-22 | The PriceWise system should display the opening hours of each supermarket within 2 seconds. (C) | Yes (as RF-43) | 4 | David Duarte |
| RF-24 | The PriceWise system could provide users with the ability to register an account within 30 seconds. (C) | Yes | 2 | Santiago Arellano |
| D1-25 | If a product is on sale then the PriceWise system could notify users within 1 minute. (C) | Partial (in-app price-drop alerts on favorites, no push notifications) | 4 | Juan José Acevedo |
| RF-29 | The PriceWise system could provide users with the ability to log in using their registered account credentials within 2 seconds. (C) | Yes | 2 | David Duarte |
| D1-30 | The PriceWise system could provide users with the ability to log out of their account within 1 second. (C) | Yes (delivered with RF-29) | 2 | David Duarte |
| RF-30 | The PriceWise system could provide users with the ability to submit product reviews within 3 seconds. (C) | Yes | 3 | Juan José Acevedo |
| RF-31 | The PriceWise system could provide users with the ability to delete their product reviews within 2 seconds. (C) | Yes | 3 | Juan José Acevedo |
| RF-32 | The PriceWise system should display the lowest price for a product within 2 seconds. (S) | Yes | 3 | David Duarte |
| RF-33 | If nutritional information is available then the PriceWise system could display the nutritional information within 2 seconds. (C) | Yes | 3 | David Duarte |
| RF-34 | The PriceWise system could provide users with the ability to submit supermarket reviews within 3 seconds. (C) | Yes | 3 | Juan Diego Cortés |
| RF-35 | The PriceWise system could provide users with the ability to delete their supermarket reviews within 2 seconds. (C) | Yes | 3 | Juan Diego Cortés |
| RF-36 | The PriceWise system could provide users with the ability to change their account password within 3 seconds. (C) | Yes | 3 | Santiago Arellano |
| RF-37 | The PriceWise system shall provide users with the ability to duplicate a shopping list within 2 seconds. (S) | Yes | 3 | Santiago Arellano |
| D1-34 | The PriceWise system could provide users with the ability to filter supermarkets by proximity within 2 seconds. (C) | No | — | — |
| RF-38 | The PriceWise system could retrieve product, price, and supermarket information from the Los Precios API. (C) | Yes | 4 | Juan Diego Cortés |
| RF-39 | The PriceWise system could validate and normalize the product, price and supermarket data obtained from the API before storing it. (C) | Yes | 4 | Juan Diego Cortés |
| RF-40 | The PriceWise system could store and update product and price information obtained from the API and record dated price observations for historical analysis. (C) | Yes | 4 | Juan José Acevedo |
| RF-41 | The PriceWise system could list all products selected as favorite by the user within one second. (C) | Yes | 4 | Juan José Acevedo |
| RF-42 | The PriceWise system could display a statistics dashboard on each supermarket's detail page, with the average price per category, the number of products and the average rating, within 3 seconds. (C) | Yes | 4 | David Duarte |
| RF-43 | If opening-hour information is available, then the PriceWise system could display each supermarket's opening hours within 1 second. (C) | Yes | 4 | David Duarte |
| RF-44 | The PriceWise system could display the addresses of supermarkets in Medellín within 1 second. (C) | Yes | 4 | Santiago Arellano |
| RF-45 | The PriceWise system could display a chart showing the total cost of products grouped by category after calculating a shopping list. (C) | Yes | 4 | Santiago Arellano |
| RF-46 (new) | The PriceWise system could display a savings summary across all of the user's shopping lists, with the total saved and a chart comparing the cumulative cost with and without PriceWise, within 3 seconds. (C) | Yes | 4 | Juan José Acevedo |
| D1-35 | The PriceWise system won't provide users with the ability to create a shopping cart under any circumstance. (W) | No (out of scope) | — | — |
| D1-36 | The PriceWise system won't provide users with the ability to add other users as friends under any circumstance. (W) | No (out of scope) | — | — |
| D1-37 | The PriceWise system won't allow users to purchase products directly through the application under any circumstance. (W) | No (out of scope) | — | — |

### 1.4. Deployment Validation

> **TODO (team):** fill in once the app is deployed.
> - Deployment URL: `https://...`
> - Screenshot of the deployed home page.
> - Limitations of the hosting plan (sleep after inactivity, storage, etc.).

The project is ready for production configuration: `DJANGO_ENV=production` forces `DEBUG=False`, requires a secret key and allowed hosts, enables HTTPS redirects, HSTS and secure cookies, and serves static files from `STATIC_ROOT` (`collectstatic`). `python manage.py check --deploy` passes with the production variables. The variables are documented in the README.

If the app is not public at review time, alternative evidence: the green GitHub Actions run on `main`, the `check --deploy` output, and the local run on `http://127.0.0.1:8000/`.

---

## 2. System design

### 2.1. Deployment View

UML deployment diagram:

<img width="100%" alt="deployment_pricewise4" src="https://github.com/user-attachments/assets/0350a073-8726-49e7-9786-020a535d96e0" />


<details><summary>PlantUML source</summary>

```plantuml
@startuml PriceWise-Deployment
title PriceWise - Deployment Diagram (Deliverable 4)
skinparam shadowing false

node "Client device (PC / smartphone)" <<device>> {
  node "Web browser" <<execution environment>> {
    artifact "HTML5 / CSS3 / JavaScript" as front
    artifact "GSAP 3 (CDN)" as gsap
  }
}

node "Application server" <<device>> {
  node "Python 3.14" <<execution environment>> {
    node "Django 6.0.8" <<framework>> {
      component "products" as products
      component "shopping_lists" as lists
      component "accounts" as accounts
      component "Django admin" as admin
      component "sync_losprecios\n(management command)" as sync
    }
    artifact "Pillow 13.0.0" as pillow
    artifact "requests 2.34.2" as requests
  }
  database "SQLite 3\n(db.sqlite3)" as db
  folder "staticfiles / media" as static
}

cloud "Los Precios API\n(losprecios.co)" <<external system>> as api

node "GitHub" <<cloud>> {
  artifact "Repository (main / develop)" as repo
  component "GitHub Actions\n(CI tests, Sync Los Precios)" as gha
}

front --> products : HTTP/HTTPS
front --> lists : HTTP/HTTPS
front --> accounts : HTTP/HTTPS
products --> db : Django ORM
lists --> db : Django ORM
accounts --> db : Django ORM
products --> static
sync --> requests
requests --> api : HTTPS / JSON (API key)
sync --> db : Django ORM
gha --> repo : pull request with updated data
@enduml
```

</details>

- **Client device** (PC or phone): any modern web browser, HTML5 + CSS3 + JavaScript (vanilla), GSAP 3 from a CDN.
- **Application server**: Python 3.14, Django 6.0.8 (MVT), Pillow 13.0.0, requests 2.34.2. Apps `products`, `shopping_lists`, `accounts` and the Django admin. Communicates with the client over HTTP/HTTPS.
- **Database**: SQLite 3 file (`db.sqlite3`) on the same server, accessed through the Django ORM.
- **External service**: Los Precios API (`losprecios.co`, HTTPS + JSON, API key). Consumed by the `sync_losprecios` management command.
- **GitHub**: source repository and GitHub Actions (CI with the test suite on every push; manual "Sync Los Precios" workflow that imports fresh data and opens a pull request).

### 2.2. Implementation View

UML component diagram:

> **TODO:** render this PlantUML source to PNG and replace this note with the image.

<details><summary>PlantUML source</summary>

```plantuml
@startuml PriceWise-Components
title PriceWise - Component Diagram (Deliverable 4)
skinparam shadowing false
skinparam componentStyle uml2

actor "Shopper / registered user" as user
actor "Catalog administrator" as adminUser

package "pricewise (project)" {
  component "Settings + root URLs\nbase templates, 404/500" as core
}

package "products" {
  component "Catalog" as catalog
  note right of catalog
    RF-6, RF-7 search; RF-12, RF-13, RF-14 filters/sort
    RF-8 compare; RF-9 detail; RF-32 lowest price
    RF-33 nutritional info; price history chart
  end note
  component "Favorites" as favorites
  note right of favorites : RF-17 mark, RF-41 list, price-drop alerts
  component "Reviews" as reviews
  note right of reviews : RF-30, RF-31 product; RF-34, RF-35 supermarket
  component "Supermarkets" as supers
  note right of supers : RF-42 statistics, RF-43 hours, RF-44 addresses
  component "Los Precios integration\n(client, normalizers,\nloaders, pipeline)" as integration
  note right of integration : RF-38 fetch, RF-39 normalize, RF-40 store + history
  component "Models\n(Product, Price, PriceHistory,\nSupermarket, Category, ...)" as pmodels
}

package "shopping_lists" {
  component "Lists" as lists
  note right of lists : RF-1 create, RF-4 edit, RF-5 delete,\nRF-15 share, RF-37 duplicate
  component "Analysis services" as analysis
  note right of analysis : RF-2 cheapest supermarket, RF-3 savings,\nRF-45 category chart, RF-46 Wrapped
}

package "accounts" {
  component "Accounts" as accounts
  note right of accounts : RF-24 register, RF-29 log in / log out,\nRF-36 change password
}

component "Django auth" as auth
component "Django admin" as admin
component "Los Precios API" <<external>> as api

interface "HTTP" as http
user --> http
http - core
core ..> catalog
core ..> lists
core ..> accounts
core ..> supers

catalog ..> pmodels
favorites ..> pmodels
favorites ..> auth
reviews ..> pmodels
reviews ..> auth
supers ..> pmodels
supers ..> reviews
integration ..> pmodels
integration ..> api : HTTPS / JSON
lists ..> pmodels
lists ..> auth
analysis ..> lists
analysis ..> pmodels
accounts ..> auth
adminUser --> admin
admin ..> pmodels
admin ..> lists
@enduml
```

</details>

| Component | Responsibility | Requirements | Depends on |
|---|---|---|---|
| `pricewise` (project) | Settings (env-driven), root URLs, base templates, 404/500 pages | — | all apps |
| `products` – Catalog | Search, filters, sorting, pagination, product detail, comparison, cheapest price, nutritional info, price history | RF-6, 7, 8, 9, 12, 13, 14, 32, 33 | Models |
| `products` – Favorites | Toggle favorites, favorites list, price-drop alerts | RF-17, RF-41 | Catalog, Accounts |
| `products` – Reviews | Product and supermarket reviews | RF-30, 31, 34, 35 | Accounts |
| `products` – Supermarkets | Supermarket list and detail, addresses, opening hours, statistics dashboard | RF-42, 43, 44 | Models |
| `products.integrations.lospreciosco` | API client → normalizers → loaders → pipeline; `sync_losprecios` command | RF-38, 39, 40 | Los Precios API, Models |
| `shopping_lists` | Create, edit, delete, share, duplicate lists; totals per supermarket, recommendation, savings, category chart, Wrapped | RF-1, 2, 3, 4, 5, 15, 37, 45, 46 | `products` |
| `accounts` | Register, log in, log out, change password | RF-24, 29, 36 | Django auth |
| Django admin | Catalog management | — | all models |

### 2.3. Data Model

```mermaid
erDiagram
    USER ||--o{ SHOPPING_LIST : owns
    USER ||--o{ FAVORITE : marks
    USER ||--o{ PRODUCT_REVIEW : writes
    USER ||--o{ SUPERMARKET_REVIEW : writes
    CATEGORY ||--o{ PRODUCT : groups
    PRODUCT ||--o{ PRICE : "is priced at"
    SUPERMARKET ||--o{ PRICE : sells
    PRICE ||--o{ PRICE_HISTORY : records
    SUPERMARKET ||--o{ SUPERMARKET_LOCATION : has
    SHOPPING_LIST ||--o{ SHOPPING_LIST_ITEM : contains
    PRODUCT ||--o{ SHOPPING_LIST_ITEM : "appears in"
    PRODUCT ||--o{ FAVORITE : "is favorite in"
    PRODUCT ||--o{ PRODUCT_REVIEW : receives
    SUPERMARKET ||--o{ SUPERMARKET_REVIEW : receives

    USER {
        int id PK
        string username
        string password
    }
    CATEGORY {
        int id PK
        string name UK
        string slug UK
    }
    SUPERMARKET {
        int id PK
        string name UK
        int api_id UK
    }
    SUPERMARKET_LOCATION {
        int id PK
        int supermarket_id FK
        string name
        string address
        string opening_hours
    }
    PRODUCT {
        int id PK
        string name
        string search_name
        int category_id FK
        text description
        text nutritional_info
        string image_url
        int api_id UK
    }
    PRICE {
        int id PK
        int product_id FK
        int supermarket_id FK
        decimal amount
        datetime updated_at
    }
    PRICE_HISTORY {
        int id PK
        int price_id FK
        decimal amount
        date price_date
        datetime captured_at
    }
    SHOPPING_LIST {
        uuid id PK
        int owner_id FK
        string name
        datetime created_at
    }
    SHOPPING_LIST_ITEM {
        int id PK
        uuid shopping_list_id FK
        int product_id FK
        int quantity
    }
    FAVORITE {
        int id PK
        int user_id FK
        int product_id FK
        decimal price_when_added
        datetime created_at
    }
    PRODUCT_REVIEW {
        int id PK
        int user_id FK
        int product_id FK
        int rating
        text comment
    }
    SUPERMARKET_REVIEW {
        int id PK
        int user_id FK
        int supermarket_id FK
        int rating
        text comment
    }
```

**Constraints:** one price per (product, supermarket); one history row per (price, date); one favorite and one review per (user, product) and per (user, supermarket); ratings between 1 and 5; one address per (supermarket, address). A category with products and a product in a list cannot be deleted (`PROTECT`).

**Changes since Deliverable 3:** new `PriceHistory`, `SupermarketLocation` (address and opening hours); `api_id` on `Product` and `Supermarket`; `search_name` (accent-insensitive search) and `image_url` on `Product`; `price_when_added` on `Favorite`.

---

## 3. Usability analysis

> **TODO (team):** add the sessions with potential users (who, how many, tasks given). The rows below come from the Sprint 3 UX self-evaluation, the feedback in the Sprint 3 video and the Sprint 4 UX/accessibility audit (`docs/audit/COMPREHENSIVE_AUDIT.md`).

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| The left filter sidebar was cut off on small screens and could not be scrolled | High | The sidebar now scrolls independently and stays sticky |
| The catalog loaded thousands of products at once after the API import | High | Pagination with page links that keep the active filters |
| The search only matched exact accents ("cafe" did not find "Café") | Medium | Accent- and case-insensitive search (`search_name`) |
| The "Product / Supermarket" selector next to the logo looked like a supermarket search | Medium | Relabeled "Por producto / Por supermercado" with an example in the placeholder |
| The lists panel and dialogs could not be closed with Escape and trapped keyboard users | Medium | Native `<dialog>`, focus moves in and back out, Escape closes |
| Low contrast in filter buttons (4.04:1) and the panel close button (1.98:1) | Medium | New text token: 4.81:1 and 5.18:1 (WCAG AA) |
| The favorite heart was 26 px tall and did not announce its state | Medium | 44 px touch target, `aria-pressed`, returns to the same card |
| No custom 404/500 pages; warnings looked like success messages | Low | Branded 404/500 pages; message colors per level |
| Supermarkets without prices showed "Catálogo no disponible en API" | Low | Plain message: "Aún no tenemos precios de este supermercado." |

---

## 4. Repository

- Repository: https://github.com/Are0206/PriceWise (branches: `main` stable, `develop` integration, one feature branch and PR per requirement).
- Commits from all four members; each commit and PR names the requirement it develops (for example branch `RF-40-store-api-data`, commit "test: RF-40 pipeline pagination, ...", PR "Closes #96").
- CI: GitHub Actions runs the 167 tests on every push and pull request.

**Libraries** (`requirements.txt`): Django 6.0.8, Pillow 13.0.0, requests 2.34.2.

**Install and run** (also in the README):

```bash
git clone https://github.com/Are0206/PriceWise.git
cd PriceWise
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Optional, to refresh products and prices from the API (needs `LOSPRECIOS_API_KEY`):

```bash
python manage.py sync_losprecios
```

---

## 5. Executive Project Infographic

> **TODO:** one-page image. Content:

1. **Project overview:** PriceWise — "Your whole list. The lowest total." Team #5: Juan Diego Cortés, Santiago Arellano Lopez, Juan José Acevedo Otálvaro, David Santiago Duarte Niño. Project managers: Eduardo Andrés Piñeros Manjarres, Natalia Ceballos Posada.
2. **Problem (≤50 words):** Grocery prices are scattered across supermarket websites. Comparing one product is tedious; comparing a whole shopping list across stores is something almost nobody does, so shoppers pay more than they need to.
3. **Solution (≤100 words):** PriceWise is a web app that gathers real prices from Carulla, D1, Jumbo and Éxito through the Los Precios API. Users search and filter over 5,000 products, build a shopping list, and PriceWise tells them which supermarket gives the lowest total and how much they save. It also tracks price history, alerts when a favorite gets cheaper, compares supermarkets with statistics, and sums up the savings across all lists in a "Wrapped".
4. **System snapshot:** home/catalog + shopping list with recommendation + Wrapped.
5. **Features:** search and filters · price comparison · shopping lists · cheapest supermarket and savings · favorites and price alerts · reviews · supermarket statistics, addresses and hours · API import with price history · Wrapped.
6. **Stack:** Python 3.14, Django 6, SQLite, HTML/CSS/JS, GSAP, Los Precios API, GitHub + GitHub Actions.
7. **Links:** repository https://github.com/Are0206/PriceWise · deployed app (TODO).

---

## 6. Limitations and Future Work

**Technical limitations**
- SQLite file versioned in the repository (course decision). It does not support concurrent writes well and makes data updates show up as large binary diffs. Future: PostgreSQL (for example on Neon or the hosting provider) and data loaded by the sync job, not committed.
- Data is as fresh as the last sync. The GitHub Actions sync is manual and needs the `LOSPRECIOS_API_KEY` secret. Future: a scheduled sync.
- `PriceHistory.price_date` stores the date the sync ran, not the date the API reports for the price. Future: use the API's date.
- No rate limiting on login. Future: limit failed attempts per IP and user.
- Static files without content hashing; after a deploy, browsers may keep old CSS/JS. Future: `ManifestStaticFilesStorage`.

**Functional limitations**
- Only 4 supermarkets, all from the Los Precios API; only 1,495 products have prices in two or more stores, so many products cannot be compared.
- Comparisons are indicative: no promotions, stock or delivery costs.
- The Wrapped uses each list's creation date and today's prices, not the prices on the day of purchase.

**Planned but not completed**
- RF-10 Search supermarkets by name and RF-11 Recommend cheapest product substitute (postponed).
- RF-16 Save shared lists and RF-18 Delete shared lists (postponed).
- D1-25 Sale notifications (only in-app alerts on favorites; no email or push).
- D1-34 Filter supermarkets by proximity.

**Future enhancements**
- Map of supermarket locations with distance to the user, and recommending the cheapest store nearby.
- Email or push notifications when a favorite drops in price.
- Recommending cheaper substitutes (same category, similar size) inside a list.
- Splitting a list between two supermarkets when it saves enough to justify the second trip.
- Sharing the Wrapped as an image.

---

## 7. Project Management

### 7.1. Backlog

Backlog with acceptance criteria, tasks, status and responsible: [GitHub issues](https://github.com/Are0206/PriceWise/issues) and the Project board.

**Sprint 4 — done:**

| ID | Requirement | Status | Sprint | Responsible | Issue |
|---|---|---|---|---|---|
| RF-38 | Get products and prices from API | Done | 4 | Juan Diego | #94 |
| RF-39 | Validate and normalize API data | Done | 4 | Juan Diego | #95 |
| RF-40 | Store and update products and prices API data | Done | 4 | Juan José | #96 |
| RF-41 | List favorite products | Done | 4 | Juan José | #97 |
| RF-42 | Supermarket statistics dashboard | Done | 4 | David | #98 |
| RF-43 | Show supermarket opening hours | Done | 4 | David | #99 |
| RF-44 | Show supermarket addresses in Medellín | Done | 4 | Santiago | #100 |
| RF-45 | Category price analysis for shopping lists | Done | 4 | Santiago | #102 |
| RF-46 | Savings Wrapped across lists | Done (issue pending) | 4 | Juan José | — |

Sprints 1–3: see the tables in [[Deliverable 3|Deliverable-3:-MVP]].

### 7.2. Weekly Meetings

Weeklies 1–15 and the follow-up meetings with the project managers are in [[Weeklies]].

> **TODO (team):** Weekly 16 and David's rows in Weeklies 14–15.

### 7.3. Retrospective (Sprint 4)

> **Draft — the team should confirm or edit these points after the Sprint Review.**

**What should we continue doing?**
- One branch and one PR per requirement, merged into `develop` first and promoted to `main` as a separate step. This sprint `main` and `develop` stayed in sync.
- Automated tests for every new feature; CI now runs them on every push.
- Splitting a large feature into requirements with clear interfaces (RF-38 → RF-39 → RF-40) so several people can work on it in parallel.

**What should we start doing?**
- Asking for external dependencies (the API key) at the start of the sprint; waiting for it delayed RF-38.
- Opening the issue before writing the code, including new ideas such as the Wrapped (RF-46).
- Testing with real users earlier, not only at the end of the sprint.

**What should we stop doing?**
- Copying issue text between requirements without editing it (RF-39's issue had RF-40's description).
- Committing the database together with code changes; data updates should go in their own PR.
- Leaving weekly rows empty and filling them later.

---

## 8. Sprint Review

**Pitch** (one member): problem → PriceWise → what changed in Sprint 4 (real data from the Los Precios API, analytics) → where it can go next.

**Demo by member** (deployed application):

| Member | Requirements |
|---|---|
| Juan Diego Cortés | RF-38 Get products and prices from API, RF-39 Validate and normalize API data |
| Juan José Acevedo Otálvaro | RF-40 Store and update API data (price history), RF-41 List favorite products, RF-46 Wrapped |
| David Santiago Duarte Niño | RF-42 Supermarket statistics dashboard, RF-43 Opening hours |
| Santiago Arellano Lopez | RF-44 Supermarket addresses, RF-45 Category price analysis |
