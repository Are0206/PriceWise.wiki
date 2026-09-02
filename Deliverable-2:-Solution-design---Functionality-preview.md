# Deliverable 2: Solution design + Functionality preview

**Course:** ST0251 — 2026-2
**Project:** PriceWise
**Team members:** Juan Diego Cortés, Santiago Arellano Lopez, Juan Jose Acevedo Otálvaro, David Santiago Duarte Niño (Scrum Master)
**Repository:** https://github.com/Are0206/PriceWise

---

## 1. Architecture & Data

### 1.1. Deployment Diagram

![PriceWise deployment diagram] <img width="1024" height="725" alt="Deployment diagram" src="https://github.com/user-attachments/assets/fb016c7a-97b5-4f07-8d44-1393d0ad9cdd" />


### 1.2. Component Diagram

![PriceWise component diagram] <img width="1229" height="559" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/9b5a44ac-6041-494f-a4fc-d610168a94c0" />


### 1.3. Data Model

![PriceWise data model](data-model.png)

---

## 2. Mockups

Wireframes (desktop) for the 8 Sprint 2 views:

**RF-5 · Delete shopping list** — full list table + confirmation modal
![RF-5 delete shopping list](mockup-1a-delete-list.png)

**RF-12 · Filter products by category** — main view with sticky sidebar (categories, sort, price range) + 4-column grid with favorites
![RF-12 main view with sidebar](mockup-1b-main-sidebar.png)

**RF-13 · Sort by price** / **RF-14 · Filter by price range** — detail of both controls (live in the sidebar above)
![RF-13 and RF-14 sort and range controls](mockup-1c-1d-sort-range.png)

**RF-15 · Share shopping list** — link/user tabs modal over the list detail
![RF-15 share shopping list](mockup-1e-share-list.png)

**RF-17 · Mark products as favorites** — product detail at desktop scale, with favorite toggle and per-supermarket prices
![RF-17 product detail with favorite](mockup-1f-product-favorite.png)

**RF-24 · Register account** — centered, generous whitespace
![RF-24 register account](mockup-1g-register.png)

**RF-29 · Log in** — with inline error state
![RF-29 log in](mockup-1h-login.png)
- **h** — Log in, with inline error state

---

## 3. Repository

- Repository: https://github.com/Are0206/PriceWise
- `requirements.txt` at the repo root lists the libraries required to run the project (Django, Pillow).
- See the repo `README.md` for setup and run instructions (`pip install -r requirements.txt`, `python manage.py migrate`, `python manage.py runserver`).
- Commits from all four team members are on `develop`/`main`, one branch and PR per requirement.

---

## 4. Video

**Link:** https://youtu.be/DwjiXHTqbk8

**Checklist:**
- [x] All four members appear at some point
- [x] Length 4:00–5:00 minutes
- [x] Pitch by one member — team, project name, problem, solution, where we are / where we're going [1:00]
- [x] Explanation (not reading) of the requirements addressed in this delivery [2:00]
- [x] Evidence of compliance with the requirements planned for this iteration [2:00]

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
| RF-12 | Filter products by category | Done | 2 | Juan Diego |
| RF-15 | Share shopping lists | Not started (blocked by RF-29) | 2 | Juan Diego |
| RF-14 | Filter products by price range | Done | 2 | Santiago |
| RF-24 | Register account | Done | 2 | Santiago |
| RF-17 | Mark products as favorites | Not started (blocked by RF-29) | 2 | David |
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
