# PriceWise

_"Your whole list. The lowest total."_

PriceWise is a web application that tells you at which supermarket your whole shopping list comes out cheapest. You search products, build a list, and PriceWise adds up the cost of that list at every supermarket, recommends the cheapest one, and shows how much you save compared to the most expensive option.

It is the course project of team #5 in ST0251 Integrative Project 1 (2026-2) at Universidad EAFIT.

## The problem

Most people have bought a product at one supermarket and later found the same product somewhere else for much less. Price information is scattered: every supermarket has its own website or app, so comparing means checking each one by hand. Comparing a single product is tedious; comparing a full shopping list across several supermarkets is something almost nobody does, so shoppers end up paying more than they need to.

## Who it is for

- **Shoppers:** anyone who plans grocery purchases and wants to spend less. No technical knowledge is assumed, and the interface should work on a phone inside a store.
- **Registered users:** shoppers with an account, who can also save favorites, review products and supermarkets, and manage their password.
- **Catalog administrators:** keep the products, supermarkets and prices up to date through the Django admin panel.

The full user profiles, scope and limitations are in [[Deliverable 1|Deliverable-1:-Project-Definition-and-Software-Requirements-Specification]].

## What it covers

- **Product discovery:** search by name or supermarket, filter by category or price range, sort by price, and view product details, nutritional info and the cheapest available price.
- **Price comparison:** see the price of a product at every supermarket, cheapest first.
- **Shopping lists:** create, edit, duplicate, share and delete lists.
- **Purchase analysis:** total cost of a list per supermarket, the recommended supermarket, and the estimated savings.
- **Accounts and community:** register, log in, change password, mark favorites, and review products and supermarkets.

What it does not do: prices are not collected automatically from the supermarkets, there is no cart or in-app purchase, and comparisons are indicative, not binding offers.

Every requirement was written with the ISO/IEC/IEEE 29148 template and prioritized with MoSCoW; the prioritization, the Vision Board and the requirement template are in [[Activities]]. The specification itself is in [[Deliverable 1|Deliverable-1:-Project-Definition-and-Software-Requirements-Specification]], and the backlog with status, acceptance criteria and owners lives in the repository's [GitHub issues](https://github.com/Are0206/PriceWise/issues).

## Why

The value is in the whole list, not in a single product. A shopper does one trip, so the useful question is "where do I buy all of this for less?", and that is the question PriceWise answers. When no supermarket carries every item, it still shows each supermarket's partial total and what it is missing.

## How it is built

PriceWise is a Django 6 monolith (Python, SQLite) organized in apps: `products`, `shopping_lists` and `accounts`. The architecture, component and data diagrams and the mockups are in [[Deliverable 2|Deliverable-2:-Solution-design---Functionality-preview]]. Setup and run instructions are in the repository [README](https://github.com/Are0206/PriceWise#readme).

## Where we are

| Sprint | Focus | Deliverable |
|---|---|---|
| 1 | MVP: lists, search, comparison, cheapest supermarket, savings | [[Deliverable 1|Deliverable-1:-Project-Definition-and-Software-Requirements-Specification]] |
| 2 | Filters, sorting, sharing, favorites, register and log in | [[Deliverable 2|Deliverable-2:-Solution-design---Functionality-preview]] |
| 3 | Reviews, cheapest price, nutritional info, change password, duplicate lists, brand identity | [[Deliverable 3|Deliverable-3:-MVP]] |
| 4 | Los Precios API data, price history, analytics, favorites list, Wrapped | [[Deliverable 4|Deliverable-4:-PMV---Documentation]] |

We work in Scrum, with a rotating Scrum Master each sprint. Our weekly meetings, including the follow-ups with the project managers, are recorded in [[Weeklies]]; the retrospectives and the pitch draft are in [[Tareas]]; class activities such as the brand identity and the UX evaluation are in [[Activities]].

## Team

- Juan Diego Cortés
- Santiago Arellano Lopez
- Juan Jose Acevedo Otálvaro
- David Santiago Duarte Niño

Repository: https://github.com/Are0206/PriceWise
