# Deliverable 3: MVP

**Course:** ST0251 — 2026-2
**Project:** PriceWise
**Team members:** Juan Diego Cortés, Santiago Arellano Lopez (Scrum Master), Juan Jose Acevedo Otálvaro, David Santiago Duarte Niño
**Repository:** https://github.com/Are0206/PriceWise

---

## 1. Architecture & Data

### 1.1. Deployment Diagram

<img width="1024" height="725" alt="PriceWise deployment diagram, Sprint 3" src="https://github.com/user-attachments/assets/b87dcb9a-f78e-4fbc-8fe5-285c13d9390c" />

**Nodes and technologies:**

> TODO: list each node with its technology and version (e.g. client browser; application server with Python 3.12+ / Django 6.0.7 / Pillow 12.3.0; SQLite database; media storage for product images).

**Changes since Deliverable 2:**

> TODO: describe what changed, or state "No changes" if the deployment stayed the same.

### 1.2. Component Diagram

<img width="1512" height="552" alt="PriceWise component diagram, Sprint 3" src="https://github.com/user-attachments/assets/4d18b5fc-4716-4555-acc9-f61bd6342583" />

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

> TODO: confirm against the diagram. From the code: product reviews (RF-30/31) and supermarket reviews (RF-34/35) in `products`; cheapest price (RF-32) and nutritional info (RF-33) in `products`; change password (RF-36) in `accounts`; duplicate shopping lists (RF-37) in `shopping_lists`; supermarket list and detail views; shared header component in `pricewise`.

### 1.3. Data Model

<img width="1024" height="560" alt="PriceWise data model, Sprint 3" src="https://github.com/user-attachments/assets/7e064712-b566-42d2-82de-79197501fd76" />

**Changes since Deliverable 2:**

> TODO: confirm against the diagram. From the code: new `ProductReview` table (user, product, rating 1–5, comment, created_at; unique per user and product); new `SupermarketReview` table (user, supermarket, rating 1–5, comment, created_at; unique per user and supermarket); new `nutritional_info` field on `Product`.

---

## 2. Corporate Image

### Logo

<img width="800" height="242" alt="PriceWise logo" src="https://github.com/user-attachments/assets/06e0cf29-53b8-4ce4-a693-936bf81b1ca2" />

### Slogan

_"Your whole list. The lowest total."_

### Color palette

<img width="1058" height="357" alt="PriceWise color palette" src="https://github.com/user-attachments/assets/adad6083-8c85-43f5-9b9d-e369273f07c5" />

### Main interfaces with the brand applied

> TODO: add screenshots showing the logo, slogan and palette in the product.

**Home / product catalog**

> TODO: screenshot

**Product detail (cheapest price, nutritional info, reviews)**

> TODO: screenshot

**Shopping list detail (cheapest supermarket and savings)**

> TODO: screenshot

**Supermarket detail (reviews)**

> TODO: screenshot

**Log in / Register**

> TODO: screenshot

---

## 3. Repository

- Repository: https://github.com/Are0206/PriceWise
- `requirements.txt` at the repo root lists the libraries required to run the project (Django 6.0.7, Pillow 12.3.0).
- See the repo `README.md` for setup and run instructions (`pip install -r requirements.txt`, `python manage.py migrate`, `python manage.py createsuperuser`, `python manage.py runserver`).
- Commits from all four team members are on `develop`/`main`, one branch and PR per requirement.

---

## 4. Video

**Link:** TODO

**Checklist:**
- [ ] All four members appear at some point
- [ ] Length 4:00–5:00 minutes
- [ ] Pitch by one member — team, project name, problem, solution, where we are / where we're going [1:00]
- [ ] Brief explanation (not reading) of the requirements addressed in this delivery [1:00]
- [ ] Evidence of compliance with the requirements planned for this iteration [2:00]
- [ ] Evidence of the Product Owner's and/or potential users' perceptions [1:00]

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

- Weekly meetings (including follow-ups with the project managers): see [Weeklies](Weeklies).

### 5.3. Retrospective

#### What should we continue doing?

- TODO

#### What should we start doing?

- TODO

#### What should we stop doing?

- TODO

---

## 6. Sprint Review

- **Date:** Tuesday 2026-10-13, 11:15–11:35, room 20-311.
- **Pitch:** TODO (Juan Diego or Juan Jose).
- **Demo:** each member shows requirement → component → relevant code → working demo.

| Member | Requirements |
|---|---|
| Juan Jose | RF-30, RF-31 |
| Juan Diego | RF-34, RF-35 |
| David | RF-32, RF-33 |
| Santiago | RF-36, RF-37 |
