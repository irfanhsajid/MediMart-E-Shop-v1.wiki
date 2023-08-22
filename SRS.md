## Software Requirements Specification for
# MediMart E-Shop Web Application

Prepared by: 

Irfanul Haque Sajid - 2013031042 

Shadman Ahmad Abeer - 2121835642
 
Md Musfikur Rahman Parvej - 2011954642 

Md. Mehedi Hasan Howlader - 2013749042 

Mila Afrin - 1922123642

.....................................................


North South University

**Software Engineering (CSE - 327)**




22 August 2023

***
# Chapter 1

# Introduction:


"MediMart E-Shop" is a dynamic online shop, designed to support and empower MBBS students throughout their academic journey, helping them with obtaining essential medical equipment and supplies. By providing the most convenient and reliable access to medical textbooks, instruments, and other items students may need, MediMart E-Shop aims to give the best online shopping experience


## 1.1 Purpose:


The central purpose of MediMart E-Shop is to establish a dedicated online marketplace that caters specifically to the needs of MBBS students. The journey of medical education is so hard,  and accessing the right materials should not add extra challenges throughout the path. So, MediMart E-Shop is designed to connect students with a wide range of medical supplies and equipment, including new, preowned, and even swapped ones. By offering user-friendly features such as a personalized dashboard, a search bar, and secure payment options, MediMart E-Shop aims to simplify the process of acquiring critical academic resources. 
In conclusion, MediMart E-Shop emerges as a connecting bridge between MBBS students and the resources they require for a successful academic journey. By establishing a reliable, user-friendly platform, we aspire to contribute to the academic growth and convenience of medical students. 


## 1.2 Intended Audience:


The intended audience includes developers, designers, project managers, stakeholders, and anyone involved in the software's development and deployment. It serves as a comprehensive guide to understanding the project's goals, functionality, and technical aspects.

## 1.3 Intended Use:
### 1.3.1 Developers:
Developers involved in the project can utilize this SRS to gain a comprehensive understanding of the project's goals, functionalities, and areas of emphasis. It will guide developers in identifying which aspects require more attention, potential areas for enhancement, and the possibility of integrating new features or functionalities in future updates.
### 1.3.2 Project Testers:
Project testers will leverage this SRS as a reference for testing the software according to predefined requirements. By referring to the SRS, testers will enhance the organization of testing efforts, aiding them in pinpointing specific functionalities to test and identifying potential errors or bugs.
### 1.3.3 Marketing Department:
The marketing department will utilize this SRS to comprehend the platform's features and capabilities. This understanding will enable them to create effective promotional strategies, highlighting the benefits of the "Medi Mart E-shop" to clients and users. The SRS will guide marketing efforts by outlining the unique selling points of the platform.


## 1.4 Product Scope:

Mainly this website will be able to handle almost all types of medical accessories majorly for medical students, hospitals, and researchers. We will build this very new concept idea project from scratch. This website will also contain various functionalities and features. This website will also be able to cut off the majority part of the suffering of medical students, researchers, and others.
The benefits of this web application:
* Users can easily buy books from the website.
* Users can easily buy medical accessories from the website.
* Users can easily buy human or animal body parts from the website.
* Users can easily borrow books from the website. (with conditions)
* Users can easily borrow medical accessories from the website. (with conditions)
* Users can easily borrow human or animal body parts from the website. (with conditions)
* Users can easily swap books from the website. (with conditions)
* Users can easily swap medical accessories from the website. (with conditions)
* Users can easily swap human or animal body parts from the website. (with conditions)
* Users can easily sell books from the website. (with conditions)
* Users can easily sell medical accessories from the website. (with conditions)
* Users can easily sell human or animal body parts from the website. (with conditions)
* Users can easily pay for anything using any type of payment gateway from the website.
* Users will get 24/7 customer support.

The objective of our web application is to:

* Help medical students and researchers to get medical elements and accessories easily. 
* Help medical students and researchers to get all types of medical books easily.
* Help hospitals to get medical elements and accessories easily.
* Help medical sellers and stores to sell medical elements and accessories easily. 
* Help medical students, researchers, and hospitals to swap or exchange their medical elements and accessories easily. 

Goals:
* To make medical accessories easier to it’s availability.
* Provide the best medical accessories to our clients.
* Provide possible all medical books to our clients.
* Medical sellers and stores can easily sell medical elements and accessories.

## 1.5 Risk Definition:

* For unstable network connection product pictures or details can be shown a bit late.
* Too many server requests are not controllable for the server.
* Too many users at the same time can cause server traffic.

***

# Chapter 2

## Overall description:

We are developing a web-based application, "MediMart E-Shop," to help MBBS students easily get their academic books and essential medical equipment. This platform aims to make a bridge between students and the providers offering new, used, and swappable items. With a user-friendly interface, students can explore categories, manage their cart, and securely submit payments. This is completely a new idea and we are going to implement this from scratch.



## 2.1 User Classes and Characteristics:

MediMart E-Shop, our user-centric web application, is designed to cater to the specific needs of MBBS students and make their academic journey smoother. This application is straightforward to use, making it accessible to all students.

* The user can be an MBBS student
* The user can be a preowned seeker
* The user can be a swapper
* The user can be an admin


## 2.2 User Needs:

So, basically, this website will mainly be used by medical students, researchers, and hospitals. If any of them need any type of medical accessories or books, they can easily get all of them from this website. Besides that, if any student, or researcher wants to swap or exchange their accessories or books with another, they will be easily able to do this. In fact, they can sell their not usable items at a good priceAlso, Medical stores and sellers can easily sell their products via this website. Sellers can feature multiple items at the same time to increase their sales and availability. Clients can easily review the products and give feedback.


## 2.3 Operating Environment:
The operating environment for the "Medi Mart E-shop" project is detailed below, including the supported operating systems, database systems, and platform technologies.
### 2.3.1 Operating System
The "Medi Mart E-shop" is designed to operate on a wide range of operating systems that support modern web browsing capabilities. The platform is compatible with the following operating systems:
* Windows (7, 8, 10, 11).
* macOS.
* Linux distributions.
Users can access the e-commerce platform using standard web browsers available on these operating systems, ensuring broad accessibility and usability.
### 2.3.2 Database
The database system was chosen for the "Medi Mart E-shop" is SQLite. SQLite is a lightweight, serverless, self-contained, and file-based database management system. It offers a suitable solution for managing the platform's data requirements, including product information, user profiles, and transaction records.
### 2.3.3 Platform and Framework
The development and deployment of the "Medi Mart E-shop" will be facilitated by the following platform and framework technologies:
* Frontend: HTML, CSS, JavaScript
* Backend: PHP
* Framework: Bootstrap
* Database: MySQL.

### 2.3.4 Web Browser Compatibility
The "Medi Mart E-shop" is designed to be compatible with a wide range of modern web browsers. This includes but is not limited to:
* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari
* Opera
Ensuring compatibility with popular web browsers guarantees a seamless user experience across different devices and platforms.
## 2.4 Constraints:

**Technical Constraints:** These include limitations related to the technology stack, hardware, software platforms, and tools you can use to develop the e-shop.

**Budget Constraints:** This involves any financial limitations that might impact the resources available for development, such as funding for software licenses, hosting, and other expenses.

**Time Constraints:** These constraints specify the project's timeline and deadlines, which can impact the development process and the delivery of the final software.

**Resource Constraints:** These encompass limitations on the availability of skilled personnel, hardware, software, or any other resources needed for the project.

**Performance Constraints:** These involve specifying performance expectations such as response times, data processing speeds, and system scalability.

**Security Constraints:** If the e-shop deals with sensitive data, security requirements and constraints related to data protection and encryption should be outlined.

**User Interface Constraints:** Any limitations or requirements related to the design, layout, and user experience of the e-shop's interface should be included.

**Operational Constraints:** These include any limitations related to the operational environment, such as the availability of internet connection, specific browsers, or device compatibility.
## 2.5 Assumptions:

* Users can read and write English.
* Users have devices that support internet service.
* Users have an internet connection.
* Users are familiar with the product order confirmation process.

***


# Chapter 3

# Requirements:

## 3.1 Functional Requirements

**1. ProductCategory()**

Use Case: Viewing and Selecting Product Categories

User Story:
As a user, I want to explore different product categories (new, used, swappable) on the MediMart E-Shop platform,
so that I can easily find the type of medical equipment and supplies that suit my needs.

Confirmation:

* The user can access the "Product Categories" section from the homepage.
* The system will display the available categories: "New," "Used," and "Swappable."
* When the user selects a category, the system will display relevant products within that category.
* The user can filter and sort products based on preferences.
* The user can click on a product to view detailed information and make a purchase decision.


**2. NewProduct()**

Use Case: Will be able to work with new products


User Story:
As a user, I want to explore different types of new product categories on the MediMart E-Shop platform,
so that I can easily find or feature the type of new medical equipment, books, and supplies that suit my needs.

Confirmation:
*  Users can feature brand-new products.
*  Will show the image of the brand-new product from different angles.
*  Will show the necessary information about the brand-new product.
*  Will show the necessary contacts of the seller. 
*  Will be able to add the product to the cart directly.


**3. UsedProduct()**

Use Case: Will be able to work with used products

User Story:
As a user, I want to explore different types of used product categories on the MediMart E-Shop platform,
so that I can easily find or feature the type of used medical equipment, books, and supplies that suit my needs.

Confirmation:
*  Users can feature used products.
*  Will show the image of the used product from different angles.
*  Will show the necessary information about the used product.
*  Will show the condition of the used product.
*  Will show the necessary contacts of the seller. 



**4. SwapProduct()**

Use Case: Will be able to swap products.

User Story:
As a user, I want to swap different types of products on the MediMart E-Shop platform with one another,
so that I can easily swap different medical equipment, books, and supplies that suit my need with others.

Confirmation: 
* Users can feature the product, want to swap
* Will show the image of the used product from different angles.
* Will show the necessary information about the used product.
* Will show the condition of the used product.
* Will show the necessary contacts of the seller. 

**5. AddToCart()**

Use Case: Adding Products to Cart

User Story:
As a user, I want to be able to add selected products to my cart while browsing the MediMart E-Shop platform, so that I can collect the items I intend to purchase and proceed to checkout later.

Confirmation:
* The user will see an "Add to Cart" button next to each product.
* When the user clicks the button, the system will add the selected product to the user's shopping cart.
* The cart icon will display the number of items currently in the cart.
* The user can continue shopping and add more products to the cart.
* The user can view the contents of the cart at any time and review the selected items.
* The user can proceed to checkout by clicking the "Checkout" button from the cart page.



**6. UserOrderDetails():**

Use Case: Viewing Order Details

User Story: As a user, I want to view the detailed information of a specific order on the MediMart E-Shop platform,
so that I can review the items, quantities, total cost, and status of my order.

Confirmation:
* The user will log in to their account and access the order history section.
* The system will display a list of the user's past orders.
* The user can select the order they wish to view details for.
* The system will display the order details, including items, quantities, prices, and total cost.
* The user can see the order status (e.g., processed, shipped, delivered).
* If applicable, the user can find tracking information for shipped orders.
* The user can review all information related to the selected order.

**7. PaymentSubmission():**

Use Case: Submitting Payment for Orders

User Story:
As a user, I want to be able to submit payment for my selected items on the MediMart E-Shop platform,
so that I can complete the order and receive the medical equipment and supplies I need.

Confirmation:
* The user will proceed to the checkout page after adding items to their cart.
* The system will display a summary of the order, including items and total cost.
* The user can choose a preferred payment method (e.g., Stripe, bkash).
* The system will direct the user to the secure payment gateway.
* The user can enter payment details and confirm the transaction.
* The system will process the payment and generate an order confirmation.
* The user will receive an email confirmation with order details and payment receipt.
* The status of the order will be updated to reflect payment submission.

**8. UserDashboard():**

Use Case: Accessing User Dashboard

User Story:
As a registered user, I want to access my personalized dashboard on the MediMart E-Shop platform,
so that I can conveniently manage my profile, orders, and preferences.

Confirmation:
* The user will log in to their account using their credentials.
* Upon successful login, the system will direct the user to their user dashboard.
* The dashboard will display the user's profile information, including name and contact details.
* The user can navigate through different sections of the dashboard using intuitive menus.
* The dashboard will provide an overview of the user's recent orders and order history.
* The user can access specific functionalities, such as updating their profile information.
* The dashboard will offer options to edit shipping addresses and payment methods.
* The user can manage their saved items, wishlist, and shopping cart from the dashboard.
* The dashboard will enhance user convenience by offering quick access to various features in one place.

**9. ManageUserCart():**

Use Case: Managing User Cart

User Story:
As a user, I want to effectively manage the items in my cart on the MediMart E-Shop platform,
so that I can review my selections, make changes if needed, and proceed to finalize my purchases.

Confirmation:
* The user can view the contents of their cart by clicking the cart icon.
* The system will display a list of items in the cart, including images, names, and quantities.
* The user can adjust the quantity of an item or remove it from the cart.
* The user can view the updated total cost of the items in the cart.
**10. Admin Dashboard()**
Use Case: Accessing Admin Dashboard

User Story:
As an admin, I want to access the admin dashboard on the MediMart E-Shop platform,
so that I can efficiently manage various aspects of the platform and oversee its operations.

Confirmation:
* The admin will log in to their account using their credentials.
* Upon successful login, the system will direct the admin to the admin dashboard.
* The dashboard will provide an overview of key metrics and activities.
* The admin can navigate through different sections of the dashboard using intuitive menus.
* The dashboard will display real-time information about product listings, orders, users, and more.
* The admin can access specific functionalities, such as managing products, orders, and users.

**11. MakeNewAdmin():**

Use Case : set a registered user from general user to admin role.

User Story:  As an admin I want to add new admin, So that I can reduce my work load, and manage everything smoothly.
 
Confirmation:
* New admin should be a registered user first by signup
* New admin can perform all actions  like as an admin.


**12. ManageProducts():**
Use Case : managing all products

User Story:  As an admin I want to manage all products, so that our product listings remain upto date. 

Confirmation:
* Admin can create new product listing
* Admin can delete any product listing
* Admin can update any product information
* Admin  can manage product reviews. 

 
**13. ManageProduct():** 

Use Case : managing all orders.
 
User Story: As an admin, I want to manage all orders, so that I can track my product selling  and take any action regarding orders.


Confirmation:
* As an admin I can remove any order
* As an admin I can update any order query
* As an admin I can hold any order and edit delivery date/place for customer requirements

Through these functional requirements, MediMart E-Shop aims to enhance the user experience and give the best online shopping experience.

## 3.2 Non Functional Requirements

**Performance Requirements:**
The system must not accumulate high numbers of users without any fault.
Users must be able to signup as a new user to submit order and personalize his dashboard.

**Security Requirements:**
System will use secure database.
System will use valid payment methods. 

**Error Handling:**
 OS must handle expected or non-expected errors in ways that prevent loss in information and long downtime period.
***

# Appendices

## Appendix A

### Glossary

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**MBBS:** A Bachelor of Medicine, Bachelor of Surgery  is an undergraduate medical degree awarded by medical schools/colleges in countries that follow the tradition of the United Kingdom. It usually takes five to six years to complete this degree. [Source: wikipedia]

**bKash:** bKash (Bengali: বিকাশ) is a mobile financial service in Bangladesh operating under the authority of Bangladesh Bank as a subsidiary of BRAC Bank Limited. This mobile money system service company started as a joint venture between BRAC Bank Limited, and Money in Motion LLC. As a mobile financial service (MFS) provider in Bangladesh, bKash users can deposit money into their mobile accounts and then access a range of services.[Source: wikipedia]







