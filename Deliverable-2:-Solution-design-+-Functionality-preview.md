# Deliverable 2: Solution design + Functionality preview

**Course:** ST0251 — 2026-2
**Project:** PriceWise
**Team members:** Juan Diego Cortés (Scrum Master), Santiago Arellano Lopez, Juan Jose Acevedo Otálvaro, David Santiago Duarte Niño
**Repository:** https://github.com/Are0206/PriceWise

---

## 1. Architecture & Data

### 1.1. Deployment Diagram

![PriceWise deployment diagram](deployment-diagram.png)

No hosting has been provisioned yet, so this reflects the actual dev environment the team runs today: a browser talking over HTTP/TCP-IP to a single local host, where a Python 3.14 runtime runs the Django 6.0.7 application (`core`, `products`, `shopping_lists`) against an embedded SQLite database and serves static/media files from the local filesystem.

### 1.2. Component Diagram

See [Activities](Activities) — "Components Diagram" section.

### 1.3. Data Model

See [Activities](Activities) — "Data Diagram" section. This matches the current `Product` / `Supermarket` / `Price` / `ShoppingList` / `ShoppingListItem` models exactly (verified field by field against the code).

---

## 2. Mockups

*Pending.* Wireframes for the 8 Sprint 2 views (delete list, filter by category, sort by price, filter by price range, share list, favorites, register, log in) are being generated — to be added here once ready.

---

## 3. Repository

- Repository: https://github.com/Are0206/PriceWise
- `requirements.txt` at the repo root lists the libraries required to run the project (Django, Pillow).
- See the repo `README.md` for setup and run instructions (`pip install -r requirements.txt`, `python manage.py migrate`, `python manage.py runserver`).
- Commits from all four team members are on `develop`/`main`, one branch and PR per requirement.

---

## 4. Video

**Link:** *(to be added)*

**Checklist:**
- [ ] All four members appear at some point
- [ ] Length 4:00–5:00 minutes
- [ ] Pitch by one member — team, project name, problem, solution, where we are / where we're going [1:00]
- [ ] Explanation (not reading) of the requirements addressed in this delivery [2:00]
- [ ] Evidence of compliance with the requirements planned for this iteration [2:00]

---

## 5. Project management

- Weekly meetings: see [Weeklies](Weeklies).
- Sprint retrospective: see [Tareas](Tareas).
- Class assignments: see [Tareas](Tareas) and this page.

### Requirements — updated status, sprint, and responsible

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

**Sprint 2 (Should Have) — in progress:**

| ID | Requirement | Status | Sprint | Responsible |
|---|---|---|---|---|
| RF-5 | Delete a shopping list | In progress | 2 | Juan Jose |
| RF-13 | Sort products by price | In progress | 2 | Juan Jose |
| RF-12 | Filter products by category | In progress | 2 | Juan Diego |
| RF-15 | Share shopping lists | Not started (blocked by RF-24/RF-29) | 2 | Juan Diego |
| RF-14 | Filter products by price range | In progress | 2 | Santiago |
| RF-24 | Register account | Not started | 2 | Santiago |
| RF-17 | Mark products as favorites | Not started (blocked by RF-24/RF-29) | 2 | David |
| RF-29 | Log in | Not started | 2 | David |

**Postponed (this sprint):**

| ID | Requirement | Status |
|---|---|---|
| RF-16 | Save shared shopping lists | Postponed — second-order dependent on RF-15 |
| RF-18 | Delete shared shopping lists | Postponed — second-order dependent on RF-15 |

**Not started (Must Have, still pending):**

| ID | Requirement |
|---|---|
| RF-10 | Search for supermarkets by name |
| RF-11 | Recommend the most cost-effective product (substitute product within same category) |
