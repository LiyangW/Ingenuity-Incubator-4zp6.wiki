# Software Design Document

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
**Date** : 2021-01-13

# Table of Contents

- [Revision History](#revision-history)
- 1 [Introduction](#1-introduction)
  - 1.1 [Purpose](#11-purpose)
  - 1.2 [Objective and Content](#12-objective-and-content)
- 2 [Anticipated and Unlikely Changes](#2-anticipated-and-unlikely-changes)
  - 2.1 [Anticipated Changes](#21-anticipated-changes)
  - 2.2 [Unlikely Changes](#22-unlikely-changes)
- 3 [Concepts](#3-concepts)
- 4 [User Interface Components](#4-user-interface-components)
- 5 [Modules](#5-modules)
- 6 [Traceability Matrix](#6-traceability-matrix)
- 7 [Module Interface Specification](#7-module-interface-specification)
  - 7.1 [MIS for User Module](#71-mis-for-user-module)
  - 7.2 [MIS for Order Module](#73-mis-for-order-module)
  - 7.3 [MIS for Item Module](#74-mis-for-item-module)
  - 7.4 [MIS for Transaction Module](#75-mis-for-transaction-module)
  - 7.5 [MIS for Feedback Module](#76-mis-for-feedback-module)
  - 7.6 [MIS for Search Module](#77-mis-for-search-module)
- 8 [SRS changes](#8-srs-changes)
- 9 [Dependency Diagram](#9-dependency-diagram)
- 10 [Significant Design](#10-significant-design)
  - 10.1 [Architectural Design](#101-architectural-design)
  - 10.2 [Modules Design](#102-modules-design)
- 11 [User Interface layout](#11-user-interface-layout)

## Revision History

| Version | Date       | Reason For Changes            |
| ------- | ---------- | ----------------------------- |
| 2.0     | 2021-01-13 | Fixed and updated to meet SRS |

## 1. Introduction

### 1.1 Purpose

The purpose of this document is mainly to define the module decomposition, UI/UX and module interface specification of the Reframery Community Currency web application. This document is intended for the instructor and teaching assistances for course 4ZP6, the client of the project, the team Aquafina and team BlockchainBoyz.

### 1.2 Objective and Content

To follow the software engineering principles, the first step to design the web application is to identify the anticipated changes and make some design decisions (unlikely changes). Based on the changes, We can decompose the system into individual modules. When decomposing the system, each anticipated change should have a separate module to hold the secret and each module should only have one secret considering the high cohesion. On the other hand, information hiding is also essential for web application development. Thus, each module should provide essential services as an interface for other modules. Based on the above rules, this document details the module decomposition of the web application, UI/UX design, and the secret and services each module should provide.

This document contains the following sections:

- Section 2 provides the anticipated changes and unlikely changes
- Section 3 provides the list of concepts pertaining to the problem and solution domain
- Section 4 provides the components of the user interfaces
- Section 5 provides a list of modules based on modular decomposition according to the anticipated changes, unlikely changes and concepts.
- Section 6 provides the traceability matrices for tracking the requirements and anticipated changes
- Section 7 provides the detailed interfaces of each module
- Section 8 provides the changes that have been made for SRS after designing the web application in details
- Section 9 provides the use relationship between all modules
- Section 10 provides a list of significant design in some modules
- Section 11 provides a detailed UI design at the level of individual pages

## 2. Anticipated and Unlikely Change

### 2.1 Anticipated Changes

| ID   | Changes                                                       | Rationale                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Links to SRS                                                                                                         |
| ---- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| AC1  | User Attribute                                                | Users are expected to provide more additional attribute information for functions to be developed when they register for a new account. For example, users can optionally input their age attribute in their registration step. We can specify each user into an age group, and provide product recommendations based on the characteristics of each age group. This change is expected to occur at the module of adding/querying/deleting/updating user information. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR2,FR3,FR4,FR5)    |
| AC2  | Category Attribute                                            | Users are expected to provide more additional attribute information for functions to be developed when they create a new category. Instead of only filling the category name and type, we can add more attributes to be filled while creating a new category. This can help developers further understand a new category. This change is expected to occur at the module of adding/querying//deleting/updating information for a category.                            | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR6,FR7,FR8)        |
| AC3  | Order Attribute                                               | We can add more attributes about users on a new order. For instance, we can add the time when users are free at their typed address or when they preferred to receive a call or message for their order information update. It can better enhance the user experience with our client. This change is expected to occur at the module of adding/querying/deleting/updating information for an order.                                                                  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR14)               |
| AC4  | Item Attribute                                                | Users are expected to provide more additional attribute information for functions to be developed when they create a new item. Instead of only providing item title, item details, item price and category id, we can add more attributes to be filled while creating a new item. This can help developers and buyers further understand a new item. This change is expected to occur at the module of adding/querying/deleting/updating information for an item.     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR9,FR10,FR11,FR12) |
| AC5  | Backend Interface Change                                      | Backend interface is expected to change for the change of user attribute, category attribute, order attribute as well as item attribute.                                                                                                                                                                                                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional                     |
| AC6  | Blockchain Currency Interface Change                          | As the change of attributes of backend data, we may modify the blockchain currency interface of this application accordingly. It will occur at the module of the wallet.                                                                                                                                                                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional                     |
| AC7  | Transaction Data                                              | The attributes of transaction data may change as well. We may add additional necessary attributes for data analysis or remove some unnecessary ones for improving system performance. The format of transaction data is also likely to change for the need of programming.                                                                                                                                                                                            | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR14)               |
| AC8  | Wallet Functionalities                                        | The functionalities of the wallet may change as well. We may add additional necessary functions on the wallet page for the need of clients.                                                                                                                                                                                                                                                                                                                           | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR15)               |
| AC9  | Login Method                                                  | Instead of using username/email and password for recognizing a specific user while they try to log in our web app, we may introduce more login verification for safety concerns. For instance, we can add a verified function to check if an account is being logged in by a human or a robot.                                                                                                                                                                        | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR2)                |
| AC10 | Register Method                                               | Instead of simply filling in the username, email address and password, we may make use of more additional functions such as filling verification codes to identify a real email address.                                                                                                                                                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR1)                |
| AC11 | Purchase Logic                                                | In our current requirement specification, sellers can confirm if a purchase is made to one of their selling items and sellers can confirm if their purchase is completed. But the logic of purchase is likely to change based on the efficiency of making a transaction or the needs of our clients. This will occur at the module of require/complete orders from sellers/buyers.                                                                                    | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR16, FR17)         |
| AC12 | Feedback Attribute                                            | We may modify the attributes of buyer feedback based on the demand of clients or the technical team. More adequate feedback can help clients or technical teams to understand the defect of the current system and maintain it efficiently.                                                                                                                                                                                                                           | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR18, FR19)         |
| AC13 | User Validation Logic by Administrator                        | In our current requirement specification, the admin can only validate users by basic information provided by them. It can not help the admin predict this account is going to be used by a valid user. More optimized user validation logic is expected in the future.                                                                                                                                                                                                | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR22)               |
| AC14 | User Status Change Logic by Administrator                     | In our current requirement specification, admin can only promote a user to be admin by updating user information. It can not help the admin predict this account is used by a valid user. More optimized user status change logic is expected in the future.                                                                                                                                                                                                          | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR22)               |
| AC15 | Searching Algorithm                                           | The selection of searching algorithm to be used can change based on the efficiency of compilation and the performance of the system. The functionality of the search filter and sorting the search result will be expected a change in the future.                                                                                                                                                                                                                    | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR13)               |
| AC16 | Community Data                                                | The attributes of community data may change as well. We may add additional necessary attributes for data analysis or remove some unnecessary ones for improving system performance. The format of community data is also likely to change for the sake of programming. It will occur at the module of adding/querying/deleting/updating information for a community.                                                                                                  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR20)               |
| AC17 | UI for product listings on homepage                           | number of items displayed, the size of thumbnail pictures, information provided as brief, and color schemes may subject to changes brought by changes in requirement specifications by the client or different supporting environment of browsers.                                                                                                                                                                                                                    | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC18 | Background photo and slogan on homepage                       | As an eye-catching component to attracting customer attention, the background photo and slogan may subject to changes in the marketing strategies of the client.                                                                                                                                                                                                                                                                                                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC19 | UI for product specification page                             | layout of necessary pieces of information, including name, price, address and description may subject to changes, as requested by our client. These changes include the order of information displayed, the way to create emphasis and layers, and the amount of information.                                                                                                                                                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC20 | UI for purchase unit embedded into product specification page | The designs of call-to-action buttons may subject to changes to enhance user experience                                                                                                                                                                                                                                                                                                                                                                               | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC21 | UI for user registration page                                 | The layout and design for input fields of username, password, email address, community location and option for administrator log-in may subject to changes to enhance user experience                                                                                                                                                                                                                                                                                 | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC22 | UI for log-in page                                            | The layout and design for input fields of user email address and password may subject to changes                                                                                                                                                                                                                                                                                                                                                                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC23 | Layout of transaction records                                 | number of transactions displayed on each section, the amount of information displayed for each item, and the layout of transactions may subject to changes                                                                                                                                                                                                                                                                                                            | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC24 | Layout of shopping cart                                       | visual design of the shopping cart, the number of items displayed per page, the amount of information displayed for each item, button designs associated with each item, the design of call-to-action button for check-out may subject to changes as requested by the client                                                                                                                                                                                          | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC25 | UI for creating and editing items                             | The visual organization of input fields may change, according to the request made by the client                                                                                                                                                                                                                                                                                                                                                                       | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC26 | UI for user profile page                                      | the visual organization of user personal information may submit to changes                                                                                                                                                                                                                                                                                                                                                                                            | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC27 | UI for transaction history page                               | the visual organization of the list of sales and purchase records may subject to changes. Possible changes include adjusting the number of records being displayed, adjusting the amount of related information attached, and the position of visial layers or emphasis.                                                                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC28 | UI for admin page                                             | The admin page will hold the overview of financial information of normal users, and the functionality of approving or rejecting requests. Potential changes include the visual layout of the overview and user experience (UX) of approving and rejecting requests                                                                                                                                                                                                    | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC29 | UI for sales details                                          | The visual organization of sales details may subject to changes, including overview information, buyer information and item details.                                                                                                                                                                                                                                                                                                                                  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC30 | UI for purchase details                                       | The visual organization of sales details may subject to changes, including overview information, seller information and item details.                                                                                                                                                                                                                                                                                                                                 | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |

### 2.2 Unlikely Changes

| ID  | Changes             | Rationale                                                                                                                                                                                                      | Links to SRS                                                                                           |
| --- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| UC1 | Developing Tools    | We have decided to use React as our developing tool for this project. It is a perfect fit for our front-end design. And we also decided to use DJANGO for our back-end design and Postgresql for the database. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#353-maintainability |
| UC2 | Cost                | The cost for this project should be reasonable and less than a thousand dollars, due to the tight budget of our client. We need to understand the unchanged maximum boundary of the cost.                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost            |
| UC3 | Software Developers | Our team members are fixed and no more developers are expected to join in this moment.                                                                                                                         | NA                                                                                                     |
| UC4 | Project Form        | We are sure that our software is in the form of a web app.                                                                                                                                                     | NA                                                                                                     |
| UC5 | Project Goal        | The project goal is to introduce blockchain currency for transactions within specific communities in Canada, the US and Brazil.                                                                                | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#12-work-scope       |
| UC6 | Input/Output Device | Input: Keyboard; Output: Screen                                                                                                                                                                                | NA                                                                                                     |

## 3. Concepts

There are three main categories of concepts in this document. The first one is related to software quality and software engineering principles. The second one is related to the web application architecture and the last category of concepts is the specific algorithm and design details.

- Software Engineering concepts:

Usability, maintainability will be considered as the most important qualities when design the web application and anticipation of change is the key principle when decomposing the system.

- Web Application Architecture Concepts:

The web application consists of a front-end and a back-end. The front-end includes all the user interfaces that the user sees and interacts with within the browser, and the back-end stores and manipulates data. The front-end and back-end communicate through the REST API.

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/webArchitecture.png)
Figure 1. Web Application Architecture

- Algorithms and Design Details:
  The CRUD operations will be the basic manipulation in the back-end because all the data will store in a database. Except that, searching and sorting will be important items according to the requirement specification.

Table 3. A list of concepts related to the design

| No. | Concept                | Definition                                                                                                                                                                                                                                                                 | Run-time/Design time | Reference Links                                                                                                                                                                                                  |
| --- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| C1  | Usability              | The ease that a typical human user can use the web application                                                                                                                                                                                                             | Design time          | [Definition from Interaction design foundation](https://www.interaction-design.org/literature/topics/usability#:~:text=Usability%20is%20a%20measure%20of,deliverable%E2%80%94to%20ensure%20maximum%20usability.) |
| C2  | Maintainability        | The ease to modify the web application after the initial release. To promote maintainability, modularity and information hiding is very important principles when decomposing the system                                                                                   | Design time          | [Wikipedia Definition](https://en.wikipedia.org/wiki/Maintainability)                                                                                                                                            |
| C3  | Anticipation of Change | Design for change is the most important technique for module decomposition because software requirements might change during the implementation or after the software has released. Anticipating changes can help keep future costs low.                                   | Design time          | [Definition from a website](https://www.d.umn.edu/~gshute/softeng/principles.html)                                                                                                                               |
| C4  | Information Hiding     | Encapsulate changeable design decisions as implementation secrets within module implementations, and implementation secrets are hidden to clients and they can by changed if they do not affect the interface.                                                             | Design time          | [Definition from website](https://www.sciencedirect.com/topics/computer-science/information-hiding)                                                                                                              |
| C5  | High Cohesion          | Each module should only have attributes and methods related to the central job that the module focus on                                                                                                                                                                    | Design time          | [Definition from website](https://www.educative.io/edpresso/definition-high-cohesion)                                                                                                                            |
| C6  | Low Coupling           | Each module does not depend on other modules strongly. Any change within the module will not impact the other modules if the interfaces between them do not change                                                                                                         | Design time          | [definition from Wikipedia](<https://en.wikipedia.org/wiki/Coupling_(computer_programming)>)                                                                                                                     |
| C7  | REST API               | The REST stands for REpresentational State Transfer. It defines a set of rules for creating Web Services. In the client-server communication, REST APIs can create an object of the data requested by the client and send the values of the object in response to the user | Run time             | [definition from RedHat](https://www.redhat.com/en/topics/api/what-is-a-rest-api)                                                                                                                                |
| C8  | Category               | The Category in this web application includes product, service, competence currently. More categories or subcategories in each category might be added in the future                                                                                                       | Design time          | NA                                                                                                                                                                                                               |
| C9  | Community              | The communities in this web application include Canada, the USA and Brazil currently. More communities might be added in future                                                                                                                                            | Design time          | NA                                                                                                                                                                                                               |
| C10 | CRUD operation         | CRUD is the acronym for the four functions: create, read, update and delete, which are considered as the basic functionalities of a persistent storage application.                                                                                                        | Design time          | [definition from Wikipedia](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)                                                                                                                       |
| C11 | Search Filter          | Search filter is an attribute that the user can refine the search results by some restricted condition                                                                                                                                                                     | Design time          | NA                                                                                                                                                                                                               |

## 4 User Interface Components

Considering the anticipated changes for UI/UX and the maintainability of the web application, UI components are decomposed in the way shown in the following figure. The sample layout for some UI is shown in section 11.

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/ui_component_tree_diagram.jpg)

Figure 2. Front-end Components Tree

## 5 Modules

Table 4. A list of modules and their secrets

| Module      | ID  | Secret                                                                                      | Interface                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Anticipated Change                    |
| ----------- | --- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| User        | M1  | User info attribute implementation & Database Interaction                                   | searchAdminUsers(), searchUnvalidatedUsers(), getUser(email), createUser(email, username, password, communityName, phoneNumber, admin, manager, firstName, lastName, birthday, address, city, province, country, postcode), updateUser(email, username, password, communityName, phoneNumber, admin, manager, firstName, lastName, birthday, address, city, province, country, postcode), validateUser(email), uploadUserImage(email, imageURL), signin(email, password), deleteUser(email) | AC1, AC5, AC9, AC10, AC13, AC14, AC16 |
| Order       | M2  | Orders Info attribute implementation & Database Interaction                                 | createOrder(buyerID, sellerID, itemID, quantity, totalItemPrice, status), updateOrder(Order id, quantity, totalItemPrice, status, address, city, province, country, postcode, taxPrice, shipingTrackingNumber), getOrder(Order id), getOrdersOfBuyer(user id, limit,startingFrom, reversed), getOrdersOfSeller(user id, limit,startingFrom, reversed)                                                                                                                                       | AC3, AC5, AC11                        |
| Item        | M3  | Items Info attribute implementation & Database Interaction                                  | createItem(category, name, price, userId, image, stock, description, discount, subCategoryID), updateItem(id, category, name , price, image, stock, description, discount, subCategoryID), updateItemImage(id, id, imageURL), deleteItem(id), getItem(id), getNewestItems(limit,startingFrom), getItemsOfCategory(category, limit,startingFrom, reversed), getItemsOfUser(user id, limit,startingFrom, reversed), getItemsOfSubCategory(Subcategory ID, limit, starting from, reversed)     | AC4, AC5                              |
| Transaction | M4  | Transactions Info attribute implementation & Database Interaction                           | createTransaction(senderID, receiverID, creditUnit), getTransacton(id), getTransactonOfUser(user id, limit,startingFrom, reversed), getBalance(user id), deductBalanceToUser(adminID, userID, amount), addBalanceToUser(adminID,userID, amount)                                                                                                                                                                                                                                             | AC5, AC7, AC8, AC13                   |
| Feedback    | M5  | Feedbackend Info Attribute Implementation & Order Module Interaction & Database Interaction | createFeedback（itemID, userID, rating, description), getFeedbacksOfItem(itemID, limit, startingFrom, reversed), getAveRatingOfItem(itemID), getAveRatingOfUser(userID)                                                                                                                                                                                                                                                                                                                     | AC5, AC12                             |
| Search      | M6  | Search algorithm and data structure & Database Interaction & Item Module Interaction        | searchItem(filter, limit(int),startingFrom(int), reversed)                                                                                                                                                                                                                                                                                                                                                                                                                                  | AC15                                  |

## 6. Traceability Matrix

The traceability matrices between the requirements and the modules / UI components, and the anticipated changes and the modules are shown in the following tables.

Table 5. Trace Between User Interface Requirements and Components

| User Interface requirements | UI Components                                 |
| --------------------------- | --------------------------------------------- |
| UIF1                        | CP1, CP4, CP5, CP13                           |
| UIF2                        | CP14                                          |
| UIF3                        | CP6                                           |
| UIF4                        | CP7                                           |
| UIF5                        | CP1, CP2, CP10                                |
| UIF6                        | CP1, CP2, CP9, CP19, CP20                     |
| UIF7                        | CP9, CP21, CP22, CP23                         |
| UIF8                        | CP1, CP2, CP8                                 |
| UIF9                        | CP1, CP2, CP11                                |
| UIF10                       | CP1, CP2, CP24                                |
| UIF11                       | CP1, CP2, CP25                                |
| UIF12                       | CP1, CP2, CP15                                |
| UIF13                       | CP1, CP2,CP16                                 |
| UIF14                       | CP1, CP2, CP17                                |
| UIF15                       | CP1, CP2, CP11                                |
| UIF16                       | CP1, CP2, CP18                                |
| UIF17                       | CP1, CP12, CP26, CP27, CP28, CP29, CP30, CP31 |

Table 6. Trace Between Functional Requirements and Modules
| Functional Requirement | Module Name |
| ---- | ------- |
| FR1 | M1 |
| FR2 | M1 |
| FR3 | M1 |
| FR4 | M1 |
| FR5 | M1 |
| FR6 |M3 |
| FR7 | M3 |
| FR8 | M3|
| FR9 | M3 |
| FR10 | M3 |
| FR11 | M6 |
| FR12 | M4, M2|
| FR13 | M4 |
| FR14 | M2 |
| FR15 | M2 |
| FR16 | M6 |
| FR17 | M5 |
| FR18 | M4 |
| FR19 | M1, M4 |
| FR20 | M1 |
| FR21 | M1 |

Table 7. Trace Between Anticipated Changes and Modules / UI Components？

| Anticipated Changes | Modules /UI Components |
| ------------------- | ---------------------- |
| AC1                 | M1                     |
| AC2                 | CP19                   |
| AC3                 | M2                     |
| AC4                 | M3                     |
| AC5                 | M1-M4                  |
| AC6                 | M1-M4                  |
| AC7                 | M4                     |
| AC8                 | M4                     |
| AC9                 | M1                     |
| AC10                | M1                     |
| AC11                | M2                     |
| AC12                | M5                     |
| AC13                | M1, M4                 |
| AC14                | M1                     |
| AC15                | M6                     |
| AC16                | M1                     |
| AC17                | CP13                   |
| AC18                | CP5                    |
| AC19                | CP14                   |
| AC20                | CP24                   |
| AC21                | CP6                    |
| AC22                | CP7                    |
| AC23                | CP10                   |
| AC24                | CP15                   |
| AC25                | CP9                    |
| AC26                | CP8                    |
| AC27                | CP10                   |
| AC28                | CP27                   |
| AC29                | CP25                   |
| AC30                | CP24                   |

## 7. Module Interface Specification

### 7.1 MIS for User Module

#### Module

User

#### Uses

None

#### Syntax

##### Exported Constants

None

##### Exported Types

userObj = tuple of (email: string(unique), password: string(hashed), username: string(unique), phoneNumber: string, communityName: string, admin:𝔹, firstName: string, lastName: string, birthday: Date, userImage: string(url to s3 storage), validateStatus: 𝔹, validateTime: DateTime, manager: 𝔹, address: string, city: string, province: string, country: string, postcode: string)

##### Exported Access Programs

| Routine Name           | In                                                                                                                      | Out             | Exceptions                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- | --------------- | -------------------------------- |
| searchAdminUsers       |                                                                                                                         | S               | admin_not_found                  |
| searchUnvalidatedUsers |                                                                                                                         | S               | none                             |
| getUser                | string                                                                                                                  | userObj         | user_not_found                   |
| createUser             | string, string, string, string, string, boolean, boolean, string, string, Date, address, string, string, string, string | userObj         | ValueError                       |
| updateUser             | string, string, string, string, string, boolean, boolean, string, string, Date, address, string, string, string, string | userObj         | user_not_found, ValueError       |
| validateUser           | string                                                                                                                  | userObj         | user_not_found                   |
| uploadUserImage        | string, string                                                                                                          | userObj         | user_not_found                   |
| signin                 | string, string                                                                                                          | string, userObj | user_not_found, invalid_password |
| deleteUser             | string                                                                                                                  |                 | user_not_found                   |

#### Semantics

##### State Variables

S: set of userObj

##### State Invariants

None

##### Access Routine Semantics

searchAdminUsers():

- output: out := S such that (∃obj: S | (obj.admin == true) )
- exception: exc := ((∀obj: S | (obj.admin == false) => admin_not_found)

searchUnvalidatedUsers():

- output: out := S such that (∃obj: S | (obj.validateStatus == false) )
- exception: exc := none

getUser(email):

- output: out := obj such that (∃obj: S | (obj.email == email) )
- exception: exc := (email ∉ S => user_not_found)

createUser(email, username, password, communityName, phoneNumber, admin, manager, firstName, lastName, birthday, address, city, province, country, postcode):

- transition: S = S ∪ {userObj⟨email, username, password, communityName, phoneNumber, admin, manager, firstName, lastName, birthday, address, city, province, country, postcode⟩}
- output: out := userObj
- exception: exc := invalid format of user object => ValueError

updateUser(email, username, password, communityName, phoneNumber, admin, manager, firstName, lastName, birthday, address, city, province, country, postcode):

- transition: obj = new userObj where (∃obj: S | (obj.email == email) )
- output: out := userObj
- exception: exc := (email ∉ S => user_not_found), exc := invalid format of user object => ValueError

validateUser(email):

- transition: obj.validateStatus = true where (∃obj: S | (obj.email == email) )
- output: out := userObj
- exception: exc := (email ∉ S => user_not_found)

uploadUserImage(email, imageURL):

- transition: obj.userImage = imageURL where (∃obj: S | (obj.email == email) )
- output: out := userObj
- exception: exc := (email ∉ S => user_not_found)

signin(email, password):

- output: out := userObj if obj.password == password where (∃obj: S | (obj.email == email) )
- exception: exc := (email ∉ S => user_not_found)

deleteUser(email)：

- transition: S = S - {obj} where (∃obj: S | (obj.email == email) )
- output: out := none
- exception: exc := (email∉ S => user_not_found)

#### Assumptions

None

### 7.2 MIS for Order Module

#### Module

Order

#### Uses

User, Item, Transaction

#### Syntax

##### Exported Constants

None

##### Exported Types

orderObj = tuple of (id: string, buyerID: string (email), sellerID: string (email), itemID: string, quantity: int, status: string (created, sellerConfirmed, buyerPaid, Shipped, Completed, Closed), transactionID: string, address: string, city: string, province: string, country: string, postcode: string, totalItemPrice: int, taxPrice: int（0 for now), shipingTrackingNumber: string)\
S = set of orderObj

##### Exported Access Programs

| Routine Name      | In                                                                            | Out      | Exceptions                  |
| ----------------- | ----------------------------------------------------------------------------- | -------- | --------------------------- |
| createOrder       | string, string, string, int, int, string                                      |          | ValueError                  |
| updateOrder       | string, int, int, string, string, string, string, string, string, int, string |          | ValueError, order_not_found |
| getOrder          | string                                                                        | orderObj | order_not_found             |
| getOrdersOfBuyer  | string, int, int, 𝔹                                                           | S        | user_not_found              |
| getOrdersOfSeller | string, int, int, 𝔹                                                           | S        | user_not_found              |

#### Semantics

### State Variables

S: set of orderObj

##### State Invariants

None

##### Access Routine Semantics

createOrder(buyerID, sellerID, itemID, quantity, totalItemPrice, status):

- transition: S = S ∪ {orderObj⟨buyerID, sellerID, itemID, quantity, totalItemPrice, status⟩}
- output: out := none
- exception: exc := invalid format of order object => ValueError

updateOrder(orderID, quantity, totalItemPrice, status, address, city, province, country, postcode, taxPrice, shipingTrackingNumber):

- transition: obj = new orderObj where (∃obj: S | (obj.id == orderID) )
- output: out := none
- exception: exc := invalid format of order object => ValueError, exc := (orderID ∉ S => order_not_found)

getOrder(orderID):

- output: out := orderObj such that (∃obj: S | (obj.email == email) )
- exception: exc := (orderID ∉ S => order_not_found)

getOrdersOfBuyer(userID, limit, startingFrom, reversed):

- output: out := (∀obj: S | (obj.buyerID == userID))[startingFrom..(startingFrom+limit)] if (reversed == false), (∀obj: S | (obj.buyerID == userID))[::-1][startingfrom..(startingfrom+1)] if (reversed == true)
- exception: exc := (userID ∉ S => user_not_found)

getOrdersOfSeller(userID, limit, startingFrom, reversed):

- output: out := (∀obj: S | (obj.sellerID == userID))[startingFrom..(startingFrom+limit)] if (reversed == false), (∀obj: S | (obj.sellerID == userID))[::-1][startingfrom..(startingfrom+1)] if (reversed == true)
- exception: exc := (userID ∉ S => user_not_found)

#### Assumptions

None

### 7.3 MIS for Item Module

#### Module

Item

#### Uses

User, SubCategory

#### Syntax

##### Exported Constants

None

##### Exported Types

itemObj = tuple of (id: string, category: string(product, service, expertise), name: string, imageURL: string, price: int, stock: int, description: string, discount: float (default is 1), subCategoryID: string, email: string)\
S = set of itemObj

##### Exported Access Programs

| Routine Name          | In                                                              | Out     | Exceptions                 |
| --------------------- | --------------------------------------------------------------- | ------- | -------------------------- |
| createItem            | string, string, int, string, string, int, string, float, string |         | ValueError                 |
| updateItem            | string, string, string, int, string, int, string, float, string |         | ValueError, item_not_found |
| updateItemImage       | string, string                                                  |         | ValueError, item_not_found |
| deleteItem            | string                                                          |         | item_not_found             |
| getItem               | string                                                          | itemObj | item_not_found             |
| getNewestItems        | int, int                                                        | S       |                            |
| getItemsOfCategory    | string, int, int, 𝔹                                             | S       |                            |
| getItemsOfUser        | string, int, int, 𝔹                                             | S       | user_not_found             |
| getItemsOfSubCategory | string, int, int, 𝔹                                             | S       | subcategory_not_found      |

#### Semantics

##### State Variables

S: set of itemObj

##### State Invariants

None

##### Access Routine Semantics

createItem(category, name, price, userId, image, stock, description, discount, subCategoryID):

- transition: S = S ∪ {itemObj⟨category, name, price, userId, image, stock, description, discount, subCategoryID⟩}
- output: out := none
- exception: exc := invalid format of item object => ValueError

updateItem(id, category, name , price, image, stock, description, discount, subCategoryID):

- transition: obj = new orderObj where (∃obj: S | (obj.id == id) )
- output: out := none
- exception: exc := invalid format of item object => ValueError, exc := (id ∉ S => item_not_found)

updateItemImage(id, imageURL):

- transition: obj.imageURL = imageURL where (∃obj: S | (obj.id == id) )
- output: out := none
- exception: exc := invalid format of item object => ValueError, exc := (id ∉ S => item_not_found)

deleteItem(id):

- transition: S = S - {itemObj} where (∃obj: S | (obj.id == id) )
- output: out := none
- exception: exc := (id ∉ S => item_not_found)

getItem(id):

- output: out := itemObj such that (∃obj: S | (obj.id == id) )
- exception: exc := (id ∉ S => item_not_found)

getNewestItems(limit, startingFrom):

- output: out := S[startingFrom..(startingFrom+limit)]
- exception: none

getItemsOfCategory(category, limit, startingFrom, reversed):

- output: out := (∀obj: S | (obj.category == category))[startingFrom..(startingFrom+limit)] if (reversed == false), (∀obj: S | (obj.category == category))[::-1][startingfrom..(startingfrom+limit)] if (reversed == true)
- exception: none

getItemsOfUser(userID, limit, startingFrom, reversed):

- output: out := (∀obj: S | (obj.email == userID))[startingFrom..(startingFrom+limit)] if (reversed == false), (∀obj: S | (obj.email == userID))[::-1][startingfrom..(startingfrom+limit)] if (reversed == true)
- exception: exc := (userID ∉ S => user_not_found)

getItemsOfSubCategory(subcategoryID, limit, startingFrom, reversed):

- output: out := (∀obj: S | (obj.subCategoryID == subcategoryID))[startingFrom..(startingFrom+limit)] if (reversed == false), (∀obj: S | (obj.subCategoryID == subcategoryID))[::-1][startingfrom..(startingfrom+limit)] if (reversed == true)
- exception: exc := (subcategoryID ∉ S => subcategory_not_found)

#### Assumptions

None

### 7.4 MIS for Transaction Module

#### Module

Transaction

#### Uses

User

#### Syntax

##### Exported Constants

None

##### Exported Types

transactionObj = tuple of (id: string, senderID: string (email), receiverID: string (email), time: dateTime, creditUnit: int)\
S = set of transactionObj

##### Exported Access Programs

| Routine Name          | In                  | Out            | Exceptions            |
| --------------------- | ------------------- | -------------- | --------------------- |
| createTransaction     | string, string, int |                | ValueError            |
| getTransacton         | string              | transactionObj | transaction_not_found |
| getTransactonsOfUser  | string, int, int, 𝔹 | S              | user_not_found        |
| getBalance            | string              | int            | user_not_found        |
| deductBalanceFromUser | string, string, int |                | user_not_found        |
| addBalanceToUser      | string, string, int |                | user_not_found        |

#### Semantics

##### State Variables

S: set of transactionObj

##### State Invariants

None

##### Access Routine Semantics

createTransaction(senderID, receiverID, creditUnit):

- transition: S = S ∪ {transactionObj⟨senderID, receiverID, creditUnit⟩}
- output: out := none
- exception: exc := invalid format of transaction object => ValueError

getTransacton(id):

- output: out := transactionObj such that (∃obj: S | (obj.id == id) )
- exception: exc := (id ∉ S => transaction_not_found)

getTransactonsOfUser(userID, limit, startingFrom, reversed):

- output: out := (∀obj: S | (obj.senderID == userID) ∨ (obj.receiverID == userID))[startingFrom..(startingFrom+limit)] if (reversed == false), (∀obj: S | (obj.senderID == userID) ∨ (obj.receiverID == userID))[::-1][startingfrom..(startingfrom+1)] if (reversed == true)
- exception: exc := (userID ∉ S => user_not_found)

getBalance(userID):

- output: out := ((+obj: transactionObj | obj ∈ fset : obj.creditUnit) where fset = (∀obj: S | (obj.receiverID == userID))) - ((+obj: transactionObj | obj ∈ fset : obj.creditUnit) where fset = (∀obj: S | (obj.senderID == userID)))
- exception: exc := (userID ∉ S => user_not_found)

deductBalanceFromUser(adminID, userID, amount):

- transition: createTransaction(userID, adminID, amount)
- exception: exc := (userID ∉ S => user_not_found)

addBalanceToUser(adminID, userID, amount):

- transition: createTransaction(adminID, userID, amount)
- exception: exc := (userID ∉ S => user_not_found)

#### Assumptions

Assume that the amount of user's balance cannot be negative number.

### 7.5 MIS for Feedback module

#### Module

Feedback

#### Uses

User, Item

#### Syntax

##### Exported Constants

None

##### Exported Types

feedbackObj = tuple of (id: id, itemID: string, userID: string (email), raterID, rating: int (0 to 5), createdTime: dateTime, description: string)\
S = set of feedbackObj

##### Exported Access Programs

| Routine Name       | In                                  | Out | Exceptions     |
| ------------------ | ----------------------------------- | --- | -------------- |
| createFeedback     | string, string, string, int, string |     | ValueError     |
| getFeedbacksOfItem | string, int, int, 𝔹                 | S   | item_not_found |
| getAveRatingOfItem | string                              | int | item_not_found |
| getAveRatingOfUser | string                              | int | user_not_found |

#### Semantics

##### State Variables

S: set of feedbackObj

##### State Invariants

None

##### Access Routine Semantics

createFeedback(itemID, userID, raterID, rating, description):

- transition: S = S ∪ {feedbackObj⟨itemID, userID, raterID, rating, description⟩}
- output: out := none
- exception: exc := invalid format of feedback object => ValueError

getFeedbacksOfItem(itemID, limit, startingFrom, reversed):

- output: out := (∀obj: S | (obj.itemID == itemID))[startingFrom..(startingFrom+limit)] if (reversed == false), (∀obj: S | (obj.itemID == itemID))[::-1][startingfrom..(startingfrom+1)] if (reversed == true)
- exception: exc := (itemID ∉ S => item_not_found)

getAveRatingOfItem(itemID):

- output: out := ((+obj: feedbackObj | obj ∈ fset : obj.rating) / |fset|) where fset = (∀obj: S | (obj.itemID == itemID))
- exception: exc := (itemID ∉ S => item_not_found)

getAveRatingOfUser(userID):

- output: out := ((+obj: feedbackObj | obj ∈ fset : obj.rating) / |fset|) where fset = (∀obj: S | (obj.userID == userID))
- exception: exc := (userID ∉ S => user_not_found)

#### Assumptions

None

### 7.6 MIS for Search Module

#### Module

Search

#### Uses

Item

#### Syntax

##### Exported Constants

None

##### Exported Types

S = set of itemObj

##### Exported Access Programs

| Routine Name | In                    | Out | Exceptions     |
| ------------ | --------------------- | --- | -------------- |
| searchItems  | (f -> 𝔹), int, int, 𝔹 | S   | item_not_found |

#### Semantics

##### State Variables

S: set of orderObj

##### State Invariants

None

##### Access Routine Semantics

searchItems(filter, limit, startingFrom, reversed):

- output: if not reversed\
  then return fset[startingFrom..(startingFrom+limit)\
   else fset[::-1][startingfrom..(startingfrom+limit)] where the name or description of the item meets the filter
- exception: exc := (fset = ∅ => item_not_found)

#### Assumptions

## 8. SRS changes

A list of changes has been made based on the feedback for requirements and the above design details in this document, and the changes can be viewed in the [comparison of version 1.0 and version 2.0](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_compare/dc6cbb30e3313b0491101708ded53eddfc6b6b48...df4532319a283a433aea6c06f348ee44abc0d579). The detailed changes and the links are shown in the following table.

Table 8. A list of changes in version 2 of SRS

| No. | Changes                                                            | Reasons                                                  | Links to SRS                                                                                                                                           | SRS Commits                                                                                                                                                  |
| --- | ------------------------------------------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Update Use Case Diagram                                            | Adding more functionalities for administrators and users | [1.3 Product Scope: Use Case Diagram](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)             | [update use case diagram(5552581)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                              |
| 2   | Update Use Case - User Management                                  | Adding more functionality for administrators             | [1.3 Product Scope: PUC No. 5](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)                    | [add more functionalities for administrator and users(e3a8ab8)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history) |
| 3   | Update Use Case - Query Item/Currency Balance /Transaction History | Adding more functionality for users                      | [1.3 Product Scope: PUC No. 11](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)                   | [add more functionalities for administrator and users(e3a8ab8)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history) |
| 4   | Update Stakeholders                                                | Adding the administrator as a stakeholder                | [2.4 Stakeholders](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#24-stakeholders)                                 | [add administrator as a stakeholder(81af0d3)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                   |
| 5   | Update Assumptions and Dependencies                                | Adding software design dependencies                      | [2.6 Assumptions and Dependencies](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#26-assumptions-and-dependencies) | [add software design dependencies(b4b3710)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                     |
| 6   | Update User Interface                                              | Adding more details for UI                               | [3.1.1 User interface](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces)                         | [update user interfaces(0c99f64)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                               |
| 7   | Update Functional Requirement                                      | Add three more functional requirements                   | [3.2 Functional](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional)                                     | [add three more functional requirements(7d833de)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)               |
| 8   | Number the quality requirements                                    | For traceability                                         | [3.3 Quality of Service](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#33-quality-of-service)                     | [number the quality requirement(c3c1f5e)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                       |
| 9   | Add sources of funding                                             | feedback from SRS                                        | [3.5.6 Cost](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost)                                              | [number the quality requirement(c3c1f5e)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                       |
| 10  | Update Verification                                                | Due to the functional requirements changes               | [4 Verification](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#4-verification)                                    | [update verification(1ffe530)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                                  |

## 9. Dependency Diagram

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/dependencydiagram.jpg)
Figure 2. Dependency Diagram of the Modules

## 10. Significant Design

### 10.1 Architectural Design

---

As previously mentioned, this project will consist of multiple applications instead of a single monolithic application. It will have a web-frontend application, web-backend application and a blockchain application. It is designed to adapt Microservice architecture, for the benefits of easier development, increased resilience, improved scalability and rapid deployment. We will be using Docker to containerize our services and docker-compose to orchestrate the containers. The service will be running on the cloud with both the staging and production servers to enable better testing and debugging.

### 10.2 Modules Design

---

#### **Blockchain Module**

These are the core modules of the project. The modules exist in the Backend part of our project. The main functionality for it is to communicate with the Blockchain currency core from BlockchainBoyz. The major invariant consists of authentication tokens used to communicate with the Blockchain via API.

One of the most important parts is the security components that make sure the connections are secured and encrypted. Also, despite the inevitable occasional disrupted internet connections and service crashes. we need to design the HTTP client components to be able to keep the credit transactions operations consistent on both the backend side and blockchain side.

For the implementation of the security part, HTTPS/TLS will be utilized at all times. We will also use OAuth to improve authentication ability. Hashing of all the tokens and secrets will take place before initiating any connections. We will append a timestamp on each request and restricted the server so that it will only take requests within valid time.

For data consistency, we will adapt event-driven architecture while designing our blockchain module. Any credit-related operations will be treated as an atomic event to keep the credit data consistent.

#### **Search Module**

The search module is another module that is worth talking about. We need to provide users with a search function for them to search for existing items using keywords. Achieving that from the ground up is itself a major project so we must take the help from other open-source projects. We plan to implement Elastic Search into our backend while utilizing MongoDB for JSON data storage.

#### **Backend Client Module**

We expect that as the number of users increasing, the data interaction between the frontend and the backend is likely to increase at a rapid speed. Improperly designed backend client module in the frontend part and the API endpoints in the backend part are likely to be a performance pit. Thus we will utilize GraphQL as our API protocol for the benefit of reduced unnecessary data transmission and better responding time.

The major invariants in the module will be the access token that authenticates the call, existing in the frontend client.

## 11. User Interface Layout

#### Community Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_community.png)

#### Home Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_homepage.png)

#### Registration Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_registerpage.png)

#### Item Details Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_item_details.png)

#### My Item Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_my_item.png)

#### My Wallet Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_wallet.png)

#### User Profile Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_profile.png)

#### Shopping Cart Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_shopping_cart.png)

#### Checkout Page

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/layout_checkout.png)
