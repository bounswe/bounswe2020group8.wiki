
# GLOSSARY
* Customer: A registered user who can search, buy, and comment on products. (?)
* Vendor: In addition to customers' functionalities, vendors are able to sell products. (?)
* Guest: A user who is using the platform but has not signed in yet. 
* Semantic Search:
* Active Order:
.
.  
.  
# REQUIREMENTS
## 1. FUNCTIONAL REQUIREMENTS

<details>
<summary> <b>  1.1 USER REQUIREMENTS </b> </summary>


#### 1.1.1. Sign Up
* **1.1.1.1.** Guests shall be able to sign up by specifying their e-mail address and choosing a password. If a guest wants to register as a vendor, they shall also provide the location of their store through Google Maps.
* **1.1.1.2.** Guests should be able to sign up with their Google account.
* **1.1.1.3.** User's e-mail address shall be verified. (TODO)

#### 1.1.2. Sign In
* **1.1.1.1.** Users shall be able to sign in with their e-mail and password.
* **1.1.2.2.** Users should be able to sign in with their Google account.

#### 1.1.3. Profile
* **1.1.1.1.** Vendor users shall have a profile page.

#### 1.1.4. Search
* **1.1.1.1.** Users shall be able to search for products and vendors. Searching  process  should consider all the information available in product pages and vendor profiles.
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
* **1.1.1.1.** There shall be an order page for each customer.
* **1.1.1.2.** Customers shall be able to see their active orders as well as the delivered ones with the sufficient information about the orders (order date, product price, cargo information, delivery date, etc.).
* **1.1.1.3.** Customers shall be able to cancel their active orders and return the delivered ones in order page.
* **1.1.1.4.** Customers should be able to see the total amount of money they spent on the platform.
* **1.1.1.5.** Vendor users shall be able to cancel an order during the order processing stage.

#### 1.1.8. Products
* **1.1.1.1.** Customers shall be able to comment on products.
* **1.1.1.2.** Customers shall be able to rate products.
* **1.1.1.3.** Users shall be able to view user comments about products.
* **1.1.1.4.** Users shall be able to view rating of products.
* **1.1.1.5.** Users shall be able to view price of products.
* **1.1.1.6.** The same product shall be able to be sold by different vendors.
* **1.1.1.7.** The products that is sold by different vendors shall have different product data (product  page,  comments,  and  ratings).

#### 1.1.9. Notifications
* **1.1.1.1.** Customer users shall be able to choose to get notifications for price changes.
* **1.1.1.2.** Customer users shall be able to set an alarm for a certain price, and choose to be notified if the price of the product goes below the chosen price.

#### 1.1.10. Recommendations
* **1.1.1.1.** Customer users shall be able to view recommended products based on their activity.

#### 1.1.11. Communication
* **1.1.1.1.** Vendor users and admins shall be able to communicate with each other about a certain product or order.
* **1.1.1.3.** Customer users and vendor users shall be able to message each other.

#### 1.1.12. Admin Panel










#### 1.1.1 Customer User 
* **1.1.1.1** (Searching(semantically, exactly)(in vendor and product pages))  
* **1.1.1.2** (Filtering(rate, brand, vendor-rate, price, color, shipment,...)(Filtering according to product)??)
* **1.1.1.3** (Sorting(bestseller, new/old, price range, comment rate/amount, rating vandor/product,...))
* **1.1.1.4** (Category Selection) 
* **1.1.1.5** (Commenting on products/Viewing them)  
* **1.1.1.6** (Commenting on vendors/Viewing them)  
* **1.1.1.7** (Rating products/Viewing them)   
* **1.1.1.8** (Rating vendors/Viewing them)  
* **1.1.1.9** (Direct message to vendors)  
* **1.1.1.10** (List creation, edition, deletion of lists)
* **1.1.1.11** (Adding products to private lists)
* **1.1.1.12** (Adding product to chart)
* **1.1.1.13** (Same product different vendor)
* **1.1.1.14** (View prices)
* **1.1.1.15** (Create problem reports about vendor, product, purchase,..)
* **1.1.1.16** (View vendor profiles)
* **1.1.1.17** (Choose avatar, nickname,...)
* **1.1.1.18** (Change e-mail, password, nickname, avatar,...)
* **1.1.1.19** (Buying products in cart or lists with credit-card, debit-card,... using saved cards or new cards)
* **1.1.1.20** (Using discount codes, gift-codes,...)
* **1.1.1.21** (Live chat and helps)
* **1.1.1.22** (Cancel active cargo)
* **1.1.1.23** (Return order)
* **1.1.1.24** (Total money on orders(with returned products))
* **1.1.1.25** (Notification for amount and price changes)

#### 1.1.2 Vendor User  
* **1.1.2.1** (Searching(semantically, exactly)(in vendor and product pages)) 
* **1.1.2.2** (Filtering(rate, brand, vendor-rate, price, color, shipment,...)(Filtering according to product)??)
* **1.1.2.3** (Sorting(bestseller, new/old, price range, comment rate/amount, rating vandor/product,...))
* **1.1.2.4** (Category Selection) 
* **1.1.2.5** (Direct message reply)
* **1.1.2.6** (Direct message creation)??
* **1.1.2.7** (Store location on google maps)  
* **1.1.2.8** (View prices of his own products and edit them) 
* **1.1.2.9** (View prices of other products) 
* **1.1.2.10** (Create report for problems)
* **1.1.2.11** (Choose avatar, store-name...)
* **1.1.2.12** (Change e-mail, password, nickname, avatar,...)
* **1.1.2.13** (Discount on his products)
* **1.1.2.14** (Adding photos and informations of products)
* **1.1.2.15** (Viewing comments/rates on products and vendors)
* **1.1.2.16** (Live chat and help with admins)
* **1.1.2.17** (Cancel order)
* **1.1.2.18** (View cargo information)
* **1.1.2.19** (Notification for amount and price changes)

#### 1.1.3 Admin User  
* **1.1.3.1** (Searching(semantically, exactly)(in vendor and product pages))  
* **1.1.3.2** (Filtering(rate, brand, vendor-rate, price, color, shipment,...)(Filtering according to product)??)
* **1.1.3.3** (Sorting(bestseller, new/old, price range, comment rate/amount, rating vandor/product,...))
* **1.1.3.4** (Category Selection) 
* **1.1.3.5** (View prices of products)
* **1.1.3.6** (View problem reports)
* **1.1.3.7** (Ban accounts when necessary)
* **1.1.3.8** (View user profiles)
* **1.1.3.9** (Viewing comments/rates on products and vendors)  
* **1.1.3.10** (Live chat and help)

#### 1.1.4 Guest User
* **1.1.4.1** (Registration (via google account or e-mail verification and password creation))  
* **1.1.4.2** (Login(as customer, vendor or admin)(via google account or with e-mail and password)
* **1.1.4.3** (Searching(semantically, exactly)(in vendor and product pages)) 
* **1.1.4.4** (Filtering(rate, brand, vendor-rate, price, color, shipment,...)(Filtering according to product)??)
* **1.1.4.5** (Sorting(bestseller, new/old, price range, comment rate/amount, rating vandor/product,...))  
* **1.1.4.6** (Category Selection)
* **1.1.4.7** (Adding products to cart) ??
* **1.1.4.8** (View prices of products)  
* **1.1.4.9** (Buy products in cart)??
* **1.1.4.10** (Forgot password prosedure)
* **1.1.4.11** (Buying products in cart or lists with credit-card, debit-card,... using saved cards or new cards)
* **1.1.4.12** (Viewing comments/rates on products and vendors)

</details>
<details>
<summary> <b> 1.2 SYSTEM REQUIREMENTS </b> </summary>

#### 1.2.1 Registeration and Login
* **1.2.1.1** (Registration via e-mail and password or google account as customer, vendor, admin)
* **1.2.1.2** (Login via e-mail and password or google account)
* **1.2.1.3** (E-mail verfication)

#### 1.2.2 Profile Management
* **1.2.2.1** System shall store profile pictures, user names, e-mail addresses, passwords, addresses, phone numbers, full names, birth dates of each registered user.(Profile picture, nickname/store-name, e-mail, password, adress, full name, birth date, (store location) edition)
* **1.2.2.2** System shall keep track of transactions of users and show the amount of money spent/made for customer/vendor users.  (Total money spend on products purchased with returned ones)

#### 1.2.3 Search
* **1.2.3.1** System shall allow keyword and semantic search for vendor and product pages.(semantic or exact search in vendor or product pages)
* **1.2.3.2** System shall allow filtering of products by rate, brand, vendor-rate, price, color and shipment information. (Filtering(rate, brand, vendor-rate, price, color, shipment,...)(Filtering according to product)??)
* **1.2.3.3** System shall allow sorting of search results by their selling numbers, date of release, price, amount of user interaction and average rating.(Sorting(bestseller, new/old, price range, comment rate/amount, rating vandor/product,...))
* **1.2.3.4** System shall have categories for products which users shall be able to use for filtering products.(Category Selection) 
* **1.2.3.5** System shall distinguish the same products by different vendors.(Same Products from different vendor should be distinguishable)

#### 1.2.4 Purchase
* **1.2.4.1** System shall support usage of gift cards and discount codes.(Gift-card, discount-code,...)
* **1.2.4.2** System shall support different types of purchase methods such as credit card, debit card and EFT.(purchase via Credit card, Debit-card, EFT,...)
* **1.2.4.3** System shall give the registered users the option to save their credit card informations.(Credit-card save)
* **1.2.4.4** System shall give options for using a new address or a saved address for the purchase.(New adress or saved adress and bill adress)
* **1.2.4.5** System shall support two-factor authentication for purchases which sends an SMS to buyer's registered phone number for confirmation of purchase.(Safely purchase with SMS check)
* **1.2.4.5** (Short product informations for last check)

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

#### 1.2.8 Google Accounts and Maps Synchronization
* **1.2.8.1** System shall support synchronization of Google accounts and Google Maps.(Google account and Maps are sported)

#### 1.2.9 Recommendation System
* **1.2.9.1** System shall recommend users products related to their search history.(Related products are recommended to users)

#### 1.2.10 Messaging System
* **1.2.10.1** System shall have a private chat platform for customer and vendor communication.(Customer can start a DM with any vendor)
* **1.2.10.2** System shall allow users to ask for live help from admins.(Any user can start live chat/help with admin)

#### 1.2.11 Cargo
* **1.2.11.1** System shall allow cancellation of shipments.(Active cargo cancel)
* **1.2.11.2** System shall support returning and refunding of products.(Delivered cargo return)
* **1.2.11.3** System shall contain shipment information accessible by customers and vendors.(Information viewed by customer and vendor)
* **1.2.11.4** System shall have options for different shipment choices.(Different cargo choices may be choosen)

#### 1.2.12 Admin Permissions
* **1.2.12.1** Admins shall be allowed to delete or suspend accounts violating [terms of use]((Insert terms and conditions page here?)).(Deletion or suspension of an account)

</details>

## 2. NON-FUNCTIONAL REQUIREMENTS

<details>
<summary> <b> 2.1 SECURITY & PRIVACY </b> </summary>

* **2.1.1** User data shall be processed according to 'Law on the Protection of Personal Data (KVKK)'.
* **2.1.2** Each user should have a password that contains numbers or characters between 6 and 20; must contain at least one lowercase letter, one uppercase letter, one numeric digit, but cannot contain whitespace.
* **2.1.3** Both vendors' and customers' passwords shall be stored with encryption in the database (preferred encryption will be selected with the customer of the product).
* **2.1.4** The system should send an information message to the user after 5 unsuccessful login attempts.(?)

</details>

<details>
<summary> <b> 2.2 ACCESSIBILITY </b> </summary>

* **2.2.1** Product shall be accessible from both native Android and web platforms. Details will be added after the meeting with the customer of the product.
</details>

<details>
<summary> <b> 2.3 AVAILABILITY </b> </summary>

* **2.3.1** Product shall have at least %X uptime.
* **2.3.2** In every month/week there should be maintenance lasting X hours.
* **2.3.3** Product shall be working in English/Turkish/Both. Details will be added after the meeting with the customer of the product
</details>

<details>
<summary> <b> 2.4 PERFORMANCE </b> </summary>

* **2.4.1** The system shall respond to the user under X ms. Details will be added after the meeting with the customer of the product. 
</details>

<details>
<summary> <b> 2.5 RELIABILITY </b> </summary>

* **2.5.1** System should guarantee to work for at least X user, Y request at a time without crushing.
 </details>

