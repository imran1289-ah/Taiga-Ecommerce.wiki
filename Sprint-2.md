# Sprint 2 meetings
## Meeting 3, Feb 1
**Meeting Date/Time:** Tuesday February 1, 11:30 am

**Meeting Purpose:**
  - Make an initial draft on basic data that needs to be stored
  - API functionalities
  - Database to be used
  - Sprint 2 deliverables

**Note Taker:** Sabari Krishna

#### Items to discuss
- Discuss the potential endpoints, request and response data
- Which database is to be used?

#### Work and Progress
 Who|Item| Notes |
---- | ---- | ---- |
Imran Ahmed | Suggested ideas for the draft. | N/A |
Julian Aloise | Suggested ideas for the draft.  | N/A |
Michael Djabauri | Suggested ideas for the draft. | N/A |
Matthew Faigan |  Made a draft on the basic functionalities and data that should be stored on the database | Will upload this draft to the repository |
Sabari Krishna Orakkan | Suggested ideas for the draft. Will work on meeting minutes 3 | N/A |
Siming Shen |Suggested ideas for the draft. | N/A |
Zi Hao Tan | Suggested ideas for the draft.| N/A |


#### Other Notes & Information
- Front end will start working based on data sets stored in the database.
- MongoDB will be used as database.
- Everyone will review the draft 

## Meeting 4, Feb 8
**Meeting Date/Time:** Tuesday February 8, 11:30 am

**Meeting Purpose:**
  - Go over sprint 2 document and allocation of certain tasks in front end and back end 


**Note Taker:** Imran Ahmed 

#### Items to discuss
- Allocate each task of sprint 2 
- Allocate tasks to members in front end
- Allocate tasks to members in back end

#### Work and Progress
 Who|Item| Notes |
---- | ---- | ---- |
Imran Ahmed | Will Write the Plan for Sprint 3. Will work on the front end for the homepage. Will work on user authentication (backend) | N/A |
Julian Aloise | N/A | N/A |
Michael Djabauri | Will work on designing the login and register pages | N/A |
Matthew Faigan |  Break down the user stories 1 and 2 into back end tasks  | N/A |
Sabari Krishna Orakkan | N/A | N/A |
Siming Shen | N/A | N/A |
Zi Hao Tan | Will create the user stories as issues. Will allocate story points to user stories. | N/A |


#### Other Notes & Information
- User story 1 and user story 2 will be implemented

## Meeting 5, Feb 12
**Meeting Date/Time:** Saturday February 12, 11:30 am

**Meeting Purpose:**
  - Finalize allocations of different tasks of two core features and responsibilities for sprint#2


**Note Taker:** Zi Hao Tan

#### Items to discuss
- Allocate each task of sprint 2 
- Allocate tasks to members in front end
- Allocate tasks to members in back end

#### Work and Progress
 Who|Item| Notes |
---- | ---- | ---- |
Imran Ahmed | Will work on the front end for the homepage. Will work on product pages (front-end) | N/A |
Julian Aloise | Will work on add/delete/edit product (back-end) | N/A |
Michael Djabauri | Will work on designing the login and register pages (front-end) | N/A |
Matthew Faigan |  Will work on the login and register pages (back-end) | N/A |
Sabari Krishna Orakkan | Will work on the login and register pages (back-end) | N/A |
Siming Shen | Will work on add/delete/edit product (front-end)  | N/A |
Zi Hao Tan | Will work on product pages (front-end) | N/A |


#### Other Notes & Information
- User story 1 and user story 2 will be implemented

  

## Meeting 6, Feb 18
**Meeting Date/Time:** Friday February 18, 12:15 pm

**Meeting Purpose:**
 - To touch bases on where everybody is at in their part of the project

**Note Taker:** Julian Aloise

#### Items to discuss
 - Discussed if any issues/troubles occurred
 - Spoke about acceptance test

#### Work and Progress
 Who|Item| Notes |
---- | ---- | ---- |
Imran Ahmed | Will work on the front end for the homepage. Will work on product pages (front-end) | Work in progress. |
Julian Aloise | Will work on add/delete/edit product (back-end) | Work in progress. |
Michael Djabauri | Will work on designing the login and register pages (front-end) | Work in progress. |
Matthew Faigan |  Will work on the login and register pages (back-end) | Completed. Helping with back-end. |
Sabari Krishna Orakkan | Will work on the login and register pages (back-end) | Work in progress. |
Siming Shen | Will work on add/delete/edit product (front-end)  | Work in progress. |
Zi Hao Tan | Will work on product pages (front-end) | Work in progress. |


#### Other Notes & Information
 - Discussed Sprint 1 with TA (Shwetha)

# Acceptance test for user story 1 and user story 2
Acceptance test suites

User Story #1:

- When a customer registers, we need to check that the customer should register by filling all the required fields. If the customer is registered successfully, a successful registration message should show.
- When a customer registers, we need to verify that their email entered for the registration is valid (@). If the email is not valid, the customer should not be able to create a new account and an error message should be displayed.
- When a customer registers, we need to verify that their email has not been already used by another existing account. If the email has already been used, the customer should not be able to create a new account with an existing email and an error message should be displayed.
- When a customer logins, we need to verify that their email and password are correct. The two elements should be the same ones as entered by the customer when he creates a new account. If one of the elements are wrong, the customer should not be able to log in and an error message should be displayed.

User Story #2:
- When a seller registers, we need to check that the seller should register by filling all the required fields. If the seller is registered successfully, a successful registration message should show.
- When a seller registers, we need to verify that their email entered for the registration is valid (@). If the email is not valid, the seller should not be able to create a new account and an error message should be displayed.
- When a seller registers, we need to verify that their email has not been already used by another existing account. If the email has already been used, the seller should not be able to create a new account with an existing email and an error message should be displayed.
- When a seller logins, we need to verify that their email and password are correct. The two elements should be the same ones as entered by the seller when he creates a new account. If one of the elements are wrong, the seller should not be able to log in and an error message should be displayed.
- When a seller logins, we need to verify that he is a seller by checking if their account is a type of seller. If the user is logged in as a seller, he should be able to see the add/edit/delete product form and the account type should be displayed.


# API Design 

Database objects
- User
    * Email, name, password, address, saved credit card #, user type (customer, seller, admin)
- Products
    * Name, description, price, image (binary or base64 encoded), stock, categories
- Cart entry
    * User ID, product ID, quantity
- Order history
    * User ID, array of product IDs, date of order, status (pending/shipped)
    
Using MongoDB

API
```
 /users
    - /login: login to existing account
        POST {email, password}
    - /register: create new account
        POST {email, name, password, user type}
    - /ban: admin only
        POST {user id, ban/unban (true/false?)}
    - /account: manage account details for logged in user
        GET: Returns {email, name, user type, CC#, address}
        UPDATE {new credit card #, new address, new password, new email}
    - /orderhistory: get past orders
        GET
        Returns [{date, [product]}] (array of date and array of product)
    - /sellerhistory: get sale history for all of user's products, seller only
        GET
        Returns [{product, total quantity sold}]
 /products
    - /create: create new product listing as seller or admin
        POST {name, description, price, image, initial stock, categories}
    - /search: filter products
        GET with query parameters: category, max price, min price, part of name
        Returns [product] containing same details as DB
    - /delete: remove product listing as seller or admin
        DELETE {id}
    - /update: update existing product listing
        UPDATE {name, desc, price, image, stock, categories}
 /cart
    - /add: add to cart for logged in user
        POST {id, quantity}
    - /remove: remove from cart for logged in user
        DELETE {id of cart item}
    - /list
        GET
        Returns [cart item] containing same details as DB
 /checkout: "processes payment", empties cart, creates record of transaction in order history
    POST {user id, credit card #, address}
 /admin
    - /orders: list all orders, admin only
        GET with optional query param ?userid="" to filter by user, ?shipped=true or ?shipped=false to filter by shipped status
        Returns [order history] (filtered as needed)
    - /dispatch: sets pending order status to shipped, admin only
        UPDATE {order ID, shipped status}
```

# Plan for Sprint 3
The plan for sprint 3 will be to add the missing tasks needed to implement in user story 2 in sprint 2 and to complete all tasks that are related to user story 3. The sprint 3 tasks have been separated into front end and back-end tasks in which each group of members will work on the front end and backend. The testing framework will also be chosen and the necessary testing will be done. 

Tasks that will be completed for user story 2 
- Adding the functionality for the seller to modify a product
- Adding the functionality for the seller to delete a product 
- Adding the functionality for the seller to add a product in to the store 

Tasks that will be completed for user story 3
- Design a page where the admin will able to see all the   products in the website and add/edit/delete product
- Forms for the admin to modify a product. account, order and add a product, account, order 
- Implement the functionality that would add a product to the cart 
- Implementing page for the cart
- Implementing the add account, add order, add products functionality for the admin 
- Adding the modify account, modify order, modify products functionality for the admin
- Adding the delete account, delete order, delete products functionality for the admin
- Design a page where the admin will be able to see all the orders that have been processed in the website.
- Design and implement a page where admin will be able to see all the accounts that are registered in the website and modify any account details or delete any account. 
