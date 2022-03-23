## Acceptance test suites

User Story #1:

- #1 When a customer registers, we need to check that the customer should register by filling all the required fields. If the customer is registered successfully, a successful registration message should show.
- #2 When a customer registers, we need to verify that their email entered for the registration is valid (@). If the email is not valid, the customer should not be able to create a new account and an error message should be displayed.
- #3 When a customer registers, we need to verify that their email has not been already used by another existing account. If the email has already been used, the customer should not be able to create a new account with an existing email and an error message should be displayed.
- #4 When a customer logins, we need to verify that their email and password are correct. The two elements should be the same ones as entered by the customer when he creates a new account. If one of the elements are wrong, the customer should not be able to log in and an error message should be displayed.

User Story #2:
- #5 When a seller registers, we need to check that the seller should register by filling all the required fields. If the seller is registered successfully, a successful registration message should show.
- #6 When a seller registers, we need to verify that their email entered for the registration is valid (@). If the email is not valid, the seller should not be able to create a new account and an error message should be displayed.
- #7 When a seller registers, we need to verify that their email has not been already used by another existing account. If the email has already been used, the seller should not be able to create a new account with an existing email and an error message should be displayed.
- #8 When a seller logins, we need to verify that their email and password are correct. The two elements should be the same ones as entered by the seller when he creates a new account. If one of the elements are wrong, the seller should not be able to log in and an error message should be displayed.
- #9 When a seller logins, we need to verify that he is a seller by checking if their account is a type of seller. If the user is logged in as a seller, he should be able to see the add/edit/delete product form and the account type should be displayed.



## Database and API Design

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

    - /sellerhistory: get sale history for all of the user's products, the seller only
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