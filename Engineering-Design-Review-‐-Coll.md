## Introduction

Many students, in order to save time, will make the decision to order groceries to their home from supermarkets instead of going out and buying them, with ¾ of all of the UK doing some form of online grocery shopping. Often many students in one home will place orders together to save on the delivery fee. However, this can become an issue as this requires one person to order for everyone with that one student having to ask everyone what they want, ordering it, working out how much each person owes and then possibly having to spend time and effort getting others to pay them back for the order. This can be especially problematic if there is a lack of trust between members of the household. These issues commonly lead to students shopping individually, costing them more.

We propose to build a new Grocery Delivering Ordering System within the SSH App and SSH console table with the aim to allow students to order groceries online together without all the problems listed above. With our new partnership with several supermarkets, we now have access to the price data and can display this to our customers who can then each add items to a collective order through either the SSH App or the SSH Console table allowing each person to do it individually. This would then allow everyone to see who has ordered what and how much each item costs and how much each individual is paying. This order can then be confirmed by each person within the household using the App or Console and once confirmed by all, the console can then automatically charge each person’s bank account for the amount they owe using the already available bank information. Adding this feature aligns with our initiative of making products suitable for multiple users who may not have the same trust level as members of the same family, which is important to our users.

## Goal and non-goals

- **Goal**: Using the information provided by our supermarket partners to inform our customers of what they can buy from where and for how much.
- **Goal**: Allow customers to create a joint shopping order that when confirmed by all will send the order to the supermarket ordered from with each person automatically paying for what they added to the order.
- **Non-goal**: Tell customers which supermarket has the best deal on the ordered items.
- **Non-goal**: Use the data to try and inform future purchase.

## Design Overview

The new grocery delivery ordering system will be a page accessible through both the SSH App and SSH Console Table that will allow one supermarket to be picked from our partners as the store for the current order. This will then lead to all members of the household being given a search bar (or similar system) when going onto the newly developed page until the shop is cancelled or an order is placed.

Inside the search page, each product that each of our supermarket partners state is available will have its current price and brief description displayed. To ensure that students get the accurate information about the items they want to buy, we will be accessing our partner’s own item database that is used for their online delivery service as agreed. This ensures that the users will always have access to the accurate information around price and availability as this is the exact information their own online systems work from.

When a user searches for an item within the search page, the system will send a request to the selected supermarkets database to search through each item to see if the search term is included within the items name or description. This request will then send back a list of all the items (their name, price and description) that are available that include this search term in their name or description. The list can then be ranked by relevance and the items (and their information) can be displayed from most relevant to least relevant. These can then be added to the order when a button is clicked next to the item. The information of what has been added to the order (stored as the item’s name and the supermarket it has been bought from) and who it was added by is then stored on the SSH Cloud.

If the search provides nothing that matches the search term, it will run the search term through a spell check to see if the user misspelt what they were trying to search:
- If this comes back negative (the word is not misspelt), it informs the user that there is nothing that matches the search made.
- If it comes back positive (the word is misspelt), it will try to ‘correct’ the search term to the closest matching word.
	- If it cannot get one (the system cannot find a word that is like the search term), then it tells the user there is nothing that matches the search.  
	- If it can get one, the system will send a new request to the supermarket’s database using this new term. It will then display all the information of the items that match the new search term (as well as a message at the top of the screen informing the user that this search is based on this ‘corrected’ search term). If nothing is returned from the 2<sup>nd</sup> search, the user is told nothing matches the search term.

In one of the top corners of the search page, there will also be a basket icon that when clicked leads to a different basket page. This will show a list for each different member of the household that shows what items they have added to the basket. This uses the information stored on the SSH Cloud for the order (from when items were added). This may lead to incorrect information if an item’s price changes from when it is added to the order to when the order is placed. So, once a day, our system will run a group of requests to ensure this information is correct. This will be done by making a request for each item’s price and availability in every order stored on the SSH Cloud then updating that information on the Cloud for each order if there are any differences in the information stored. This will ensure that when this information is requested for (i.e. someone opens the basket page) it is accurate. Below each list, the total cost of the items that person has ordered will be displayed. At the bottom of the page, the total cost of all the items and the delivery fee will be displayed alongside the total cost of the shop (both added together).

When the order is started, a ‘lifespan’ is set for the order of 3 days by default (which can be changed on SSH Console Table). This ensures that if someone is not ordering, other members of the household can order without needing them to confirm. This will start as soon as the order is created and means that the order will be automatically placed by our system at the end of these 3 days if it is not cancelled by a user. This will be timed within the SSH Console Table and SSH App for the household involved and how long they have will be displayed at the top of the new page when an order is ongoing. There will be reminder notifications sent to the users when there is 2 days, 1 day and 1 hour left. An order can also be placed before the end of the ‘lifespan’ when everyone confirms their order is complete on the Console Table or App using a button on the basket page underneath their own list of items added to the order. When either condition is met, we send the order list from the Cloud alongside the household information the supermarket requires (contact information, address and any other information required) and send it to the supermarket that they have ordered from with us. We are then able to delete this data. Our partners can then process this, send out any other relevant information to the users around their order (e.g. Time of arrival) and send the order to our customers.

## Existing Console Table Functionality

The Console Table and Cloud already have built in functionality around making purchases and automatically splitting the bill amongst the household. So, when an order is made, we plan to use this already existing functionality to allow the system to correctly charge each person who ordered items (the cost of both the items they bought and their spilt of the delivery fee which is the total delivery fee divided by the number of students who ordered items). Therefore, to access this new feature, the payment system within the Console Table must be enabled and set up so that it can charge each student for what they owe with the money then being sent to our supermarket partners.

## Existing Utility Functions

The Supermarkets will already have functions to search their database for items based on a search term as they run online grocery services themselves so we will be providing the search term and using their functions to ensure the correct information is returned to us.

## Alternatives

**Alternative for supermarket selection**
	We could remove the option to select a supermarket at the beginning and instead allow students to search from every supermarket’s stock list at once with a filter button in place at the top of the screen to allow students to only search from the selected supermarkets they filter from. While this allows more options while browsing, we feel that this will lead to students (either intentionally or accidentally) ordering from multiple stores without everyone knowing about it. This will lead to multiple deliveries and multiple delivery fees which is what this system is trying to prevent so the current system will be used. Also, it would require the system to make requests to multiple databases before returning a result which would (especially if the word is misspelt) lead to a slow response. However, if upon user feedback, we feel that the current system doesn’t work we can revisit this.

**Alternative way to confirm a completed order**
We could decide on a different time limit for orders to be completed. Instead, we assume that the ‘lifespan’ can be changed by the user alongside when remainder notifications are sent.Alternative for Basket Data Storage
Instead of storing all the information about the items added to each order and correcting the information once per day, we could store only the names of the items added and the supermarket they have been ordered from. Then when the basket page is loaded, the information about the items could then be requested from the supermarkets database.
- _Pro_: Ensures that information is always correct about price and especially availability as it always comes from the main source.
- _Pro_: Removes the backend process from our system of doing the correction process- _Con_: Massive increase in database load for the supermarkets as far more requests will be made.
- _Con_: Much slower for the user as many database searches from the supermarkets database must be made to show the results of the basket page rather than one from our Cloud.
- _Con_: Correcting the data during the hours the system is in least use will reduce the load on our system during busy periods.

## Milestones

- _Milestone 1_: Ensure that we can connect to our supermarket partner’s databases and we can efficiently search their databases using common search terms with them returning the correct information back to us. If we discover here that this process is slow, we can come up with an alternative for how to design the database system before spending much time on implementation.
- _Milestone 2_: Implement the search and basket pages (temporary UI) with it allowing everything to be done aside from placing an order. Here, we can then test for any implementation bugs before making anything related to the new feature visible to the customer.
- _Milestone 2a_: Allow the design team to come up with a suitable design for the new pages. The design can go through an accessibility review.
- _Milestone 3_: Implement the order placing system alongside our supermarket partners. This includes making sure that the information we store about an order within our system can be correctly understood so that the right order is sent to our users. This also includes making sure that all information needed by the supermarket (i.e. address and contact information) is also sent and ensuring that everyone is billed the correct amount by the Console Table.
- _Milestone 4_: Implement the ‘lifespan’ system and get the notifications team to write the email notification sent to users when they have the specified amount of time left before the order is placed with this being sent using our existing email infrastructure and app notification system.
- _Milestone 5_: The notification text and page contents can then go through localisation. We then allow a small number of customers to opt into testing the new system so we can gather feedback and make sure the system works on a higher number of users.
- _Milestone 6_: On gaining user feedback, we can then tweak the system as necessary. The new feature can then be included in the next update for the SSH App and SSH Console Table.
- _Milestone 7_ (Optional): Allow customers to change the ‘lifespan’ of their orders and when reminder notifications are sent to them.

## Dependencies

- _UI team_: Will need to design the search page and basket page, change existing views to link to the new delivery system, and implement the new and changed pages
- _Database team_: We will need to create and manage the new database to store the orders for each household that uses the new system.
- _Notifications team_: Need to create a template for the notifications email and app notification.- _Localisation team_: The page contents as well as contents of the new notifications (email and app) will need to be localised
- _Configuration team_: We need customers to enable this feature.
- _Legal team_: Due to us sending customers data (such as their home address) to our supermarket partners, we need to review our legal agreements with the customers to ensure this new feature does not open us up to any new liability.

## Cost

We do not anticipate any meaningful increase in operating costs because of the new functionality proposed here. The correction function will run once a day and then the new information will be stored on the database. There will be new storage used to store the orders before they are sent to the supermarket but this should not lead to any meaningful increases in cost. Should we determine that this performs poorly, we can consider the alternatives that are less intensive on our system.

## Privacy and Security concerns

We are not collecting any new data about our customers. However as usual, we must be careful to follow the paved paths for implementation of new views, controllers, and API endpoints to ensure that no new security vulnerabilities are introduced that may allow data to be accessed by threat actors. We also need to ensure that when we send data to our partners that we ensure the agreement makes sure they are storing this data within the legal requirements such as the Data Protection Act and they are liable if there is a data breach on their end. Appropriate audit logging should be implemented for access to the new route, using our existing audit event system.

## Risks

| **Risk** | **Mitigation(s)** |
| --- | --- |
| Customers will not make use of the new Groceries Delivery Ordering System | The new feature should be advertised on the Console Table’s and the App’s open page. Alongside this, notifications should be sent from the app on launch and videos should be produced explaining the functionality. We could also ask our supermarket partners to advertise this new partnership. |
| Customers may worry about incorrect charges being made | Ensure the new feature is opt-in and it not be necessary to set up payment details to use the rest of the SSH Console Table or App’s features. Also make students aware of ways to contact us if a problem occurs. |
| Inaccurate information provided to the customer on the basket page | If this consistently becomes an issue, we could implement the alternative for Basket Data storage to ensure correct information. |
| We may carry responsibility if an order is placed with us and then it is never received by the customer | Review our legal agreements with both the customer and our supermarket partners to ensure that once we have sent an order over, it is the responsibility of the supermarket to ensure that order is completed. |

## Supporting Material 

- <https://www.bbc.co.uk/news/uk-wales-53840920> : 'Three quarters of UK does grocery shopping online'
