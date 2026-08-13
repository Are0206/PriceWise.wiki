# Deliverable 1: Project Definition and Software Requirements Specification
 
**Course:** ST0251 — 2026-2
**Project:** PriceWise
**Team members:** Juan Diego Cortés (Scrum Master), Santiago Arellano Lopez, Juan Jose Acevedo Otálvaro, David Santiago Duarte Niño
**Repository:** https://github.com/Are0206/PriceWise
 
> This document follows ISO/IEC/IEEE 29148:2011. Requirements are written using the
> semi-structured natural language template defined in class. Each requirement carries a
> MoSCoW priority: **(M)** Must have, **(S)** Should have, **(C)** Could have, **(W)** Won't have.
> The modal verb encodes the priority: *shall* (M), *should* (S), *could* (C), *won't* (W).
 
---
 
## 1. Introduction
 
### 1.1. Product perspective
 
PriceWise is a self-contained web application that lets shoppers compare the price of the same product across several supermarkets and organise those products into shopping lists. It is not a component of a larger system: it operates as an independent product with its own persistence layer, its own user interface, and its own catalogue of products, supermarkets, and prices.
 
The product does, however, depend on external price data. Prices are entered and maintained through the administration interface by an authorised operator, which makes the accuracy of every comparison dependent on how recently that data was updated.
 
**a) System interfaces.** PriceWise runs as a single Django application server backed by a relational database. All modules — product catalogue, price registry, shopping lists, and price analysis — communicate in-process through the application's data layer. No external system integration is required for the current scope.
 
**b) User interfaces.** The product is accessed through a standard web browser. The interface is composed of a home page with a product search bar, a product detail page, a price comparison page, a slide-out shopping list panel, and shopping list creation, editing, and detail pages. All interaction is performed through HTML forms and hyperlinks.
 
**c) Hardware interfaces.** PriceWise requires no specialised hardware. It runs on any machine capable of executing a Python runtime, and is consumed on any device with a modern web browser.
 
**d) Software interfaces.** The product is built on the Django web framework and uses a relational database engine for persistence. Product images are stored on the server file system and served as static media.
 
**e) Communications interfaces.** All communication between the browser and the server uses the HTTP protocol over TCP/IP.
 
**f) Memory.** No specific memory constraints apply beyond the ordinary requirements of the Django framework and the database engine.
 
**g) Operations.** The product supports two operation modes: an end-user mode for browsing, comparing, and managing shopping lists, and an administrative mode for maintaining the catalogue of products, supermarkets, and prices.
 
**h) Site adaptation requirements.** Prices are expressed in a single currency and supermarkets are assumed to belong to a single geographic market. Deploying the product for a different market requires loading a different catalogue, not modifying the software.
 
### 1.2. Product functions
 
PriceWise provides the following groups of functions:
 
- **Product discovery.** Search products by name or by supermarket, filter them by category or price range, sort them by price, and inspect the details and image of any product.
- **Price comparison.** For a selected product, display the price offered by every available supermarket, and identify the most cost-effective option.
- **Shopping list management.** Create, edit, duplicate, and delete shopping lists, and share them with other users.
- **Purchase analysis.** For a completed shopping list, calculate the total cost at each supermarket, recommend the most cost-effective supermarket, and report the estimated saving compared to the most expensive alternative.
- **Supermarket information.** Search supermarkets by name and consult their location and opening hours.
- **User accounts and community.** Register, authenticate, mark products as favourites, and submit reviews of products and supermarkets.
### 1.3. User characteristics
 
| User group | Description | Relevant characteristics |
|---|---|---|
| **Shopper** | The primary user. Any person who plans grocery purchases and wants to reduce their cost. | No technical expertise assumed. Basic web literacy: able to use a search bar, fill a form, and follow links. Wide range of ages and educational levels. May access the product on a mobile device. |
| **Registered user** | A shopper with an account. Gains access to favourites, reviews, and shared shopping lists. | Same profile as the shopper, plus willingness to manage credentials. |
| **Catalogue administrator** | Maintains the products, supermarkets, and prices that the system compares. | Familiar with the administration interface and with the structure of the catalogue. Responsible for the accuracy and freshness of price data. |
 
Because the shopper group is broad and assumes no technical background, the interface must remain readable, use plain vocabulary, and avoid requiring the user to understand how prices are stored or compared.
 
### 1.4. Limitations
 
**a) Regulatory policies.** Price information displayed by the product is indicative and does not constitute a commercial offer. The product must not represent its comparisons as binding prices from any supermarket.
 
**b) Hardware limitations.** None. The product imposes no signal timing or device-specific constraints.
 
**c) Interfaces to other applications.** The product does not obtain prices automatically from supermarket systems. All price data enters through the administration interface, which limits how current the comparisons can be.
 
**d) Parallel operation.** The product must support several shoppers browsing and editing their own shopping lists concurrently without interference.
 
**e) Audit functions.** Each price record retains the timestamp of its last update, and each shopping list retains its creation and last-modification timestamps.
 
**f) Control functions.** Only an authenticated administrator may create or modify products, supermarkets, and prices.
 
**g) Signal handshake protocols.** Not applicable.
 
**h) Quality requirements.** A price comparison must reflect the data stored at the moment of the request; the product must not display cached results that contradict the stored catalogue.
 
**i) Criticality of the application.** The product supports a purchasing decision but does not perform transactions. A failure causes inconvenience, not financial loss.
 
**j) Safety and security considerations.** Shopping lists are user data and must not be readable or modifiable by users other than their owner or the users they were shared with. Form submissions must be protected against cross-site request forgery.
 
**k) Physical/mental considerations.** The interface must remain usable by shoppers consulting the product inside a store on a mobile device, where attention is divided and screen space is limited.
 
### 1.5. Product vision board
 
![PriceWise vision board](https://github.com/user-attachments/assets/4794dda0-678a-4211-84d9-6d3440f027f8)
 
---
 
## 2. Specific requirements
 
### 2.1. Functions
 
#### Must have
 
| ID | Requirement | Priority |
|---|---|---|
| **RF-1** | The PriceWise system shall provide users with the ability to create a shopping list within 2 seconds. | M |
| **RF-2** | If a shopping list is completed then the PriceWise system shall recommend the most cost-effective supermarket for the complete list within 2 seconds. | M |
| **RF-3** | If a shopping list is completed then the PriceWise system shall calculate the estimated savings compared to the most expensive supermarket within 3 seconds. | M |
| **RF-4** | The PriceWise system shall provide users with the ability to edit a shopping list and apply changes within 2 seconds. | M |
| **RF-6** | The PriceWise system shall provide users with the ability to search for products by name within 2 seconds. | M |
| **RF-7** | The PriceWise system shall provide users with the ability to search for products by supermarket within 2 seconds. | M |
| **RF-8** | If a user selects a product then the PriceWise system shall compare the product prices across available supermarkets within 3 seconds. | M |
| **RF-9** | If a user selects a product then the PriceWise system shall display the product details within 2 seconds. | M |
| **RF-10** | The PriceWise system shall provide users with the ability to search for supermarkets by name within 2 seconds. | M |
| **RF-11** | If a shopping list is completed then the PriceWise system shall identify, for each product in the list, the supermarket that offers it at the lowest unit price within 3 seconds. | M |
 
> **Scope of RF-2 and RF-11.** These two requirements answer different questions and are not duplicates. RF-2 optimises the **complete basket**: it returns the single supermarket where buying every product on the list costs the least in total. RF-11 optimises **each product individually**: it returns, per product, the supermarket offering the lowest unit price, which may be a different store for each item. RF-2 supports a single-trip purchase; RF-11 supports a user willing to split the purchase across stores.
 
#### Should have
 
| ID | Requirement | Priority |
|---|---|---|
| **RF-5** | The PriceWise system should provide users with the ability to delete a shopping list within 2 seconds. | S |
| **RF-12** | The PriceWise system should provide users with the ability to filter products by category within 2 seconds. | S |
| **RF-13** | The PriceWise system should provide users with the ability to sort products by price in ascending or descending order within 2 seconds. | S |
| **RF-14** | The PriceWise system should provide users with the ability to filter products by a price range within 2 seconds. | S |
| **RF-15** | The PriceWise system should provide users with the ability to share shopping lists with other users within 3 seconds. | S |
| **RF-16** | The PriceWise system should provide users with the ability to save other users' shopping lists within 2 seconds. | S |
| **RF-17** | The PriceWise system should provide users with the ability to mark products as favorites within 1 second. | S |
| **RF-18** | The PriceWise system should provide users with the ability to delete shopping lists that were shared with them within 2 seconds. | S |
| **RF-19** | If a shopping list is completed then the PriceWise system should calculate the total cost for each supermarket within 3 seconds. | S |
| **RF-20** | The PriceWise system should display the supermarkets location within 2 seconds. | S |
| **RF-21** | The PriceWise system should provide users with the ability to duplicate a shopping list within 2 seconds. | S |
| **RF-23** | The PriceWise system should display an image of the products within 2 seconds. | S |
 
#### Could have
 
| ID | Requirement | Priority |
|---|---|---|
| **RF-22** | The PriceWise system could display the opening hours of each supermarket within 2 seconds. | C |
| **RF-24** | The PriceWise system could provide users with the ability to register an account within 30 seconds. | C |
| **RF-25** | If a product is on sale then the PriceWise system could notify users within 1 minute. | C |
| **RF-26** | If nutritional information is available then the PriceWise system could display the nutritional information within 2 seconds. | C |
| **RF-27** | The PriceWise system could provide users with the ability to submit product reviews within 3 seconds. | C |
| **RF-28** | The PriceWise system could provide users with the ability to submit supermarket reviews within 3 seconds. | C |
| **RF-29** | The PriceWise system could provide users with the ability to log in using their registered account credentials within 2 seconds. | C |
| **RF-30** | The PriceWise system could provide users with the ability to log out of their account within 1 second. | C |
| **RF-31** | The PriceWise system could provide users with the ability to change their account password within 3 seconds. | C |
| **RF-32** | The PriceWise system could provide users with the ability to delete their product reviews within 2 seconds. | C |
| **RF-33** | The PriceWise system could provide users with the ability to delete their supermarket reviews within 2 seconds. | C |
| **RF-34** | The PriceWise system could provide users with the ability to filter supermarkets by proximity within 2 seconds. | C |
 
#### Won't have
 
These statements document the boundaries of the product scope. They are recorded as exclusions, not as capabilities to be implemented or verified.
 
| ID | Requirement | Priority |
|---|---|---|
| **RF-35** | The PriceWise system won't provide users with the ability to create a shopping cart under any circumstance. | W |
| **RF-36** | The PriceWise system won't provide users with the ability to add other users as friends under any circumstance. | W |
| **RF-37** | The PriceWise system won't allow users to purchase products directly through the application under any circumstance. | W |
 
### 2.2. Usability requirements
 
| ID | Requirement |
|---|---|
| **RU-1** | The PriceWise system shall provide first-time users with the ability to create a shopping list containing three products within five interactions, without consulting external documentation. |
| **RU-2** | If a comparison result is displayed then the PriceWise system shall provide users with the ability to identify the most cost-effective supermarket within one interaction, by presenting it as the first item of the result. |
| **RU-3** | If a submitted form contains invalid data then the PriceWise system shall provide users with the ability to identify the field that must be corrected within 2 seconds, through an explanatory message in natural language. |
| **RU-4** | The PriceWise system shall provide at least 90% of first-time users with the ability to locate the product search function within 30 seconds of loading the home page. |
| **RU-5** | The PriceWise system shall provide users with the ability to read every page on screens of at least 360 pixels in width, within zero horizontal scrolling actions. |
| **RU-6** | The PriceWise system shall provide users with the ability to reach the shopping list panel from any page within two interactions. |
| **RU-7** | If a search or a listing returns an empty set then the PriceWise system shall provide users with the ability to recognise that no results were found within 2 seconds, through an explicit message. |
| **RU-8** | The PriceWise system shall provide users with the ability to interpret every monetary amount within one consistent currency format throughout the interface. |
 
### 2.3. Logical database requirements
 
| ID | Requirement |
|---|---|
| **RD-1** | The PriceWise system shall provide administrators with the ability to persist the name, description, and image of each product for the entire lifetime of the product record. |
| **RD-2** | The PriceWise system shall provide administrators with the ability to persist the name of each supermarket within a single, system-wide unique value. |
| **RD-3** | The PriceWise system shall provide administrators with the ability to persist the product, supermarket, monetary amount, and last-update timestamp of each price within a single price record. |
| **RD-4** | The PriceWise system shall provide administrators with the ability to persist at most one price record for each combination of product and supermarket. |
| **RD-5** | The PriceWise system shall provide users with the ability to persist the name, creation timestamp, and last-modification timestamp of each shopping list for the entire lifetime of the list. |
| **RD-6** | The PriceWise system shall provide users with the ability to persist the requested quantity of each product within its shopping list entry. |
| **RD-7** | The PriceWise system shall provide users with the ability to persist at most one entry for each combination of shopping list and product. |
| **RD-8** | If a shopping list is deleted then the PriceWise system shall remove every item belonging to that list within the same transaction. |
 
> **Note on RD-8.** RD-8 describes a referential integrity constraint enforced automatically by the system, not a capability exercised by an actor. It is therefore stated with a conditional clause and a system action rather than with the "provide the ability to" construct, which the requirement template reserves for user- and administrator-facing capabilities.
 
**Types of information used by various functions.** Product data supports search, filtering, sorting, and product detail (RF-6, RF-7, RF-9, RF-12, RF-13, RF-14, RF-23). Price data supports all comparison and recommendation functions (RF-2, RF-3, RF-8, RF-11, RF-19). Shopping list data supports list management and purchase analysis (RF-1, RF-4, RF-5, RF-21). Supermarket data supports supermarket search and location display (RF-10, RF-20, RF-22).
 
**Frequency of use.** Product and price data are read on almost every request and written only during catalogue administration. Shopping list data is written whenever a user creates or edits a list, and read whenever a list is displayed or analysed.
 
**Accessing capabilities.** Shoppers read product, supermarket, and price data, and read and write their own shopping lists. Administrators read and write product, supermarket, and price data.
 
**Data entities and their relationships.** A `Supermarket` offers many `Price` records; a `Product` has many `Price` records; the pair (`Product`, `Supermarket`) is unique within `Price`. A `ShoppingList` contains many `Product` entries through the associative entity `ShoppingListItem`, which carries the quantity as its own attribute. The pair (`ShoppingList`, `Product`) is unique within `ShoppingListItem`.
 
**Integrity constraints.** Supermarket names are unique. A product may not appear twice in the same shopping list, nor may a product have two prices at the same supermarket. A product referenced by a shopping list may not be deleted. Deleting a shopping list deletes its items.
 
**Data retention requirements.** Price records are overwritten when updated; no historical price series is retained in the current scope. Shopping lists persist until explicitly deleted by their owner.
 
---

## 3. Video
 
**Link:** *(add the video URL here)*