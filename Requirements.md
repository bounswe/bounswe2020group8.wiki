
# GLOSSARY
* Customer: A registered user who can search, buy, and comment on products. (?)
* Vendor: In addition to customers' functionalities, vendors are able to sell products. (?)
* Guest: A user who is using the platform but has not signed in yet. 
* Semantic Search:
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
* **1.1.1.1.** Vendor users shall have a profile page.

#### 1.1.3. Products
* **1.1.1.1.** Users shall be able to view price of products in the product page.
* **1.1.1.2.** Vendors shall be able to sell same product.

#### 1.1.4. Search
* **1.1.1.1.** Users shall be able to search for products and vendors.
* **1.1.1.2.** Users should be able to do semantic search.
* **1.1.1.3.** Users should be able to filter results (according to average  customer  review,  brand,  vendor, price  range, etc.).
* **1.1.1.4.** Users should be able to sort results (according to bestsellers,  newest  arrivals,  price,  average  customer  review, number of comments, rating, etc.).

#### 1.1.5. Shopping Cart
* **1.1.1.1.** Customer users shall be able to add products to their shopping cart.

#### 1.1.6. Lists
* **1.1.1.1**  Customer  users  shall  be  able  to  create,  name,  edit,  and  delete  lists.
* **1.1.1.2**  Customers shall be able to add products to their lists.
* **1.1.1.3**  Lists should be private for each user.

#### 1.1.7. Order
* **1.1.1.1.** Each user shall have an order page.
* **1.1.1.2.** Customers shall be able to see their active orders as well as the delivered ones with the sufficient information about the orders (order date, product price, cargo information, delivery date, etc.).
* **1.1.1.3.** Customers shall be able to cancel their active orders and return the delivered ones in order page.
* **1.1.1.4.** Customers should be able to see the total amount of money they spent on the platform.
* **1.1.1.5.** Vendor users shall be able to cancel an order during the order processing stage.

#### 1.1.8. Purchase

#### 1.1.9. Comment and Rate
* **1.1.1.1.** Customers shall be able to comment on products and vendors.
* **1.1.1.2.** Customers shall be able to rate products and vendors.
* **1.1.1.3.** Users shall be able to view user comments about products and vendors.
* **1.1.1.4.** Users shall be able to view rating of products and vendors.

#### 1.1.10. Notifications
* **1.1.1.1.** Customer users shall be able to choose to get notifications for price changes.
* **1.1.1.2.** Customer users shall be able to set an alarm for a certain price, and choose to be notified if the price of the product goes below the chosen price.

#### 1.1.11. Recommendations
* **1.1.1.1.** Customer users shall be able to view recommended products based on their activity.

#### 1.1.12. Messaging System
* **1.1.1.1.** Vendor users and admins shall be able to communicate with each other about a certain product or order.
* **1.1.1.2.** Customer users and vendor users shall be able to message each other.

#### 1.1.13. Admin Panel

</details>
<details>
<summary> <b> 1.2 SYSTEM REQUIREMENTS </b> </summary>

#### 1.2.1. Registration and Login
* **1.2.1.1.** System shall allow guests to register via e-mail and password or google account as customer, vendor, or admin.
* **1.2.1.2.** System shall allow users to login via e-mail and password or google account.
* **1.2.1.3.** System shall require users to verify their e-mail in order to allow certain functionalities. (E-mail verification)

#### 1.2.2 Profile Management
* **1.2.2.1** System shall store profile pictures, user names, e-mail addresses, passwords, addresses, phone numbers, full names, birth dates of each registered user.(Profile picture, nickname/store-name, e-mail, password, address, full name, birth date, (store location) edition)
* **1.2.2.2** System shall keep track of transactions of users and show the amount of money spent/made for customer/vendor users.  (Total money spend on products purchased with returned ones)

#### 1.2.3 Search
* **1.2.3.1** System shall allow keyword and semantic search for vendor and product pages.(semantic or exact search in vendor or product pages)
* **1.2.3.2** System shall allow filtering of products by rate, brand, vendor-rate, price, color and shipment information. (Filtering(rate, brand, vendor-rate, price, color, shipment,...)(Filtering according to product)??)
* **1.2.3.3** System shall allow sorting of search results by their selling numbers, date of release, price, amount of user interaction and average rating.(Sorting(bestseller, new/old, price range, comment rate/amount, rating vendor/product,...))
* **1.2.3.4** System shall have categories for products which users shall be able to use for filtering products.(Category Selection) 
* **1.2.3.5** System shall distinguish the same products by different vendors.(Same Products from different vendor should be distinguishable)

#### 1.2.4 Purchase
* **1.2.4.1** System shall support usage of gift cards and discount codes.(Gift-card, discount-code,...)
* **1.2.4.2** System shall support different types of purchase methods such as credit card, debit card and EFT.(purchase via Credit card, Debit-card, EFT,...)
* **1.2.4.3** System shall give the registered users the option to save their credit card information.(Credit-card save)
* **1.2.4.4** System shall give options for using a new address or a saved address for the purchase.(New adress or saved address and bill address)
* **1.2.4.5** System shall support two-factor authentication for purchases which sends an SMS to buyer's registered phone number for confirmation of purchase.(Safely purchase with SMS check)
* **1.2.4.5** (Short product information for last check)

#### 1.2.5 Comment and Rate
* **1.2.5.1** System shall have a rating system for vendors and products.(Rate on vendor and bought products)
* **1.2.5.2** System shall allow users to comment on vendors and bought products.(Comment on vendor and bought products)

#### 1.2.6 Product pages
* **1.2.6.1** System shall hold product info on product's page.(product info)
* **1.2.6.2** System shall have (mandatory??) pictures of products.(product pictures)
* **1.2.6.3** System shall support comments for products (rating on comments? sorting comments?).(product comments)
* **1.2.6.4** System shall hold details of product on product's page.(product details)

#### 1.2.7 Lists
* **1.2.7.1** System shall allow users to create, edit, delete and set privacy settings on lists.(created, edited, deleted, private)
* **1.2.7.2** System shall allow products to be transferred from lists to cart.(any product can be transfered to cart from any list to be purchased)
* **1.2.7.3** System shall allow products to be added in lists and carts.(Products can be added in lists and cart)
* **1.2.7.4** (Setting a notification for amount or price)
* **1.2.7.5** (lists being private)

#### 1.2.8 Google Accounts and Maps Synchronization
* **1.2.8.1** System shall support synchronization of Google accounts and Google Maps.(Google account and Maps are sported)

#### 1.2.9 Recommendation System
* **1.2.9.1** System shall recommend users products related to their search history.(Related products are recommended to users)

#### 1.2.10 Messaging System
* **1.2.10.1** System shall have a private chat platform for customer and vendor communication.(Customer can start a DM with any vendor)
* **1.2.10.2** System shall allow users to ask for live help from admins.(Any user can start live chat/help with admin)

#### 1.2.11 Order
* **1.2.11.1** System shall allow cancellation of order.(Active order cancel)
* **1.2.11.2** System shall support returning and refunding of products.(Delivered cargo return)
* **1.2.11.3** System shall contain order information accessible by customers and vendors.(Information viewed by customer and vendor)
* **1.2.11.4** System shall have options for different shipment choices.(Different cargo choices may be chosen)

#### 1.2.12 Admin Permissions
* **1.2.12.1** Admins shall be allowed to delete or suspend accounts violating [terms of use]((Insert terms and conditions page here?)).(Deletion or suspension of an account)

</details>

## 2. NON-FUNCTIONAL REQUIREMENTS

<details>
<summary> <b> 2.1 SECURITY </b> </summary>

* **2.1.1** Each user should have a password that contains numbers or characters between 6 and 20; must contain at least one lowercase letter, one uppercase letter, one numeric digit, but cannot contain whitespace.
* **2.1.2** Both vendors' and customers' passwords shall be stored with encryption in the database using SHA-256. 
* **2.1.3** The system should send an information message to the user after 5 unsuccessful login attempts.
* **2.1.4** The system shall give a warning when the user tries to signup with a weak password.

</details>

<details>
<summary> <b> 2.2 PRIVACY </b> </summary>

* **2.2.1** User data shall be processed according to KVKK and GDPR.
* **2.2.1** To store the location of the user, the system shall take consent from the user.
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
* **2.4.3** Product shall be available in both English and Turkish.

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
