# Use Case Diagram

![usecase diagram image](images/usecase.png)

# Extended User Story:

## Irfanul Haque Sajid's Part

### Product Categories:

**Use Case Name**: Explore all categories of product

**Actor**: User

**Description**:
- View all categories of products (new, used, swappable)
- View products details

**Exception**:
- Required page not found
- Database error

**Precondition**:
- URL of “products” hyperlink page

**Postcondition**:
- Selected a product category and proceed to view details


### Add To Cart:

**Use Case Name**: Add products to the cart

**Actor**: User

**Description**:
- View all categories of products (new, used, swappable)
- Add products to the cart
- Edit orders from the cart

**Exception**:
- Required page not found
- Email Password not matched
- Server crashed

**Precondition**:
- Visit Mediart E Shop products page
- Register as a new user first
- If registered then just login

**Postcondition**:
- Successful: Products added to the cart successfully
- Unsuccessful: Stay on the same page, don’t add any products to the cart by showing an error message.


## Shadman Ahmad Abeer's Part

### Used Products:

 **Use Case Name**: usedProducts

 **Actor**: User, Admin, System

 **Description**:

  - View all used products
  - View used product details

 **Exception**:

  - Required page not found
  - Database error
  - Product not available
  - Disconnection of internet

 **Precondition**:

  - “used products” URL must be hyperlinked

 **Postcondition**:

  - All used products and it’s details will be available


### Swap Products:

 **Use Case Name**: SwapProduct

 **Actor**: User, Admin, System

**Description**:

  - View all swap products
  - View swap product details

**Exception**:

  - Required page not found
  - Database error
  - Product not available
  - Disconnection of internet

**Precondition**:

  - “swap products” URL must be hyperlinked

**Postcondition**:

  - All swap products and their details will be available

### New Products:
**Use Case Name**: NewProduct

**Actor**: User, Admin, System

 **Description**:

  - View all new products
  - View new product details

 **Exception**:

  - Required page not found
  - Database error
  - Product not available
  - Disconnection of internet

**Precondition**:

  - “new products” URL must be hyperlinked
 **Postcondition**:

  - All new products and their details will be available

## Mushfiq Parvez's Part
### Use Case Name: Make New Admin

**Actor**: Administrator

**Description**:

- Log in as an administrator.
- Navigate to the admin panel.
- Create a new admin user with appropriate permissions.

**Exception**:

- Required page not found.
- Authentication failure (username/password not matched).
- Server issues preventing user creation.

**Precondition**:

- Administrator must be logged in.

**Postcondition**:

- Successful: A new admin user is created.
- Unsuccessful: Stay on the same page, displaying an error message.

---

### Use Case Name: Manage All Products

**Actor**: Administrator

**Description**:

- Log in as an administrator.
- Access the admin panel.
- Navigate to the product management section.
- View, edit, add, or delete products as needed.

**Exception**:

- Required page not found.
- Authentication failure (username/password not matched).
- Server issues affecting product management.

**Precondition**:

- Administrator must be logged in.

**Postcondition**:

- Successful: Products are managed as per the administrator's actions.
- Unsuccessful: Stay on the same page, displaying an error message.

---

### Use Case Name: Manage All Orders

**Actor**: Administrator

**Description**:

- Log in as an administrator.
- Access the admin panel.
- Navigate to the order management section.
- View, process, or update orders as needed.

**Exception**:

- Required page not found.
- Authentication failure (username/password not matched).
- Server issues affecting order management.

**Precondition**:

- Administrator must be logged in.

**Postcondition**:

- Successful: Orders are managed as per the administrator's actions.
- Unsuccessful: Stay on the same page, displaying an error message.


## Mila Afrin's Part

### Use Case: Register

**Actor**: User

**Description**:

- Allows a user to register an account.
- User provides User Name, User Mail, User Pass, Confirm Pass, Phone No, and Gender.
- System creates a new user record in the Users table.

**Exception**:

- User provides incomplete or invalid information.
- User already exists with the same User Mail.
- Database error during user creation.

**Precondition**:

- User must access the registration page.

**Postcondition**:

- User account is created in the Users table.

---

### Use Case: Login

**Actor**: User

**Description**:

- Allows a user to log in with their credentials.
- User provides User Mail and User Pass.
- System verifies the credentials against the Users table.

**Exception**:

- Invalid credentials.
- User account is locked.
- Database error during login verification.

**Precondition**:

- User must access the login page.

**Postcondition**:

- User is logged in if credentials are valid.

---

### Use Case: Update Profile

**Actor**: User

**Description**:

- Allows a user to update their profile information.
- User can update User Name, User Mail, Phone No, and Gender.
- System updates the User's record in the Users table.

**Exception**:

- User provides invalid information.
- User tries to change User Mail to an existing one.
- Database error during update.

**Precondition**:

- User must be logged in.

**Postcondition**:

- User's profile information is updated in the Users table.

---

### Use Case: Reset Password

**Actor**: User

**Description**:

- Allows a user to reset their password.
- User provides User Mail for password reset.
- System sends a password reset link or code.

**Exception**:

- Invalid User Mail.
- Email delivery failure.

**Precondition**:

- User must access the password reset page.

**Postcondition**:

- User receives a password reset link or code.

---

### Use Case: Admin Access

**Actor**: Admin

**Description**:

- Allows an admin to access and manage user accounts.
- Admin can view, edit, or delete user records in the Users table.

**Exception**:

- Unauthorized access.
- Database error during operations.

**Precondition**:

- Admin must be authenticated and authorized.

**Postcondition**:

- User records may be modified in the Users table.

---

### Use Case: System Maintenance

**Actor**: System

**Description**:

- Allows the system to perform maintenance tasks on user accounts.
- This includes tasks like disabling or locking accounts, enforcing password policies, etc.

**Exception**:

- None specified.

**Precondition**:

- System maintenance tasks are scheduled or triggered.

**Postcondition**:

- User accounts are updated as needed in the Users table.




## Mehedi Hasan's Part 

### Use Case Name: Add Accessories to Cart

**Actor**: User

**Description**:

- View accessories available in different categories (e.g., phone accessories, laptop accessories).
- Add accessories to the shopping cart.
- Edit the orders from the cart.

**Exceptions**:

- Required page not found: If the user attempts to access a non-existent page.
- Email and password not matched: If the user's login credentials are incorrect.
- Server crashed: If the server experiences technical difficulties.

**Precondition**:

- Visit the Mediart E Shop products page.
- Register as a new user if not already registered.
- Log in with valid credentials.

**Postcondition**:

- Successful: Accessories added to the cart successfully.
- Unsuccessful: Stay on the same page, displaying an error message, and no items added to the cart.

# Sequential Diagram

## Diagram By Irfanul Haque Sajid 
![Irfanul Haque Sajid's Part](images/sajid-seq.png)
## Diagram By Shadman Ahmad Abeer
![Shadman Ahmed Abeers part](images/abeer_sqD.jpg)
## Diagram By Mushfiq Parvez
![Mushfiq Parvez's part](images/seq%20parvez.png)
## Diagram By Mehedi Hasan
![Mehedi Hasan's Part](images/mehedi%20seq.png)
## Diagram By Mila Afrin
![Mila Afrin's part](images/Mila.jpg)

# Class Diagram
![class diagram image](images/class%20diagram.png)