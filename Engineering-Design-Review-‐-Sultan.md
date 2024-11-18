## Introduction

It’s very common for students to share the brunt of purchasing household items. However, this often devolves into a series of IOUs and vague agreements that leave some students feeling like they are paying a greater share than their housemates. Trying to keep track of who owes what adds tasks to students’ already extensive workloads. So, to alleviate that weight from them, we propose utilising our currently existing hardware to provide a solution with a convenient way for students to place their orders in a way that is both fair and effortless for our users.

This service would extend the SSH Console Table’s ability to split the cost of orders by giving more customizability of how to divide them. This gives households with differing usage habits regarding things like dietary restrictions a granular way to decide the fairest way to divide the cost of goods. Through the SSH Smart Hub, we can now allow our users to connect to their Console Tables with the SSH App. When doing so, the user may now add items to their cart, and select which tenants are paying for said item. Users may also view the orders they have pending, and users who are paying for given items may remove those items from the cart. Finally, once an order is ready to be placed, a tenant may place the order, splitting the cost of each item and the delivery fee across their respective parties. By implementing the new SSH Smart Hub - First Class, this added service could generate more interest in the Smart Hub, bolstering our sales.

---

## Goals and Non-Goals

- **Goal:** Provide students with an easy way to fairly divide grocery spending between themselves  
- **Goal:** Increase the chance that students will purchase from our partnered supermarkets  
- **Non-Goal:** Provide specials, deals, or discounts for students purchasing with this method  
- **Non-Goal:** Advertise particular products to change students’ spending habits  

---

## Design Overview

### Database Design

| Table            | Relevant Fields                                    | Relevancies                                                                                                             |
|-------------------|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| **order**        | `order_id`, `store_id`, `items_ordered`, `users_involved` | Stores the shared orders. Links store, items, and users involved to divide spare pennies and delivery fees.             |
| **item_order**   | `item_id`, `price`, `quantity`, `added_user`, `paying_users` | Details of items in an order. `added_user` tracks who added the item, and `paying_users` aids in calculating fees.      |
| **users**        | `user_id`, `user_name`                             | Stores simple user information to display when students are viewing their orders.                                       |

---

### Creating and Viewing Orders

Through the SSH App, users can connect to their Console Tables to begin the order creation process. Each order begins by selecting a store and adding an item to the cart. A new record is created in the `orders` table with the relevant `store_id`.

When adding an item, users can specify which tenants are paying for the item. This selection populates the `paying_users` field, and updates the `users_involved` field if necessary. Users can remove items from the cart if they are in the `paying_users` field for that item.

Orders are viewable via the app, displaying pending items, total amounts, and individual contributions. Calculations for amounts owed are detailed below.

---

### Calculating Costs

To calculate costs, the following formula is used:  
\[
\text{User Tab} += \lfloor 100 \times \dfrac{\text{Price} \times \text{Quantity}}{\text{Number of Payers}} \rfloor / 100
\]

For spare pennies, the formula is:  
\[
E_P = (\text{Price} \times \text{Quantity}) - (\text{User Tab} \times \text{Number of Payers})
\]

Extra pennies are randomly distributed among payers. A similar approach applies to delivery fees, using `users_involved` instead of payers.

---

## Handling Price Changes

If a store changes the price of an item, users are alerted the next time they check their cart. The app queries the store's API to compare prices and display warnings if discrepancies exist. Quantity discrepancies are handled similarly.

---

## Alternatives

### Sending Live Alerts  
**Pro:** Keeps users informed about price changes.  
**Con:** Expensive and results in many unnecessary API requests.  

### Checking Price Changes Daily  
**Pro:** Reduces API calls.  
**Con:** Larger delay in notifying users of price changes.

### Distributing Spare Pennies on a Rotating Schedule  
**Pro:** Adds structure to penny allocation.  
**Con:** Increased complexity for minimal benefit.

---

## Milestones

1. Construct the database schema and establish cloud connectivity.
2. Implement API calls to retrieve store items and prices.
3. Develop price splitting logic and test with datasets.
4. Design responsive UI for app pages.
5. (Optional) Implement trend tracking for the Product team.

---

## Dependencies

- **Database Team:** Create new tables.  
- **UI Team:** Design responsive order and checkout pages.  
- **Legal Team:** Ensure compliance with data privacy laws.  
- **Cloud Infrastructure Team:** Monitor and adjust for service load.  
- **User Experience Team:** Design onboarding tutorial.

---

## Cost

Minimal increase in cloud storage costs. Additional infrastructure may be required if API calls significantly increase the load.

---

## Privacy and Security Concerns

Sensitive payment data is handled by payment-processing software. User spending data collection requires explicit consent and legal compliance, especially post-Brexit.

---

## Risks and Mitigations

| Risks                                     | Mitigations                                                                                          |
|------------------------------------------|------------------------------------------------------------------------------------------------------|
| Low student adoption                     | Add in-app banners and interactive tutorials.                                                       |
| Partnered supermarket ends service       | Upload patches to remove orders tied to the supermarket.                                            |
| Out-of-stock or undelivered items        | Review liability to avoid responsibility for partner failures.                                      |
| Uneven distribution of spare pennies     | Remain transparent about calculation methods.                                                       |
| Premature order placement                | Add warnings for orders with insufficient `users_involved`.                                         |

---

## Supporting Material

1. Splitwise. "[Add setting or advanced feature to decide who bears the burden of uneven divisions.](https://feedback.splitwise.com/forums/162446-general/suggestions/17887792-add-setting-or-advanced-feature-to-decide-who-bear)"  
2. DLA Piper. "[UK: Understanding the full impact of Brexit on UK: EU data flows.](https://web.archive.org/web/20200220164635/https://blogs.dlapiper.com/privacymatters/uk-gdpr-brexit-flowchart/)"  

---
