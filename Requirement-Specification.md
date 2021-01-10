# Software Requirements Specification
## For Reframery Community Currency

Version 2.0<br> 
Prepared by Team Aquafina <br>
Weijie Liang - 400180358<br>
Kexin Liu - 400138024<br>
Shanghong Shen - 400054943<br>
Liyang Wang - 001427336<br>
Fang Ye - 400273067<br>
**Instructor** : Dr. Jacques Carette <br>
**Course** : COMPSCI 4ZP6 <br>
**Date** : 2020-11-18
  

Table of Contents
=================
* [Revision History](#revision-history)
* 1 [Introduction](#1-introduction)
  * 1.1 [Document Purpose](#11-document-purpose)
  * 1.2 [Work Scope](#12-work-scope)
  * 1.3 [Product Scope](#13-product-scope)
  * 1.4 [Definitions, Acronyms and Abbreviations](#14-definitions-acronyms-and-abbreviations)
  * 1.5 [References](#15-references)
  * 1.6 [Document Overview](#16-document-overview)
* 2 [Product Overview](#2-product-overview)
  * 2.1 [Product Perspective](#21-product-perspective)
  * 2.2 [Product Functions](#22-product-functions)
  * 2.3 [Stakeholders](#23-stakeholders)
  * 2.4 [Product Constraints](#24-product-constraints)
  * 2.5 [User Characteristics](#25-user-characteristics)
  * 2.6 [Assumptions and Dependencies](#26-assumptions-and-dependencies)
  * 2.7 [Apportioning of Requirements](#27-apportioning-of-requirements)
* 3 [Requirements](#3-requirements)
  * 3.1 [External Interfaces](#31-external-interfaces)
    * 3.1.1 [User Interfaces](#311-user-interfaces)
    * 3.1.2 [Hardware Interfaces](#312-hardware-interfaces)
    * 3.1.3 [Software Interfaces](#313-software-interfaces)
  * 3.2 [Functional](#32-functional)
  * 3.3 [Quality of Service](#33-quality-of-service)
    * 3.3.1 [Performance](#331-performance)
    * 3.3.2 [Security](#332-security)
    * 3.3.3 [Reliability](#333-reliability)
    * 3.3.4 [Availability](#334-availability)
  * 3.4 [Compliance](#34-compliance)
  * 3.5 [Design and Implementation](#35-design-and-implementation)
    * 3.5.1 [Installation](#351-installation)
    * 3.5.2 [Distribution](#352-distribution)
    * 3.5.3 [Maintainability](#353-maintainability)
    * 3.5.4 [Reusability](#354-reusability)
    * 3.5.5 [Portability](#355-portability)
    * 3.5.6 [Cost](#356-cost)
    * 3.5.7 [Deadline](#357-deadline)
    * 3.5.8 [Proof of Concept](#358-proof-of-concept)
* 4 [Verification](#4-verification)
* 5 [Appendixes](#5-appendixes)

## Revision History
| Version | Date    | Reason For Changes  | 
| ---- | ------- | ------------------- | 
|1.0    | Oct 19, 2020 | Initial Requirement Documentation Completion|
|2.0    | Nov 19, 2020 | Improve the requirements after the detail design |
|3.0    | Jan 9, 2021 | Improve the requirements after the implementation for the prototype 2  |

## 1. Introduction
### 1.1 Document Purpose
This requirement document is for the final year capstone project which is being developed by the team Aquafina. The purpose of this document is to present a detailed description of a new webpage application that acts as a community currency wallet and a marketplace for the client of the project - the team Reframery. It will mainly explain the purpose of this web application, the user interfaces, and the specific functions of the web application. It also explains the constraints of this application and the expected software quality. This document is intended for the designers, developers and testers in team Aquafina and team BlockchainBoyz. It is also for the stakeholders of the application, and the detailed stakeholders are described in section 2. 

### 1.2 Work Scope 

**The Current Situation**

The client plans to create a community currency based on blockchain technology and its corresponding marketplace to help individuals and to improve the local economy. The team Aquafina is responsible to develop a new webpage application with a wallet to manage the community currency and a marketplace where people can trade the items using the community currency in their wallet. Team Aquafina will work on the frontend of the community currency(wallet), and the backend of the community currency based on blockchain technology will be developed by team BlockchainBoyz from the course 4ZP6. For the marketplace part, both the frontend and backend will be developed by the team Aquafina. The two teams need to work closely to design the blockchain backend APIs for the webpage application to manage the community currency.     

**The Context of the Work**

  * The webpage application is being developed as a final-year capstone project for the clients. 
  * The final product can be used in a portfolio for employment.
 

### 1.3 Product Scope

The Reframery Community Currency(RCC) is a webpage application where people can trade their items including products, service, and expertise using virtual community currency. Users can add their items in three different categories, and update the detailed items information in different categories. Users also can search the items that they need to purchase and make the transactions. The system will record the transactions history for each user and keep track of the balance of their currency. The administrator of the webpage application can take currencies from the pool from blockchain backend, and send it to a validated RCC user. The RCC system aims to integrate the virtual currency based on blockchain technology and the marketplace application. Thus, the integration of the webpage application with the blockchain backend system is also considered in the scope of this product.  

This webpage application will help diverse individuals and small business to start and improve their commercial activities in their social network and improve their personal life. People who already have or are intended to have their own small business will engage in the community well and make their potential contribution to local economy. Thus, it will also play a positive impact on the community economy during the global economic stagnation. Moreover, the web application can also help the Reframery team to fulfill their mission, and they can improve their consulting and training service for their client based on the data in the marketplace system. 


**Use Case Diagram**

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/use_case_diagram.jpg)

**Product Use Case(PUC) Table**
| PUC No.| PUC Name |Actors |
| ---- | ------- |------- |
| 1 | View Items |User, Administrator |
| 2 | Registration| User |
| 3 | Login | User, Administrator | 
| 4 | User Profile Update | User, Administrator |
| 5 | User Management | Administrator |
| 6 | Add Sub-category |User |
| 7 | Delete Sub-category  | User |
| 8 | Add Item |User | 
| 9 | Delete Item | User | 
| 10 | Update Item | User |
| 11 | Query Item/Order history / Currency Balance /Transaction History| User|
| 12 | Make Purchase | User |  

**Individual Product Use Cases(PUCs)**
| PUC No.1| View Items |
| ---- | ------- |
| Description| A user/administrator can view a list of items on the home page. This information is stored in a database |
| Preconditions| A list of items exists in the database |
| Procedure| 1. The user/administrator visits the home page and views the items on the home page<br> 2. The user/administrator can search items by entering keywords <br> 3. The user/administrator is directed to the search page <br> |
| Postconditions| none |


| PUC No.2| Registration |
| ---- | ------- |
| Description| To buy and sell items in the application, a user needs to create an account.  |
| Preconditions|  none|
| Procedure| 1. The user requests to create a new account <br> 2. The user enters in the email address, user name, and password, and choose community, then submits the form<br>  3. The server stores the information in the database and redirects the user to the login page<br>  |
| Postconditions| A new user account has been created |

| PUC No.3| Login |
| ---- | ------- |
| Description| A user/administrator can log in with the user email and password to become an authorized user/administrator   |
| Preconditions|  The user/administrator is registered|
| Procedure|1. A user/administrator visits the home page and goes to the login page<br> 2. The user/administrator enters a email address and a password, and chooses if he/she is an administrator, then submits the form<br> 3. The backend checks the user information and verifies the user id <br> 4. The user becomes an authorized user, and goes to the user-only page or administrator-only page |
| Postconditions| The user can perform functions as a User or an Administrator |

| PUC No.4| User Profile Update |
| ---- | ------- |
| Description| A user can update their account details and the update details are stored in the database  |
| Preconditions|  The user/administrator is registered and has logged in |
| Procedure| 1. The user requests the Edit User Account page<br> 2. The backend presents a new page<br> 2. The users change the user information, such as user name, password, address,   displayed in the corresponding field<br> 3. The user submits the page back to backed<br> 4. The backed updates the information in the database <br> 5. The user is redirected to the home page<br> |
| Postconditions| The user information is updated in the database|

| PUC No.5| User Management|
| ---- | ------- |
| Description| A administrator can view all users in the system, validate the user's request for getting the initial currency from the pool, update a specific user's balance, create a admin user, promote a admin to a manager |
| Preconditions| The administrator is logged in  |
| Procedure|  1. The administrator is on the admin pages <br> 2. The administrator views the users information in different groups by choose the corresponding menus in the sidebar<br> 
3. The administrator clicks the validate button in the awaiting validation list(User requests) or clicks addBalance/deductBalance button to update the user balance <br>   
 4. The User receives a confirmation about the validation and a 25 community currency dollars (RCC $25) is saved in the user's wallet  after the administrator validate the request
 or the user's balance is updated after the administrator clicking the  addBalance/deductBalance button <br>  5. The user's information is updated in database and the view in the admin pages is also updated after the administrator refresh the pages |
| Postconditions| The User can make a purchase using the currency in the user's wallet after the administrator validate the request; 
or the user wallet is updated |


| PUC No.6|Add Category| 
| ---- | ------- |
| Description| A user can add a category of Product, Service, Expertise in the User account|
| Preconditions|   The user is logged |
| Procedure| 1. The user clicks the Add button on the category page<br> 2. A window pops up and asks the user to choose a category type <br> 3. The user chooses a category<br> 4. A new category is added to the category page <br>  5. The user is redirected to the category page<br> |
| Postconditions| A new category is added to the user account and the database |

| PUC No.7|Delete Category|
| ---- | ------- |
| Description| A user can delete a category, the deleted category will be removed from the database |
| Preconditions|  The category must be empty |
| Procedure| 1. The user clicks the Delete button on the category page<br> 2. A window pops up and asks the user to confirm the deletion <br> 3. The user confirms the information  <br> 4. The deleted categories were removed from the database <br> 5. The user is redirected to the category page<br> |
| Postconditions| A category is removed from the user account and the database |

| PUC No.8|Add Item| 
| ---- | ------- |
| Description| A user also can add items in the three different categories respectively|
| Preconditions|   The user is logged in and the category is added |
| Procedure| 1. The user clicks the Add button on the item page<br> 2. A page with a form is pop up<br> 3. The user enters a product name and a price in the corresponding field<br> 4. The user submits the page back to backend<br> 5. The backed updates the information in the database <br> 6. The user is redirected to the item page<br> |
| Postconditions| A new item is added to the user account and the database |

| PUC No.9|Delete Item|
| ---- | ------- |
| Description| A user can delete an item in a category, the deleted item will be removed from the database |
| Preconditions|  after the category/item is added |
| Procedure| 1. The user clicks the Delete button on the category/item page<br> 2. The page pops up a message to ask the user to confirm the deletion <br> 3. The user confirms the information  <br> 4. The backed delete the item in the database <br> 5. The user is redirected to the category/item page<br> |
| Postconditions| The item is removed from the user account and the database |


| PUC No.10| Update Item |
| ---- | ------- |
| Description| A user can update the details of the items on the user account page. The update details are stored in the database  |
| Preconditions|  After the item is added |
| Procedure| 1. The user clicks the Edit button on the item page<br> 2. The backend sends a page with the item<br> 3. The users change the name and price displayed in the corresponding field<br> 4. The user submits the page back to backed<br> 5. The backed updates the information in the database <br> 6. The user is redirected to the item page<br> |
| Postconditions|  The details of the item is updated in the user account and the database |


| PUC No.11| Query Item/Order history / Currency Balance /Transaction History |
| ---- | ------- |
| Description| A user can view the currency balance, created items, and records of purchase, sales in the user account |
| Preconditions| The user is logged in and has been validated by an administrator  |
| Procedure| 1. The user goes to the home page <br>  2. The user clicks the My Wallet or My Items or My History in the side bar <br> 3. The currency balance or items or transactions' records will be shown in corresponding page <br> |
| Postconditions| none |


| PUC No.12| Make Purchase |
| ---- | ------- |
| Description| A user can place an order for an item(product, service, expertise)   |
| Preconditions| The user is logged in and has completed a search for the product to be purchased |
| Procedure| 1. The user clicks the Add to Cart button beside an item <br>  2. The item is added to the user's cart <br> 3. The user goes to the cart page<br> 4. The user clicks to choose the items that he/she want to buy<br> 5. The user clicks the Buy button<br> 6. The user is redirected to a payment page where will show the overall price and the user's wallet balance  7. If the user have enough balance, then the user can click the Place Order button <br> 8. A confirmation for the order is shown for the user<br> 9. After the user picking up the product or the service is done, he/she can confirm the transaction and the process of transaction is done | 
| Postconditions| The item is sold, and the item information and RCC balance is updated in the accounts of the buyer and seller |


### 1.4 Definitions, Acronyms, and Abbreviations

The acronyms and abbreviations in this document are listed below: 
| Acronym/Abbreviations | Meaning   |
| ---- | ------- | 
|   RCC   |    Currency Code for Reframery Community Currency     |
|    \$  |    Currency Symbol for Reframery Currency     |
|    DBMS  |    Database Management System     |
|    UI  |    User Interface     |
|    UX  |    User Experience     |
| FR | Functional Requirement |
| PUC | Product Use Case |
| API | Application Program Interface |


### 1.5 References
The following table shows the reference documents that are used in this document and shall be taken into account during software development.
| Title | Links   |
| ---- | ------- | 
|  Reframery   |    https://www.reframery.org/     |


### 1.6 Document Overview
The outline of this document is based on IEEE 830, and ISO/IEC/IEEE 29148, and the rest of the document contains the detailed specification for the e-commerce software. It is organized as follows: 

* Section 2: Product Overview

It provides a general description of the product perspective, user characteristics, constraints, and dependencies which will affect the e-commerce software and its requirements. Also, It provides a background for the product functions which are described in detail in Section 3 of this document. 

* Section 3: Requirements <br>

It describes the requirements for the external interfaces, functions, quality-related properties in detail, which enables designers to design the software and tests to test it to satisfy the requirements. 

* Section 4: Verification <br>

It provides the plan for verification approaches to qualify the software.
* Section 5: Appendixes <br>
No appendix is provided in this document. 

## 2. Product Overview

### 2.1 Product Perspective
The RCC is an electronic commerce software supporting product, service, and knowledge trade using the Reframery currency within a community. This system is expected to support several functions for both users(buyers and sellers) and the system administrator, and implement the client-server model.

The software must be available to users in target communities and it must work correctly in different operating systems, including Windows, Mac OS, Android, IOS, and Linux systems. 

### 2.2 Product Functions
The RCC will provide several functions:

a. users:
* Users are identified as buyers or sellers.
* Each user has a unique username, a non-restricted password, a non-restricted email address, and a physical address.
* Any person within a target community can sign up for a new user account.
* Users can access the platform and check their balance and transaction history.

b. currency:
* There is a common-pool fund, which contains the overall amount of currency to be assigned.
* Each user is originally assigned to own an amount of currency in their wallet.
* The amount of currency involved in each transaction will be recorded.

c. administrator:
* Administrator can validate the registration of users.
* Administrator can assign some amount of currency to users.
* Administrator can stop any suspicious transactions.
* Administrator can view the history of transactions.

d. products/service/expertise:
* Products/service/expertise in the marketplace will be originally listed by alphabetical order.
* Products/service/expertise can be searched by related descriptive keywords.
* Users(sellers) can register, edit and discard their selling products/service/expertise with detailed descriptions.
* All users can view the lists for products/service/expertise using filters.
* The system will record purchase/selling history of products/service/expertise.

### 2.3 Product Constraints
* Initial release can only allow a limited number of products/services/expertise in research results owing to restrictions by the database system.
* Initial release can only be supported on the Windows, Mac OS, Android, IOS, and Linux systems.
* The RCC can not work without Javascript support.
* The Internet connection is also another constraint. Since the app fetches data from the database over the Internet, a reliable internet connection is important to make our app behave functionally.

### 2.4 Stakeholders
* **The Instructor for 4ZP6**

Dr. Carette is the instructor for the Computer Science Capstone Project: COMP SCI 4ZP6. Dr. Carette designs the requirements and milestones and will mark all the required documents and project implementation.  

* **The Teaching Assistants for 4ZP6**

Ethan and Brendan are the teaching assistant for this course, and they will assistant Dr. Carette to mark the deliverables and help students by providing valuable suggestions and feedback.

* **The Client**

The team led by Dr. Benson Honig is the client of this project, and they found Reframery which provides entrepreneurship consulting and coaching services for diverse individuals to start new economic activities. Dr. Benson Honig is a professor of Degroote School of Business at McMaster University and the co-founder of Reframery and he will focus on how the product will achieve their team mission - supporting diverse individuals and communities. Dr. Ana Cristina Siqueira is also the co-founder of Reframery, and she will focus on the expected product interfaces and functions. Dr. Sandra Moraes and two students in their team did some research about community currency and they will focus on the technical solutions in this project. The client team will act as the administrator of the application and provide training for users to use the application.

* **The Aquafina**

The Aquafina is composed of five students enrolled in the Computer Science Capstone Project. They are Weijie Liang, Kexin Liu, Shanghong Shen, Liyang Wang, and Fang Ye. The team will be responsible for managing the project effectively and distributing tasks amongst the team members, including requirement gathering, documentation, designing, developing, and testing.

* **The BlockchainBoyz**

The BlockchainBoyz is composed of four students enrolled in the Computer Science Capstone Project, and they will be responsible for developing the blockchain backend. The BlcokchainBoyz need to design and implement the APIs for the wallet in RCC system.  

* **Administrator**

The Client will be the administrator of the Web application. The Administrator is responsible for the operation of the web application and users' management. Currently, the main functionality for administrator is to place currency for new users. However, more roles will be expected in future, such as granting admin permissions to different individuals. 


* **Users**

The target users can be divided into three groups of people: small business owners, diverse adult individuals who hope to commercialize their products, services, and expertise in their community network, and consumers who hope to engage in the RCC community. They can be buyers, sellers or both. The web application will be used in Canada, the USA, and Brazil in the first stage. Thus, most users are expected to have basic experiences using online transactions platforms. 

* **Hackers**

Users will have the RCC dollars in their personal accounts, and the RCC dollars can be used to trade valuable products and services in the transaction software. There may be some hackers accessing users' accounts, and making fraudulent transactions.

### 2.5 User Characteristics
There are three kinds of users of The RCC.
* Users(sellers): These users will access the system most frequently since they need to monitor any requests for products/service/expertise. They are supposed to provide information on their sales as detailed as possible. Since the majority of sellers have minimal technical knowledge, they may need intuitive navigation aids and simple page layouts. They also need notifications from the software when there are requests for their selling goods.
* Users(buyers): These users will access the system when they seek for products/service/expertise to satisfy their needs. Since the majority of buyers have minimal technical knowledge, they may need intuitive navigation aids and simple page layouts. They may require the function of searching using keywords to fastly identify related products/services/expertise for sales. They may also require a filter to sort the lists of goods.
* Administrator: They are responsible for maintaining the system of The RCC and will participate in software fixes, deployment, and regular maintenance.

### 2.6 Assumptions and Dependencies
**Assumptions**
* Users: We have assumed all users have access to their mobile phones and they are capable of operating basic functions of Windows, Mac OS, Android, IOS, and Linux systems. For example, they can install the app from the app store or the Internet and open it using their phones or laptops. After that, they can register a new account and then login with usernames and passwords.
* Providers: We assumed that the app store of Windows, Mac OS, Android, IOS, and Linux systems will allow our app to be installed by users.
* Scope of transaction: We assumed each user should only transact within their own community. 

**Dependencies**
* Framework: React and Phoenix will be used as the front-end and community back-end framework respectively.
* Database: A relational database such as PostgreSQL or MySQL will be used to store user information, product information, transaction information.
* Blockchain backend: The Web application will link to the blockchain program which is developed by the team BlockchainBoyz via the APIs to handle the currency fransfering. 

### 2.7 Apportioning of Requirements

Requirements that may be delayed until future versions of the system:
* It will have multiple language versions.
* It will be added support for visually impaired users.
* It will be added to the function of online customer service.  

## 3. Requirements
### 3.1 External Interfaces
#### 3.1.1 User interfaces
The user interface for the RCC project has been designed in the early-stage prototype by the client. The application shall inherit its functionality, allowing users to trade products and services using community currency. The user interface shall be simple and focus on usability. The user interface shall be compatible with any browser by which users can access the application.
The application should have the following user interfaces:

| ID | Interface   |Links to Design | Links to Code   |
| ---- | ------- |  ---- | ------- |
|   UIF1   |    Home page should include the navigation bar, sidebar, search bar, and lists of product/service/expertise.     |   [Component Tree](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#4-user-interface-components), 	   [Home Page Layout Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#home-page) | [WellcomePage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/WellcomePage.js),  [HomePage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/HomePage.js),  [Header Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/Header.js),  [Footer Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/Footer.js), [Sidebar Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/SideBar.js), [WellcomeComponent](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/WellcomeComponent.js), [ListItems Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/ListItem.js),  [Item Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/Item.js).  |
|   UIF2  |    Item details pages for a product/service/expertise, which should include the detail information, such as item name, price, address, description.    | [Item Details Page Layout Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#item-details-page) |    |
|   UIF3   |    Registration page for new users. The screen should require users to type in their preferred user name, password, email, and choose their community. Unregistered users cannot view the item details and the further steps.    |[Registration Page Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#registration-page) |  [RegisterPage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/RegisterPage.js) |
|   UIF4   |    A Sign in page for authenticating users. The screen should accept a user email address and password.     | [Component Tree](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#4-user-interface-components), | [SigninPage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/SigninPage.js)  |
|   UIF5   |    A page for user currency account will include currency balance, and currency transaction records.     | [My Wallet Page Layout Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#my-wallet-page) |    |
|   UIF6   |    A page for user to view the category and the list of items he/she create in the account in different sub-categories, buttons for creating and deleting a sub-category, buttons for create, edit and delete items are required.     |[My Item Page Layout Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#my-item-page) |    |
|   UIF7   |    Pages for creating items and editing items should include category, item name, image, price, inventory, description.     |  |    |
|   UIF8   |    User Profile page should display user personal information, such as user name, email, phone number address, real name, birthday, register time. The user also can update the personal information and delete the account.     |   [User Profile Page Layout Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#user-profile-page)  |[ProfilePage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/ProfilePage.js)			 |
|   UIF9   |    A page for purchase and sale records will include a list of purchase records and a list of sale records, they include order id, item information and order status.     |  |    |
|   UIF10   |     A page for a purchase details include order overview information, seller information and item details.     |  |    |
|   UIF11   |    A page for a sale details include order overview information, buyer information and item details.     |  |    |
|   UIF12   |     A page for buyers' shopping cart will include item name and price of product/service/expertise.    | [Shopping Cart Page Layout Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#shopping-cart-page) |    |
|   UIF13   |      A checkout page for buyers will include a list of items and the order summary.   | [Checkout Page Layout Design](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#checkout-page) |    |
|   UIF14   |      A payment page for buyers will include the buyer's current balance and the total price of the order|  |    |
|   UIF15   |    After finishing buying, the buyers are expected to access the order detail page.     |  |    |
|   UIF16   |     A feedback pages that user can enter the rating and description for the given order      | |    |
|   UIF17   |     Admin pages for administrators and manager user to create new administrator user, validate users and update user balance.   | [Component Tree](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#4-user-interface-components), |  [OverviewPage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/AdminOverviewPage.js),	 [AwaitingValidationPage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/AdminAwaitingPage.js), [UpdatedUserBalancePage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/AdminUpdateUserBalancePage.js), [ManagePage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/AdminManagePage.js), [CreateAdminPage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/AdminCreateAdminPage.js),  [ProfilePage](https://github.com/MacAquafina/reframery-frontend/blob/master/src/pages/AdminProfilePage.js), [CreateNewAdmin Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/AdminCreateNewAdmin.js),	[ListAdmin Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/AdminListAdmin.js),	 [ListAwaitingValidation Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/AdminListAwaitingValidation.js), [ListUpdateUserBalance Component](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/AdminListUpdateUserBalance.js),    [AdminSidebar](https://github.com/MacAquafina/reframery-frontend/blob/master/src/components/AdminSidebar.js)|
 



#### 3.1.2 Hardware interfaces
The RCC application is web-based and has no direct hardware interface. The webpage application runs on a web server hosted on enterprise hardware. 

#### 3.1.3 Software interfaces
* The application shall communicate with the internet.

The web application requires an internet connection to communicate with other users and make transactions. 
* The application shall communicate with the user and product database 

The transaction records and the Reframery records are needed to show in the webpage application for users. Thus, the data of users' information, product/service information, and transaction information shall be saved in a database. Considering the data in this project are relational, DBMS such as Postgres or MySQL is good for the product. DBMS is used as a communicator between the frontend and the backend using the message-based protocol and different interfaces will be provided base on the final development languages.  


### 3.2 Functional

#### User Facing Functions

| Functional  Req.   No.  | Name | Description | Input | Output | Constraints |  Links to Design| Links to Code|
| -------------- | -------------- | -------------- | -------------- | -------------- | -------------- |----|----|
| FR1 | user registration | new users submit a registration to admins  | username, email address, password | none | no duplicate username /email existing in the database, must be validated by admins | Modules: [M8](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#78-mis-for-user-signup-module) | Frontend Function: [registration function](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L56).        Backend API: |
| FR2 | user Signin | users can sign in with existing email /username and password | username /Email, password | user information | Matching user must exist in the database |Modules: [M7](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#77-mis-for-login-module)    |  Frontend Function:[signin function](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L34).        Backend API:|
| FR3 | user Deletion | users can be deleted | username/email | none | Matching user must exist in the database |  Modules: [M1](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#71-mis-for-user-module) | Frontend Function:[delete user function](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L133).        Backend API:  |
| FR4 | user Information update | users' information can be updated | updated user information | updated user information | Matching user must exist in the database |Modules: [M1](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#71-mis-for-user-module) |  Frontend Functions: [update user information function](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L90), [update user image function](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L113).        Backend API: |
| FR5 | users information query | users can query their saved information in database | user-id | user information | must be the valid user-id |Modules: [M1](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#71-mis-for-user-module) |  Frontend Functions: [get user](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L73), [get admins users](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L163), [get unvalidated users](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L178)        Backend API: |
| FR6 | category creation | users can create a custom category for knowledge, service, or product | category name, category type | category id | no existing category with the same name exists under the same type|Modules: [M2](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#72-mis-for-category-module) |  |
| FR7 | category delete | users can delete a category after creation | category id | none | existing category with the input id must exist |Modules: [M2](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#72-mis-for-category-module) |  |
| FR8 | category query | users can query their created categories | user-id | list of category information | must be the valid user-id |Modules: [M2](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#72-mis-for-category-module) |  |
| FR9 | item creation | users can create an item for sell under one of the existing categories | Item title, item details, item price, category id | Item id | no existing item with the same title exists in database |Modules: [M4](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#74-mis-for-item-module) |  |
| FR10 | item querying | users can query the items under their account | user-id | list of item ids | user id must be valid | Modules: [M4](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#74-mis-for-item-module) |  Frontend Function: [get an Item](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/itemActions.js#L108), [get newest items](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/itemActions.js#L119),  [get items in different category](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/itemActions.js#L130),       Backend API:|
| FR11 | item update | user can update their items after creation | Item id, updated item information | updated item information | existing item with the input id must exist|  Modules: [M4](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#74-mis-for-item-module) |  |
| FR12 | item delete | user can delete their items after creation | Item id | none | existing item with the input id must exist| Modules: [M4](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#74-mis-for-item-module) |  |
| FR13 | item search | user can query the database with keywords to get back a list of matching items | Searching keywords | list of item information | none |                  Modules: [M12](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#712-mis-for-search-module) |  |
| FR14 | item purchase | users (buyers) can send purchase requests for items | Item id, item quantity | purchase id | users must have sufficient balance in their account before the purchase| Modules: [M3](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#73-mis-for-order-module); [M5](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#75-mis-for-transaction-module)  |  |
| FR15 | balance querying | users can query the existing balance on their account | user-id | balance amount | none |Modules: [M6](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#76-mis-for-wallet-module) |  |
| FR16 | purchase confirmation | users (sellers) can confirm purchases made to their selling item and start operation | purchase id | none | none |Modules: [M9](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#79-mis-for-purchase-module) |  |
| FR17 | purchase completion | users (buyers) can confirm the purchase is completed | purchase id | none | users (buyers) must have sufficient balance in their wallet | Modules: [M9](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#79-mis-for-purchase-module) |  |
| FR18 | feedbacks submission | users (buyers) can leave a feedback to their completed purchases | purchase id, feedback | none | the purchases must be valid and completed | Modules: [M10](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#710-mis-for-feedback-module) |  |
| FR19 | feedbacks query | users can query the feedbacks for a specific item or a user | item id or user-id | a list of feedback | user id and item id must be valid | Modules: [M10](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#710-mis-for-feedback-module) |  |
| FR20 | community selection | upon successful registration, new users must choose a community from designated selections | community id, user id | none | users must not have the community property setup and are valid users | Modules: [M13](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#713-mis-for-community-module) |  |



#### Admin Facing Functions 
| Functional Req.  No. | Name | Description | Input | Output | Constrains | Links to Design| Links to Code|
| -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- |
| FR21 | balance update | admins can adjust any user's balance | user id, balance | none | must be valid user id| Modules: [M11](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#711-mis-for-admin-module); [M15](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules) |  Frontend Function:  [add credit to user](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/transactionActions.js#L11), [deduct credit from user](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/transactionActions.js#L26).        Backend API:   |
| FR22 | user validation | admins can validate new users' registrations | user-id | none | must be unvalidated users |  Modules: [M11](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#711-mis-for-admin-module)|   Frontend Function:  [validate a user](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L148)         Backend API: |
| FR23 |  Promote user to be admin  |admins can give a user the permission to be an administrator | user-id | update user information | must be a valid user |   Modules: [M11](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#5-modules),[MIS](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Design%20Document#711-mis-for-admin-module) |  Frontend Function: [update a admin nuser information function](https://github.com/MacAquafina/reframery-frontend/blob/df81dc3f3592487412b4d5385c3a94e46e7f0d24/src/actions/userActions.js#L90).        Backend API:|



### 3.3 Quality of Service
#### 3.3.1 Performance
| Quality Req. No. |  Description |
| -------------- | -------------- |
| QR1 | The system should be able to support 1000 simultaneous users. | 
| QR2 | The mean time to view a web page over a 56Kbps modem connection shall not exceed 3 seconds. | 
| QR3 | The mean time to download and view and whitepaper in PDF format for a 56Kbps modem shall not exceed 3 seconds. | 
 

#### 3.3.2 Security
| Quality Req. No. |  Description |
| -------------- | -------------- |
| QR4 | Login operation should be performed using transport layer security (HTTPS) to protect the private information of users. | 
| QR5 | All user ID and password information should be encrypted using one-way hash algorithms in the database. | 
| QR6 | Registration process should use CAPTCHA to prevent machine/robot brute force attacks. | 
| QR7 | All input fields should be validated for SQL injection scenarios and HTML reserved word scenarios. Input should be sanitized before sending them to the upstream systems. | 
| QR8 | There should be a well-defined password policy covering password change frequency, invalid attempts allowed, etc. |
| QR9 | Email authentication needed for user registration. |  


#### 3.3.3 Reliability 

| Quality Req. No. |  Description |
| -------------- | -------------- |
| QR10 | The probability of failure on demand (POFOD) of the application shall be 0.0001.| 



#### 3.3.4 Availability 

| Quality Req. No. |  Description |
| -------------- | -------------- |
| QR11 | The application should be available 99.999% of the times throughout the targeted region specified in **Distribution**. | 
| QR12 | All software upgrades, patches, and fixes should be done without shutting down the application. * There should be a disaster recovery environment to handle natural disasters.| 


### 3.4 Compliance 

* The layout should be developed according to **User Experience (UX) best practices** that seek to improve the user experience and optimize conversions, to stimulate the emotional connection. | 
* The layout should follow the standards suggested by **cartilha de Usabilidade do Projeto Padrões Brasil e-Gov (2019)** (the Usability Booklet of the Brasil e-Gov Standards Project). | 
* The requirement documentation should follow the IEEE standards **iso-iec-ieee-29148-2011**.| 

### 3.5 Design and Implementation

#### 3.5.1 installation
* The webpage application shall be viewable from Internet Explorer 4.0 or later, Netscape Navigator/Communicator 3.0 or later, and the America Online web browser version 3.0 or later.
* The system should be able to accommodate new products and product lines without major reengineering.
* The size of the installation package for the mobile application should be minimized considering the limited storage space in some devices.
* The application should support installation on Windows, Mac OS, Android, IOS, and Linux systems.

#### 3.5.2 Distribution 
* The application should fit the user needs in the region of Brasil, US, and Canada for the current project scope.
* The application should be able to fit the user needs from other regions, including some developing countries in Africa.

#### 3.5.3 Maintainability 
* The application will be developed and maintained by using the development tool React.
* The application should adopt standards-based integration for extensibility and scalability.
* Layers of code should be created, .css and .js code containers should be imported, and comments should be minimalist to keep the code clean and readable for future edit.
* All code artifacts should have proper documentation.
* All code components should be thoroughly tested and the test coverage should be more than 95%.

#### 3.5.4 Reusability 
* Programming best practices including modular programming and encapsulation should be adopted to reduce redundant coding.
* The functionality of selling products/services should be reused on selling skills/expertise.
* The functionality of viewing products/services for sale should be reused on viewing skills/expertise for sale.
* The functionality of the log-in/registration page for community users should be reused on the log-in/registration page for administrators.
* The functionality of displaying a drop-down list of competencies should be reused on display items in the virtual market place.
* Searching, sorting, and filtering algorithms should be reused on the functionalities of the application if applicable.

#### 3.5.5 Portability
* The application should be available to users on multiple operating systems.
* When switching to a device with a different operating system, the user should be able to use the application seamlessly on the new operating system with all previous data preserved.

#### 3.5.6 Cost
* 500 Canadian dollars for renting a server to host the web application is expected, and the client will have budget for the financial cost. 
* Labour cost will be covered as the course load of COMPSCI 4ZP6 at McMaster University.


#### 3.5.7 Deadline
The scheduled delivery date for the first release is early March 2021. The remaining time by the end of April 2021 should be used on the testing process and documentation.

#### 3.5.8 Proof of Concept
Further Discussion needed for this section


## 4. Verification
The verification activities should be performed upon the various requirements stated in Section 3, and the verification methods are depended on the properties of the requirements. Testing should be done in three different states: prototype 1.0, prototype 2.0 and final version. Moreover, internal and external testing should be done and a testing report is required for this application. For the prototype 1.0, the user interface requirements should be test using analysis methods. For prototype 2.0, all the functional requirements should be tested through unit testing and integration testing. In the final version, all the requirements for UI, functional and quality should be tested through system testing. 

The specific verification methods planned to verify the functional requirements are shown in the following table:

| Requirement Index| Requirement    | verification method | Acceptance Criteria  |
| ----------- | -------------- | ------------------- | --------- |
|      FR1    |  user registration  |       unit testing               |  can register successfully and the information will be saved in the database      |
|     FR2      |    user login      |         unit testing            |     can log in successfully after registration     |
|     FR3      |    user deletion      |         unit testing            |     user can not log in after the deletion     |
|     FR4      |    user information Update     |         unit testing            |     user information is updated for the database and login verification     |
|     FR5      |    user information Query     |         unit testing            |     show users information only when the user id is valid    |
|     FR6      |    category creation     |         unit testing            |     can view the categories in users pages    |
|     FR7      |    category delete     |         unit testing            |     update the list of category information in users pages and database     |
|     FR8      |    category query     |         unit testing            |     show the list of category information when the user id is valid    |
|     FR9      |    item creation    |         unit testing            |     show the item information correctly in users pages and database    |
|     FR10      |    item query    |         unit testing            |     show the list of item information in users pages    |
|     FR11      |    item update    |         unit testing            |     update the list of item information in users pages and database   |
|     FR12      |    item delete    |         unit testing            |     update the list of item information in users pages and database   |
|     FR13      |    item search   |         unit testing            |     show the list of item information matching the keyword in home pages   |
|     FR14      |    item purchase   |         integration testing             |     show purchase requests correctly in users account   |
|     FR15      |    balance query   |         integration testing             |     show the records of purchase, sales, and RC correctly in users account  |
|     FR16      |    purchase confirmation  |         integration testing             |    show purchase information correctly in users account   |
|     FR17      |    purchase completion  |         integration testing             |   item information the RC dollars in both seller and buyer accounts are shown correctly, database information is updated    |
|     FR18      |    feedbacks submission  |         integration testing             |   show the feedback for the item in item details page after a buyer leave a feedback   |
|     FR19      |    feedbacks query  |         integration testing             |  show the list of feedbacks related to the user id  or item id |
|     FR20      |    community selection  |         integration testing             |   show the correct community in a user's home page after the user sign in    |
|     FR21      |    balance update  |         integration testing             |  the administrator can take virtual currency from the pool(based on blockchain backend) and send it to a user    |
|     FR22      |    user validation  |         integration testing             |  the administrator can get the request from a new user and validate the request   |  
|     FR23      |    Promote user to be admin  |         integration testing             | the user get the permission as an administrator after the usered is promoted to be admin  | 

## 5. Appendixes
No appendix is needed since all the requirements are included in the content of this document.  

## References
[1] jam01/SRS-Template. Retrieved Oct. 18, 2020, from https://github.com/jam01/SRS-Template.<br>

[2] Software Requirements Specification (SRS). Retrieved Oct. 18, 2020, from https://www.c-sharpcorner.com/article/software-requirements-specification/.<br>

[3] NathanCoit/4GP6Capstone  Retrieved Oct. 18, 2020, from https://github.com/NathanCoit/4GP6Capstone/wiki/Requirements-Document. <br>

