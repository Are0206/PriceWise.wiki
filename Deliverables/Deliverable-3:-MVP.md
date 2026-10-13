# Deliverable 3: MVP

**Course:** ST0251 — 2026-2
**Project:** PriceWise
**Team members:** Juan Diego Cortés, Santiago Arellano Lopez (Scrum Master), Juan Jose Acevedo Otálvaro, David Santiago Duarte Niño
**Repository:** https://github.com/Are0206/PriceWise

---

## 1. Architecture & Data

### 1.1. Deployment Diagram
<img width="1024" height="725" alt="deployment-diagram" src="https://github.com/user-attachments/assets/bff2a51e-9cad-4532-8c64-2a73da0accde" />

**Changes since Deliverable 2:**

Added SupermaketReview and ProductReview models.

### 1.2. Component Diagram
<img width="100%" alt="diagrama_componentes_github_wiki" src="https://github.com/user-attachments/assets/82ddde99-9598-46a0-8264-065a6783e846" />


**Architecture overview:**

PriceWise is a Django monolith organized in the MVT pattern (Model–View–Template). Each feature area is a Django app with its own models, views, URLs, and templates; business logic that is not tied to a request lives in each app's `services.py`. The `pricewise` project package holds the settings, the root URL configuration, and the shared base template and header.

**Modules:**

| Module | Responsibility | Depends on |
|---|---|---|
| `pricewise` (project) | Settings, root URLs, shared `base.html` and header component | All apps |
| `products` | Catalog: products, categories, supermarkets, prices. Search, filters and sorting (`services.py`), product detail, price comparison, cheapest price, nutritional info, favorites, product reviews, supermarket reviews | Django auth (`User`) |
| `shopping_lists` | Create, edit, delete, share and duplicate shopping lists. Per-supermarket cost breakdown, cheapest supermarket recommendation and estimated savings (`services.py`) | `products` |
| `accounts` | Register, log in, log out, change password | Django auth |
| Django admin | Catalog management (supermarkets, categories, products, prices, reviews) | `products`, `shopping_lists` |

**Changes since Deliverable 2:**

New interfaces added in Sprint 3:

- **Products:** RF-30 Review products, RF-31 Delete product reviews, RF-32 View the cheapest product price, RF-33 View nutritional info, RF-34 Review supermarkets, RF-35 Delete supermarket reviews. Reviews depend on the logged-in user (RF-29).
- **Accounts:** RF-36 Change password.
- **Shopping_lists:** RF-37 Duplicate shopping lists.

### 1.3. Data Model

<img width="100%" alt="Modelo de datos" src="https://github.com/user-attachments/assets/63c07a13-9711-49b4-9bdc-ec0f0b368c64" />


**Changes since Deliverable 2:**

- New table `ProductReview`: user (FK), product (FK), rating (1–5), comment, created_at. One review per user and product.
- New table `SupermarketReview`: user (FK), supermarket (FK), rating (1–5), comment, created_at. One review per user and supermarket.
- New field `nutritional_info` on `Product` (RF-33).

---

## 2. Corporate Image

### Logo

<img width="800" height="242" alt="PriceWise logo" src="https://github.com/user-attachments/assets/06e0cf29-53b8-4ce4-a693-936bf81b1ca2" />

### Slogan

_"Your whole list. The lowest total."_

### Color palette

<img width="1063" height="580" alt="image" src="https://github.com/user-attachments/assets/175d7f7b-42fe-4169-a388-54628b62d65f" />

### Main interfaces with the brand applied

The interface uses the brand across every screen: the PriceWise wordmark in the header, the dark header bar, the cream background, and the green accent for prices, savings and primary actions.

**Home / product catalog** — category filter, price sorting and price range in the sidebar; product grid with the cheapest price
![Home and product catalog](d3-01-home.png)

**Product detail** — cheapest price and supermarket (RF-32), nutritional info (RF-33), product reviews (RF-30, RF-31)
![Product detail](d3-02-product-detail.png)

**Price comparison** — price of the product at every supermarket (RF-8)
![Price comparison](d3-03-compare-prices.png)

**Shopping list detail** — cheapest supermarket for the whole list and estimated savings (RF-2, RF-3); edit, duplicate (RF-37), share and delete
![Shopping list detail](d3-04-shopping-list.png)

**Supermarkets** — list of supermarkets and supermarket detail with reviews (RF-34, RF-35)
![Supermarkets](d3-05a-supermarkets.png)
![Supermarket detail with reviews](d3-05-supermarket-detail.png)

**Log in / Register / Change password** (RF-29, RF-24, RF-36)
![Log in](d3-06-login.png)
![Register](d3-07-register.png)
![Change password](d3-08-change-password.png)

---

## 3. Repository

- Repository: https://github.com/Are0206/PriceWise
- `requirements.txt` at the repo root lists the libraries required to run the project (Django 6.0.7, Pillow 12.3.0).
- See the repo `README.md` for setup and run instructions (`pip install -r requirements.txt`, `python manage.py migrate`, `python manage.py createsuperuser`, `python manage.py runserver`).
- Commits from all four team members are on `develop`/`main`, one branch and PR per requirement.

---

## 4. Video

**Link:** https://youtu.be/mAL8btxRekg

**Checklist:**
- [ ] All four members appear at some point
- [x] Length 4:00–5:00 minutes
- [x] Pitch by one member — team, project name, problem, solution, where we are / where we're going [1:00]
- [x] Brief explanation (not reading) of the requirements addressed in this delivery [1:00]
- [x] Evidence of compliance with the requirements planned for this iteration [2:00]
- [x] Evidence of the Product Owner's and/or potential users' perceptions [1:00]

---

## 5. Project management

### 5.1. Backlog

Backlog with acceptance criteria, tasks, status and responsible: see the GitHub issues and Project board.

**Sprint 3 — done:**

| ID | Requirement | Status | Sprint | Responsible | Issue |
|---|---|---|---|---|---|
| RF-30 | Review products | Done | 3 | Juan Jose | #60 |
| RF-31 | Delete product reviews | Done | 3 | Juan Jose | #61 |
| RF-32 | View the cheapest product price | Done | 3 | David | #62 |
| RF-33 | View nutritional info | Done | 3 | David | #63 |
| RF-34 | Review supermarkets | Done | 3 | Juan Diego | #64 |
| RF-35 | Delete supermarket reviews | Done | 3 | Juan Diego | #65 |
| RF-36 | Change password | Done | 3 | Santiago | #66 |
| RF-37 | Duplicate shopping lists | Done | 3 | Santiago | #67 |

**Sprint 2 (Should Have) — done:**

| ID | Requirement | Status | Sprint | Responsible |
|---|---|---|---|---|
| RF-5 | Delete a shopping list | Done | 2 | Juan Jose |
| RF-13 | Sort products by price | Done | 2 | Juan Jose |
| RF-12 | Filter products by category | Done | 2 | Juan Diego |
| RF-15 | Share shopping lists | Done | 2 | Juan Diego |
| RF-14 | Filter products by price range | Done | 2 | Santiago |
| RF-24 | Register account | Done | 2 | Santiago |
| RF-17 | Mark products as favorites | Done | 2 | David |
| RF-29 | Log in | Done | 2 | David |

**Sprint 1 (Must Have) — done:**

| ID | Requirement | Status | Sprint | Responsible |
|---|---|---|---|---|
| RF-1 | Create a shopping list | Done | 1 | Santiago |
| RF-2 | Recommend the most cost-effective supermarket | Done | 1 | Juan Diego |
| RF-3 | Calculate the estimated savings | Done | 1 | Juan Diego |
| RF-4 | Edit a shopping list | Done | 1 | Santiago |
| RF-6 | Search for products by name | Done | 1 | David |
| RF-7 | Search for products by supermarket | Done | 1 | David |
| RF-8 | Compare product prices | Done | 1 | Juan Jose |
| RF-9 | Display the product details | Done | 1 | Juan Jose |

**Not planned:**

| ID | Requirement | Reason |
|---|---|---|
| RF-10 | Search for supermarkets by name | TODO |
| RF-11 | Recommend the most cost-effective product (substitute within same category) | TODO |
| RF-16 | Save shared shopping lists | Depends on RF-15 sharing between users |
| RF-18 | Delete shared shopping lists | Depends on RF-15 sharing between users |

### 5.2. Weekly meetings

- Weekly meetings (Weekly 9 to 13 cover Sprint 3): see [Weeklies](Weeklies).
- Meetings with the project managers: recurring Tuesday weekly in Teams; evidence at the end of [Weeklies](Weeklies).

![Weekly meetings with the project managers scheduled in Teams](weekly-pm-meetings.png)

### 5.3. Retrospective

#### What should we continue doing?

- One branch and one pull request per requirement, merged into `develop`.
- Writing tests together with the feature (product reviews came with their own tests).
- Splitting the sprint evenly: two requirements per member.

#### What should we start doing?

- Running the tests before merging: twice this sprint `develop` ended up with failing tests after a rename (`Review` → `ProductReview`) and after translating texts.
- Telling the team before adding or renaming models, to avoid migration conflicts like the one we had to merge on 2026-10-10.
- Keeping sample data (products, prices, supermarkets) in the repository so everyone can run the app with data.

#### What should we stop doing?

- Leaving the deliverable, the diagrams and the weeklies for the last day.
- Mixing English and Spanish in the interface.
- Letting `main` fall behind `develop` until the end of the sprint.

---

## 6. Sprint Review

**Date:** Tuesday 2026-10-13, 11:15–11:35, room 20-311.

| Part | Time | Who |
|---|---|---|
| Pitch | 1:30 | TODO: Juan Diego or Juan Jose (the two who have not pitched yet) |
| Component diagram, highlighting the Sprint 3 components | 3:00 | TODO |
| Demo: requirement → component → relevant code → working demo | 13:30 | Everyone, ~3:20 each |
| Questions | 2:00 | Everyone |

### Pitch (1:30)

_Successor of the Sprint 1 pitch in [[Tareas]]: same hook and problem, now told from what PriceWise already does. Spoken in Spanish._

> Hace dos meses les preguntamos: ¿a quién no le ha pasado que compra un producto en un supermercado y días después lo encuentra igual, en otro lugar, mucho más barato? El problema sigue siendo el mismo: los precios están dispersos, cada supermercado tiene su propia página, y nadie compara una lista de compras completa a mano. Por eso terminamos pagando más de lo necesario.
>
> Somos Juan Diego Cortés, Santiago Arellano, nuestro Scrum Master en este sprint, Juan José Acevedo y David Duarte, y esto es **PriceWise**: _"Your whole list. The lowest total."_
>
> Hoy PriceWise ya no es una idea, es un producto que funciona. Buscas productos por nombre o supermercado, los filtras por categoría y rango de precio, armas tu lista, y PriceWise te dice en qué supermercado te sale más barata toda la compra y cuánto te ahorras frente al más caro.
>
> En este sprint dimos el paso de comparar a decidir con confianza. Ahora ves el precio más barato de cada producto apenas lo abres, su información nutricional, y lo que otros compradores opinan de los productos y de los supermercados, porque el precio no es lo único que importa. Además, puedes duplicar una lista para no armarla desde cero cada semana, cambiar tu contraseña, y PriceWise ya tiene su propia identidad de marca.
>
> Lo que sigue: en el último sprint vamos a desplegar PriceWise para que cualquiera pueda usarlo desde su celular, en la misma tienda, antes de pagar.

### Demo guide

Suggested order follows the user journey: find a product → judge it → judge the store → reuse a list → manage the account.

| Order | Member | Requirement | Component | Code | Demo steps |
|---|---|---|---|---|---|
| 1 | David | RF-32 View the cheapest product price | `products` | `Product.get_cheapest_price()` in `products/models.py`; `view_product_details` and `index` in `products/views.py` | Home: cheapest price on each card → open a product: cheapest price and supermarket |
| 1 | David | RF-33 View nutritional info | `products` | `Product.nutritional_info` in `products/models.py`; `product_detail.html` | Same product page: nutritional info section |
| 2 | Juan Jose | RF-30 Review products | `products` + Django auth | `ProductReview` in `products/models.py`; `submit_review` in `products/views.py` | Logged out: "Log in to leave a review" → log in → rate and comment → submit again to show it updates instead of duplicating |
| 2 | Juan Jose | RF-31 Delete product reviews | `products` + Django auth | `delete_review` in `products/views.py` (only the author's own review) | Delete my review → it disappears; other users' reviews stay |
| 3 | Juan Diego | RF-34 Review supermarkets | `products` | `SupermarketReview` in `products/models.py`; `submit_supermarket_review` in `products/views.py` | Supermarkets → open one → rate and comment |
| 3 | Juan Diego | RF-35 Delete supermarket reviews | `products` | `delete_supermarket_review` in `products/views.py` | Delete my supermarket review |
| 4 | Santiago | RF-37 Duplicate shopping lists | `shopping_lists` | `duplicate_shopping_lists` in `shopping_lists/views.py` | Open a list → Duplicate → new "(copy)" list with the same items and the same cheapest supermarket |
| 4 | Santiago | RF-36 Change password | `accounts` | `change_password` in `accounts/views.py` | Change password → stays logged in → log out and log in with the new password |

**Before the review:** load the database with products, prices in at least two supermarkets, a couple of users with reviews, and one shopping list, so every step above has data to show.
