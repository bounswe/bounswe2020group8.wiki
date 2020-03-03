
# GLOSSARY
* User: A person who is using web service or mobile app.
* Customer: A registered user who wants to buy.
* Vendor:  A registered user who wants to sell.
* Guest: A user who is using the platform but has not signed in yet. 
* Admin: A registered user who can manage the platform.
* Semantic Search:
* Product: Thing that is sold or bought.
* List: A list that customers can add products that they want to buy.
* Chart:
* Active Order: 
* Password:
.
.  
.  
# REQUIREMENTS
## 1. FUNCTIONAL REQUIREMENTS

<details>
<summary> <b>  1.1 USER REQUIREMENTS </b> </summary>


#### 1.1.1. Registration and Login
* **1.1.1.1.** Guest users shall be able to register by specifying their e-mail address and choosing a password. If a guest user wants to register as a vendor, they shall also provide the location of their store through Google Maps.
* **1.1.1.2.** Guest users should be able to sign up with their Google account.
* **1.1.1.3.** Users shall be able to login with their e-mail and password.
* **1.1.2.4.** Users should be able to login with their Google account.

#### 1.1.2. Profile
* **1.1.2.1.** Vendor users shall be able to edit certain fields in their profile page: name of the person, name of the company, //TODO

#### 1.1.3. Products
* **1.1.3.1.** Users shall be able to view product page of products.
* **1.1.3.2.** Vendors shall be able to sell the same product.

#### 1.1.4. Search
* **1.1.4.1.** Users shall be able to search for products and vendors.
* **1.1.4.2.** Users should be able to do a semantic search.
* **1.1.4.3.** Users should be able to filter results (according to the average customer review,  brand,  vendor, price range, etc.).
* **1.1.4.4.** Users should be able to sort results (according to bestsellers,  newest arrivals,  price,  average customer review, number of comments, ratings, etc.).

#### 1.1.5. Shopping Cart
* **1.1.5.1.** Customer users shall be able to add products to their shopping cart.

#### 1.1.6. Lists
* **1.1.6.1**  Customer  users  shall  be able to create,  name,  edit,  and delete lists.
* **1.1.6.2**  Customers shall be able to add products to their lists.
* **1.1.6.3**  Lists should be private for each user.

#### 1.1.7. Order
* **1.1.7.1.** Each user shall have an order page.
* **1.1.7.2.** Customers shall be able to see their active orders as well as the delivered ones with sufficient information about the orders (order date, product price, cargo information, delivery date, etc.).
* **1.1.7.3.** Customers shall be able to cancel their active orders and return the delivered ones on the order page.
* **1.1.7.4.** Customers should be able to see the total amount of money they spent on the platform.
* **1.1.7.5.** Vendor users shall be able to cancel an order during the order processing stage.

#### 1.1.8. Purchase

#### 1.1.9. Comment and Rate
* **1.1.9.1.** Customers shall be able to comment on products and vendors.
* **1.1.9.2.** Customers shall be able to rate products and vendors.
* **1.1.9.3.** Users shall be able to view user comments about products and vendors.
* **1.1.9.4.** Users shall be able to view rating of products and vendors.

#### 1.1.10. Notifications
* **1.1.10.1.** Customer users shall be able to choose to get notifications for price changes.
* **1.1.10.2.** Customer users shall be able to set an alarm for a certain price and choose to be notified if the price of the product goes below the chosen price.

#### 1.1.11. Recommendations
* **1.1.11.1.** Customer users shall be able to view recommended products based on their activity.

#### 1.1.12. Messaging System
* **1.1.12.1.** Vendor users and admins shall be able to communicate with each other about a certain product or order.
* **1.1.12.2.** Customer users and vendor users shall be able to message each other.

#### 1.1.13. Admin Panel

</details>
<details>
<summary> <b> 1.2 SYSTEM REQUIREMENTS </b> </summary>

#### 1.2.1. Registration and Login
* **1.2.1.1** System shall allow guests to register via e-mail and password or their google account as a customer, vendor, or admin.
* **1.2.1.2** System shall allow users to login via their e-mail and password or their google account.
* **1.2.1.3** System shall require users to verify their e-mail via a link sent to their e-mail.
* **1.2.1.4** System shall send an information message to the user after 5 unsuccessful login attempts.
* **1.2.1.5** System shall give a warning when the user tries to signup with a weak password.

#### 1.2.2 Profile Management
* **1.2.2.1**  System shall store profile pictures, user names, e-mail addresses, passwords, addresses, phone numbers, full names, birth dates of each registered customer.
* **1.2.2.2** System shall store profile pictures, user names, e-mail addresses, passwords, store address, phone numbers, full names, location from Google Maps of each registered vendor.
* **1.2.2.3** System shall store profile pictures, user names, e-mail addresses, passwords, store address, phone numbers, full names of each registered admin.

#### 1.2.3 Search
* **1.2.3.1** System shall allow keyword and semantic search for users.
* **1.2.3.2** System shall allow users to filter products by product-rate, brand, vendor-rate, price, color, and shipment information.
* **1.2.3.3** System shall allow users to sort by search results by their selling numbers, date of release, price, amount of user interaction and average rating.
* **1.2.3.4** System shall have categories for products has a similar feature.
* **1.2.3.5** System shall allow users to search for products categorically.
* **1.2.3.6** System shall distinguish the same products which are sold by different vendors.

#### 1.2.4 Purchase
* **1.2.4.1** System shall support usage of gift cards and discount codes.
* **1.2.4.2** System shall support different types of purchase methods such as credit card, debit card and EFT.
* **1.2.4.3** System shall give the registered users the option to save their credit card information.
* **1.2.4.4** System shall give options for using a new address or a saved address for the purchase.
* **1.2.4.5** System shall support two-factor authentication for purchases which sends an SMS to buyer's registered phone number for confirmation of purchase.
* **1.2.4.6** System shall allow customers to add products to their charts.
* **1.2.4.7** System shall allow customers to remove products from their charts.
* **1.2.4.8** System shall allow customers to buy products that are just in their charts.
* **1.2.4.9** System shall allow customers to buy the products in their cart after they supply the information about their payment and address.

#### 1.2.5 Comment and Rate
* **1.2.5.1** System shall have a rating system out of ten for vendors and products.
* **1.2.5.2** System shall allow registered customers, who ordered a product, to comment on the product which they bought.
* **1.2.5.3** System shall allow registered customers, who ordered a product, to comment on vendors that sellers of the product they bought.
* **1.2.5.4** System shall allow customers, who ordered a product, to rate on products that they bought.
* **1.2.5.5** System shall allow customers, who ordered a product, to rate on vendors that sellers of the product they bought.

#### 1.2.6 Product pages
* **1.2.6.1** System shall hold product info on the product's page.
* **1.2.6.2** System shall have pictures of products.
* **1.2.6.3** System shall support comments for products.
* **1.2.6.4** System shall support product rate.
* **1.2.6.5** System shall hold the property of the products.
* **1.2.6.6** System shall support vendor rate.

#### 1.2.7 Lists
* **1.2.7.1** System shall allow users to create, edit, delete lists.
* **1.2.7.2** System shall allow products to be transferred from lists to cart.
* **1.2.7.3** System shall allow products to be added in lists.
* **1.2.7.4** System shall keep the lists private for each user.

#### 1.2.8 Google Accounts and Maps Synchronization
* **1.2.8.1** System shall support Google Maps
* **1.2.8.2** System shall support the synchronization of Google accounts and Google Maps.

#### 1.2.9 Recommendation System
* **1.2.9.1** System shall recommend users similar products related to their search history.

#### 1.2.10 Messaging System
* **1.2.10.1** System shall have a private chat platform for customer and vendor communication.
* **1.2.10.2** System shall allow customers and vendors to ask for live help from admins.

#### 1.2.11 Order Page
* **1.2.11.1** System shall allow customers and vendors to see their active and delivered orders.
* **1.2.11.2** System shall allow customers to cancel an active order.
* **1.2.11.3** System shall support returning and refunding of delivered products.
* **1.2.11.4** System shall contain shipment information accessible by customers and vendors.
* **1.2.11.5** System shall allow customers to see the total amount of money they spent considering canceled and returned orders.
* **1.2.11.6** System shall allow vendors to see the total amount of money they earn considering canceled and returned orders.

#### 1.2.12 Admin Permissions
* **1.2.12.1** Admins shall be allowed to delete or suspend accounts violating.
* **1.2.12.2** Admins shall be allowed to create a new category.

#### 1.2.13 Notification System
* **1.2.13.1** System shall provide e-mail notification for any product if the price of the product decreases.
* **1.2.13.2** System shall allow customers to set alarm for any product for a certain price and notify them via e-mail.

</details>

## 2. NON-FUNCTIONAL REQUIREMENTS

<details>
<summary> <b> 2.1 SECURITY </b> </summary>

* **2.1.1** Each user should have a password that contains numbers or characters between 6 and 20; the password must contain at least one lowercase letter, one uppercase letter, one numeric digit, but cannot contain whitespace.
* **2.1.2** All user passwords shall be stored with encryption in the database using SHA-256. 

</details>

<details>
<summary> <b> 2.2 PRIVACY </b> </summary>

* **2.2.1** All user data shall be processed according to KVKK and GDPR.
* **2.2.1** The system shall take consent from the user to store the location of the user.
</details>


<details>
<summary> <b> 2.3 ACCESSIBILITY </b> </summary>

* **2.3.1** Product shall be accessible from any Android device that has Android 6.0+.
* **2.3.2** Product shall support Google Chrome 70+, Safari 10+, Firefox 60+.

</details>

<details>
<summary> <b> 2.4 AVAILABILITY </b> </summary>

* **2.4.1** Product shall have at least %99 uptime.
* **2.4.2** In every month there shall be maintenance lasting 2 hours.
* **2.4.3** Product information shall be available in both English and Turkish.

</details>

<details>
<summary> <b> 2.5 PERFORMANCE </b> </summary>

* **2.5.1** System shall respond to any user under 3 seconds. 
* **2.5.2** System should guarantee to work for at least 10000 users simultaneously, without crushing.

</details>

<details>
<summary> <b> 2.6 ANNOTATIONS </b> </summary>

* **2.6.1** System shall follow the standards introduced by the World Wide Web Consortium (W3C).
* **2.6.2** Platform should support the W3C Activity Streams protocol.
 </details>