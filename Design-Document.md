# Software Design Document

## For Reframery Community Currency

Version 1.0<br>
Prepared by Team Aquafina <br>
Weijie Liang - 400180358<br>
Kexin Liu - 400138024<br>
Shanghong Shen - 400054943<br>
Liyang Wang - 001427336<br>
Fang Ye - 400273067<br>
**Instructor** : Dr. Jacques Carette <br>
**Course** : COMPSCI 4ZP6 <br>
**Date** : 2020-11-08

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
  - 7.2 [MIS for Category Module](#72-mis-for-category-module)
  - 7.3 [MIS for Order Module](#73-mis-for-order-module)
  - 7.4 [MIS for Item Module](#74-mis-for-item-module)
  - 7.5 [MIS for Transaction Module](#75-mis-for-transaction-module)
  - 7.6 [MIS for Wallet Module](#76-mis-for-wallet-module)
  - 7.7 [MIS for Login Module](#77-mis-for-login-module)  
  - 7.8 [MIS for User SignUp Module](#78-mis-for-user-signup-module)
  - 7.9 [MIS for Purchase Module](#79-mis-for-purchase-module)
  - 7.10 [MIS for Feedback Module](#710-mis-for-feedback-module)  
  - 7.11 [MIS for Admin Module](#711-mis-for-admin-module)
  - 7.12 [MIS for Search Module](#712-mis-for-search-module)
  - 7.13 [MIS for Community Module](#713-mis-for-community-module)
- 8 [SRS changes](#8-srs-changes)
- 9 [Dependency Diagram](#9-dependency-diagram)
- 10 [Significant Design](#10-significant-design)
  - 10.1 [Architectural Design](#101-architectural-design)
  - 10.2 [Modules Design](#102-modules-design)
- 11 [User Interface layout](#11-user-interface-layout)

## Revision History

| Version | Date | Reason For Changes |
| ------- | ---- | ------------------ |
|         |      |                    |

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

| ID   | Changes                                                       | Rationale                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Links to SRS                                                                                                         |
| ---- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| AC1  | User Attribute                                                | Users are expected to provide more additional attribute information for functions to be developed when they register for a new account. For example, users can optionally input their age attribute in their registration step. We can specify each user into an age group, and provide product recommendations based on the characteristics of each age group. This change is expected to occur at the module of adding/querying/deleting/updating user information. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR2,FR3,FR4,FR5)    |
| AC2  | Category Attribute                                            | Users are expected to provide more additional attribute information for functions to be developed when they create a new category.Instead of only filling the category name and type, we can add more attributes to be filled while creating a new category. This can help developers further understand a new category. This change is expected to occur at the module of adding/querying//deleting/updating information for a category.                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR6,FR7,FR8)        |
| AC3  | Order Attribute                                               | We can add more attributes about users on a new order. For instance, we can add the time when users are free at their typed address or when they preferred to receive a call or message for their order information update. It can better enhance the user experience with our client. This change is expected to occur at the module of adding/querying/deleting/updating information for an order.                                                                       | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR14)               |
| AC4  | Item Attribute                                                | Users are expected to provide more additional attribute information for functions to be developed when they create a new item. Instead of only providing item title, item details, item price and category id, we can add more attributes to be filled while creating a new item. This can help developers and buyers further understand a new item. This change is expected to occur at the module of adding/querying/deleting/updating information for an item.      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR9,FR10,FR11,FR12) |
| AC5  | Backend Interface Change                                      | Backend interface is expected to change for the change of user attribute, category attribute, order attribute as well as item attribute.                                                                                                                                                                                                                                                                                                                               | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional                     |
| AC6  | Blockchain Currency Interface Change                          | As the change of attributes of backend data, we may modify the blockchain currency interface of this application accordingly. It will occur at the module of the wallet.                                                                                                                                                                                                                                                                                                   | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional                     |
| AC7  | Transaction Data                                              | The attributes of transaction data may change as well. We may add additional necessary attributes for data analysis or remove some unnecessary ones for improving system performance. The format of transaction data is also likely to change for the need of programming.                                                                                                                                                                                             | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR14)               |
| AC8  | Wallet Functionalities                                        | The functionalities of the wallet may change as well. We may add additional necessary functions on the wallet page for the need of clients.                                                                                                                                                                                                                                                                                                                                    | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR15)               |
| AC9  | Login Method                                                  | Instead of using username/email and password for recognizing a specific user while they try to log in our web app, we may introduce more login verification for safety concerns. For instance, we can add a verified function to check if an account is being logged in by a human or a robot.                                                                                                                                                                            | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR2)                |
| AC10 | Register Method                                               | Instead of simply filling in the username, email address and password, we may make use of more additional functions such as filling verification codes to identify a real email address.                                                                                                                                                                                                                                                                                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR1)                |
| AC11 | Purchase Logic                                                | In our current requirement specification, sellers can confirm if a purchase is made to one of their selling items and sellers can confirm if their purchase is completed. But the logic of purchase is likely to change based on the efficiency of making a transaction or the needs of our clients. This will occur at the module of require/complete orders from sellers/buyers.                                                                                          | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR16, FR17)          |
| AC12 | Feedback Attribute                                            | We may modify the attributes of buyer feedback based on the demand of clients or the technical team. More adequate feedback can help clients or technical teams to understand the defect of the current system and maintain it efficiently.                                                                                                                                                                                                                                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR18, FR19)          |
| AC13 | User Validation Logic by Administrator                        | In our current requirement specification, the admin can only validate users by basic information provided by them. It can not help the admin predict this account is going to be used by a valid user. More optimized user validation logic is expected in the future.                                                                                                                                                                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR22)               |
| AC14 | User Status Change Logic by Administrator                     | In our current requirement specification, admin can only promote a user to be admin by updating user information. It can not help the admin predict this account is used by a valid user. More optimized user status change logic is expected in the future.                                                                                                                                                                                                                 | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR22)               |
| AC15 | Searching Algorithm                                           | The selection of searching algorithm to be used can change based on the efficiency of compilation and the performance of the system. The functionality of the search filter and sorting the search result will be expected a change in the future.                                                                                                                                                                                                                                                                                                                               | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR13)               |
| AC16 | Community Data                                                | The attributes of community data may change as well. We may add additional necessary attributes for data analysis or remove some unnecessary ones for improving system performance. The format of community data is also likely to change for the sake of programming. It will occur at the module of adding/querying/deleting/updating information for a community.                                                                                                   | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR20)               |
| AC17 | UI for product listings on homepage                           | number of items displayed, the size of thumbnail pictures, information provided as brief, and color schemes may subject to changes brought by changes in requirement specifications by the client or different supporting environment of browsers.                                                                                                                                                                                                                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC18 | Background photo and slogan on homepage                       | As an eye-catching component to attracting customer attention, the background photo and slogan may subject to changes in the marketing strategies of the client.                                                                                                                                                                                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC19 | UI for product specification page                             | layout of necessary pieces of information, including name, price, address and description may subject to changes, as requested by our client. These changes include the order of information displayed, the way to create emphasis and layers, and the amount of information.                                                                                                                                                                                          | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC20 | UI for purchase unit embedded into product specification page | The designs of call-to-action buttons may subject to changes to enhance user experience                                                                                                                                                                                                                                                                                                                                                                                | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC21 | UI for user registration page                                 | The layout and design for input fields of username, password, email address, community location and option for administrator log-in may subject to changes to enhance user experience                                                                                                                                                                                                                                                                                                                                                                                  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces |
| AC22 | UI for log-in page                                            | The layout and design for input fields of user email address and password may subject to changes                                                                                                                                                                                                                                                                                                                                                                       | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC23 | Layout of transaction records                                 | number of transactions displayed on each section, the amount of information displayed for each item, and the layout of transactions may subject to changes                                                                                                                                                                                                                                                                                                                 | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC24 | Layout of shopping cart                                       | visual design of the shopping cart, the number of items displayed per page, the amount of information displayed for each item, button designs associated with each item, the design of call-to-action button for check-out may subject to changes as requested by the client                                                                                                                                                                                           | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC25 | UI for creating and editing items                             | The visual organization of input fields may change, according to the request made by the client                                                                                                                                                                                                                                                                                                                                                                        | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC26 | UI for user profile page | the visual organization of user personal information may submit to changes | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces |
| AC27 | UI for transaction history page | the visual organization of the list of sales and purchase records may subject to changes. Possible changes include adjusting the number of records being displayed, adjusting the amount of related information attached, and the position of visial layers or emphasis. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces |
| AC28 | UI for admin page | The admin page will hold the overview of financial information of normal users, and the functionality of approving or rejecting requests. Potential changes include the visual layout of the overview and user experience (UX) of approving and rejecting requests | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces |
| AC29 | UI for sales details | The visual organization of sales details may subject to changes, including overview information, buyer information and item details. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces |
| AC29 | UI for purchase details | The visual organization of sales details may subject to changes, including overview information, seller information and item details. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces |

### 2.2 Unlikely Changes

| ID  | Changes             | Rationale                                                                                                                                                                                                  | Links to SRS                                                                                           |
| --- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| UC1 | Developing Tools    | We have decided to use React as our developing tool for this project. It is a perfect fit for our front-end design. And we also decided to use DJANGO for our back-end design and Postgresql for the database. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#353-maintainability |
| UC2 | Cost                | The cost for this project should be reasonable and less than a thousand dollars, due to the tight budget of our client. We need to understand the unchanged maximum boundary of the cost.                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost            |
| UC3 | Software Developers | Our team members are fixed and no more developers are expected to join in this moment.                                                                                                                      | NA                                                                                                     |
| UC4 | Project Form        | We are sure that our software is in the form of a web app.                                                                                                                                                   | NA                                                                                                     |
| UC5 | Project Goal        | The project goal is to introduce blockchain currency for transactions within specific communities in Canada, the US and Brazil.                                                                                | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#12-work-scope    |
| UC6 | Input/Output Device | Input: Keyboard; Output: Screen                                                                                                                                                                            | NA                                                                                                     |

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
      
| No. |  Concept   | Definition  | Run-time/Design time  | Reference Links  | 
| ---- | ------- | -------------- | ------------------- |------------------- |
| C1   |  Usability | The ease that a typical human user can use the web application |  Design time | [Definition from Interaction design foundation](https://www.interaction-design.org/literature/topics/usability#:~:text=Usability%20is%20a%20measure%20of,deliverable%E2%80%94to%20ensure%20maximum%20usability.) |
| C2   |  Maintainability | The ease to modify the web application after the initial release. To promote maintainability, modularity and information hiding is very important principles when decomposing the system |  Design time | [Wikipedia Definition](https://en.wikipedia.org/wiki/Maintainability) |
| C3   |  Anticipation of Change | Design for change is the most important technique for module decomposition because software requirements might change during the implementation or after the software has released. Anticipating changes can help keep future costs low. |  Design time | [Definition from a website](https://www.d.umn.edu/~gshute/softeng/principles.html) |
| C4   |  Information Hiding | Encapsulate changeable design decisions as implementation secrets within module implementations, and implementation secrets are hidden to clients and they can by changed if they do not affect the interface. |  Design time |  [Definition from website](https://www.sciencedirect.com/topics/computer-science/information-hiding)| 
| C5   |  High Cohesion |  Each module should only have attributes and methods related to the central job that the module focus on|  Design time | [Definition from website](https://www.educative.io/edpresso/definition-high-cohesion) |
| C6   |  Low Coupling | Each module does not depend on other modules strongly. Any change within the module will not impact the other modules if the interfaces between them do not change| Design time   | [definition from Wikipedia](https://en.wikipedia.org/wiki/Coupling_(computer_programming))| 
| C7   |  REST API| The REST stands for REpresentational State Transfer. It defines a set of rules for creating Web Services. In the client-server communication, REST APIs can create an object of the data requested by the client and send the values of the object in response to the user  |  Run time | [definition from RedHat](https://www.redhat.com/en/topics/api/what-is-a-rest-api) |
| C8   |  Category | The Category in this web application includes product, service, competence currently. More categories or subcategories in each category might be added in the future | Design time   |  NA| 
| C9   |  Community| The communities in this web application include Canada, the USA and Brazil currently. More communities might be added in future |  Design time | NA |
| C10  | CRUD operation| CRUD is the acronym for the four functions: create, read, update and delete,  which are considered as the basic functionalities of a persistent storage application.   |  Design time | [definition from Wikipedia](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) |
| C11  | Search Filter | Search filter is an attribute that the user can refine the search results by some restricted condition   | Design time  | NA   |


## 4 User Interface Components
Considering the anticipated changes for UI/UX and the maintainability of the web application, UI components are decomposed in the way shown in the following figure. The sample layout for some UI is shown in section 11. 

![avatar](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/blob/master/src/img/ui_component_tree_diagram.jpg)

Figure 2. Front-end Components Tree

## 5 Modules

Table 4. A list of modules and their secrets

| Module            | ID  | Secret                                                                                      | Interface                                                                                                                                                                                      | Anticipated Change |
| ----------------- | --- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| User              |  <span id="5-modules-m1" >M1</span>   | User info attribute implementation & Database Interaction                                   | readUserInfo(userID), updateUserInfo(userID,userInfoObject), addUser(userInfoObj), deleteUser(userId)                                                                                             | AC1                |
| Category          | <span id="5-modules-m2" >M2</span>   | Category info attribute implementation & Database Interaction                               | readCategory(categoryId), updateCategory(categoryId,categoryInfoObj), deleteCategory(categoryId), addCategory(categoryInfoObj), readCategories()                                                   | AC2                |
| Order             |  <span id="5-modules-m3" >M3</span>  | Orders Info attribute implementation & Database Interaction                                 | readOrder(OrderId), updateOrder(OrderId,OrderInfoObj), deleteOrder(OrderId), addOrder(OrderInfoObj), readOrdersOfUser(userId)                                                                      | AC3                |
| Item              |<span id="5-modules-m4" >M4</span>  | Items Info attribute implementation & Database Interaction                                  | readItem(ItemId), updateItem(ItemId,ItemInfoObj), deleteItem(ItemId), addItem(ItemInfoObj), readItems()                                                                                           | AC4                |
| Transaction       | <span id="5-modules-m5" >M5</span>  | Transactions Info attribute implementation & Database Interaction                           | readTransaction(TransactionId), addTransaction(TransactionInfoObj), readTransactionsForUser(userId)                                                                                              | AC7                |
| Wallet            | <span id="5-modules-m6" >M6</span>   | Transaction Module Interaction & Blockchain Module Interaction                              | readBalanceInfo(userId), readAccountHistory(userId), transferCreditTo(senderId,receiverId,creditUnit)                                                                                           | AC8                |
| LogIn             | <span id="5-modules-m7" >M7</span>  | Login Authentication Logic & User Module Interaction                                        | login(loginParams)                                                                                                                                                                             | AC9                |
| User SignUp       | <span id="5-modules-m8" >M8</span>   | User SignUp Required Info & Registration Logic & User Module Interaction                    | registerUser(signUpParams)                                                                                                                                                                     | AC10               |
| Purchase          | <span id="5-modules-m9" >M9</span>  | Purchasing Logic & Order Module Interaction & Database Interaction                          | buyerRequireOrder(buyerId,sellerId,itemId), sellerReceiveOrder(sellerId,orderId), sellerCompleteOrder(sellerId,orderId), buyerCompleteOrder(buyerId,orderId)                                      | AC11               |
| Feedback          | <span id="5-modules-m10" >M10</span>  | Feedbackend Info Attribute Implementation & Order Module Interaction & Database Interaction | addFeedback(buyerId,orderId,feedbackInfoObj), editFeedback(feedbackId,feedbackInfoObj), removeFeedback(feedbackId), readFeedback(feedbackId),  readFeedbacksItem(itemId),  readFeedbacksUser(userId) | AC12               |
| Admin             | <span id="5-modules-m11" >M11</span>  | User Validation and Promotion Logic & User Module Interaction & Wallet Client Interaction   | validateUser(userId), promoteUserToAdmin(userId), adjustUserBalance(numberOfCredit)                                                                                                              | AC13,AC14          |
| Search            | <span id="5-modules-m12" >M12</span>  | Search algorithm and data structure & Database Interaction & Item Module Interaction        | search(keyword)                                                                                                                                                                                | AC15               |
| Community         | <span id="5-modules-m13" >M13</span>  | Community info attribute implementation & Database Interaction                              | readCommunity(communityId), updateCommunity(communityId,communityInfoObj), deleteCommunity(communityId), addCommunity(communityInfoObj), readCommunities()                                        | AC16               |
| Backend Client    | <span id="5-modules-m14" >M14</span>  | Backend API Endpoint & authentication protocol                                              | M1-M14 will have coresponding backend client interface in the both frontend and backend side                                                                                                   | AC5                |
| Blockchain Client | <span id="5-modules-m15" >M15</span>  | Blockchain API Endpoints & Authentication protocols                                         | readUserWalletInfo(userId), creditTransfer(user1Id,user2Id,creditUnit),  accountCreditAdjust(userId,creditUnit)                                                                                 | AC6                |

## 6. Traceability Matrix

The traceability matrices between the requirements and the modules / UI components, and the anticipated changes and the modules are shown in the following tables. 

Table 5. Trace Between User Interface Requirements and Components

| User Interface requirements |UI Components   |	
| ---- | ------- | 	
|  UIF1 |  CP1, CP4, CP5, CP13     |	
|  UIF2 |   CP14, CP24  |	
|  UIF3 |  CP6    |	
|  UIF4 |   CP7   |	
|  UIF5 |  CP1, CP2, CP10   |	
|  UIF6 |   CP1, CP2, CP9   |	
|  UIF7 |   CP9, CP17, CP18, CP19   |	
|  UIF8 |  CP1, CP2, CP8   |	
|  UIF9 |    CP1, CP2,  CP1, CP2, CP11  |	
|  UIF10 |   CP1, CP2, CP20   |	
|  UIF11|    CP1, CP2, CP21  |	
|  UIF12|   CP1, CP2, CP15   |	
|  UIF13|   CP1, CP2, CP16   |	
|  UIF14|   CP1, CP2, CP11    |	
|  UIF15|   CP1, CP12, CP22, CP23   |	


Table 6. Trace Between Functional Requirements and Modules	
| Functional Requirement | Module Name   |
| ---- | ------- |	
| FR1 |  M8 | 
| FR2 | M7  | 
| FR3 | M1 |
| FR4 | M1  | 
| FR5 |  M1 | 
| FR6 |  M2  |
| FR7 |  M2 | 
| FR8 |M2 | 
| FR9 |  M4 | 
| FR10 |   M4| 
| FR11 |  M4 | 
| FR12 |  M4 | 
| FR13 |  M12 |
| FR14 |  M5, M3|
| FR15 |   M6  | 
| FR16 |  M9 | 
| FR17 |   M9 |
| FR18 |  M10 | 
| FR19 |  M10  | 
| FR20 |   M13 | 
| FR21 |   M11,M15 |
| FR22 |   M11  |
| FR23 |  M11  | 


Table 7. Trace Between Anticipated Changes and Modules	/ UI Components

| Anticipated Changes | Modules /UI Components  |	
| ---- | ------- | 	
|   AC1   |  M1      |	
|   AC2  |    M2     |
|   AC3   |    M3     |
|   AC4   |     M4    |
|   AC5   |     M14    |
|   AC6   |    M15     |
|   AC7   |      M5   |
|   AC8   |     M6    |
|   AC9   |    M7     |
|   AC10   |     M8    |
|   AC11   |     M9    |
|   AC12   |     M10    |
|   AC13   |     M11    |
|   AC14   |     M11    |
|   AC15   |     M12    |
|   AC16   |     M13    |
|   AC17   |     CP13   |
|   AC18   |     CP5    |
|   AC19   |     CP14    |
|   AC20   |     CP24    |
|   AC21   |     CP6    |
|   AC22   |      CP7   |
|   AC23   |   CP20, CP21     |
|   AC24   |   CP15      |
|   AC25   |   CP17, CP18     |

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
userInfoObj = tuple of (userid: string, user_name: string, admin: 𝔹)
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readUserInfo|string |userInfoObj|user_not_found|
|addUserInfo| userInfoObj| |FileError |
|updateUserInfo|string, userInfoObj | | user_not_found |
|deleteUserInfo|string||user_not_exsit|

#### Semantics
##### State Variables
S: set of userInfoObject
##### State Invariants
None
##### Access Routine Semantics
readUserInfo(userid):
- output: out := obj such that (∃obj: S | (obj.userid == userid) )
- exception: exc := (userid ∉ S => user_not_found)

addUserInfo(userInfoObj):
- transition: S = S ∪ {userInfoObj} 
- output: out := none
- exception: exc := invalid format of user object => ValueError

updateUserInfo(userid, userInfoObj)：
- transition: obj =  userInfoObj where (∃obj: S | (obj.userid == userid) )
- output: out := none
- exception: exc := (userid ∉ S => user_not_found)

deleteUserInfo(userid)：
- transition: (userid ∈ S => S = (𝑆-readUserIndo(userid))  
- output: out := none
- exception: exc := (userid ∉ S => user_not_found)
#### Assumptions
None

### 7.2 MIS for Category Module
#### Module
Category
#### Uses
None
#### Syntax
##### Exported Constants
None
##### Exported Types
categoryInfoObj = tuple of (category_id: string, category_name: string)\
S = set of categoryInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|getCategory|string |categoryInfoObj|category_not_found|
|updateCategory| string, categoryInfoObj| |category_not_found |
|deleteCategory|string | | category_not_found |
|addCategory|categoryInfoObj||ValueError|
|getCategories||S||

#### Semantics
##### State Variables
S: set of categoryInfoObj
##### State Invariants
None
##### Access Routine Semantics
getCategory(categoryId):
- output: out := obj such that (∃obj: S | (obj.category_id == categoryId) )
- exception: exc := (categoryId ∉ S => category_not_found)

updateCategory(categoryId, categoryInfoObj)：
- transition: obj = categoryInfoObj where (∃obj: S | (obj.category_id == categoryId) )
- output: out := none
- exception: exc := (categoryId ∉ S => category_not_found)

deleteCategory(categoryId)：
- transition: (categoryId ∈ S => S = (𝑆-getCategory(categoryId))  
- output: out := none
- exception: exc := (categoryId ∉ S => category_not_found)

addCategory(categoryInfoObj):
- transition: S = S ∪ {categoryInfoObj} 
- output: out := none
- exception: exc := invalid format of category object => ValueError

getCategories():
- output: out := S
- exception: exc := none



#### Assumptions
None


### 7.3 MIS for Order Module
#### Module
Order
#### Uses
None
#### Syntax
##### Exported Constants
None
##### Exported Types
orderInfoObj = tuple of (order_id: string, user_id: string, item_id: string, quantity: ℤ, transaction_time: Date, status: {paid, shipped, delivered, returned, cancelled, refunded})\
S = set of orderInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readOrder|string |orderInfoObj|order_not_found|
|updateOrder| string, orderInfoObj| |order_not_found |
|deleteOrder|string | | order_not_found |
|addOrder|orderInfoObj||ValueError|
|readOrdersOfUser(userId)||S|user_not_found|

#### Semantics
### State Variables
S: set of orderInfoObj
##### State Invariants
None
##### Access Routine Semantics
readOrder(orderID):
- output: out := obj such that (∃obj: S | (obj.order_id == orderID) )
- exception: exc := (orderID ∉ S => order_not_found)

updateOrder(orderID, orderInfoObj)：
- transition: obj = orderInfoObj where (∃obj: S | (obj.order_id == orderID) )
- output: out := none
- exception: exc := (orderID ∉ S => order_not_found)

deleteOrder(orderID)：
- transition: (orderID ∈ S => S = (𝑆 - readOrder(orderID))  
- output: out := none
- exception: exc := (orderID ∉ S => order_not_found)

addOrder(orderInfoObj):
- transition: S = S ∪ {orderInfoObj} 
- output: out := none
- exception: exc := invalid format of order object => ValueError

readOrdersOfUser(userId):
- output: out := S such that (∀obj: S | (obj.user_id == userId) ) 
- exception: exc :=  (userId ∉ S => user_not_found)


#### Assumptions
None


### 7.4 MIS for Item Module
#### Module
Item
#### Uses
None
#### Syntax
##### Exported Constants
None
##### Exported Types
itemInfoObj = tuple of (item_id: string, stock_num: ℕ)\
S = set of itemInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readItem|string |itemInfoObj|item_not_found|
|updateItem| string, itemInfoObj| |item_not_found |
|deleteItem|string | | item_not_found |
|addItem|itemInfoObj||ValueError|
|readItems()||S||

#### Semantics
##### State Variables
S: set of orderInfoObj
##### State Invariants
None
##### Access Routine Semantics
readItem(itemID):
- output: out := obj such that (∃obj: S | (obj.item_id == itemID) )
- exception: exc := (itemID ∉ S => item_not_found)

updateItem(itemID, itemInfoObj)：
- transition: obj = itemInfoObj where (∃obj: S | (obj.item_id == itemID) )
- output: out := none
- exception: exc := (itemID ∉ S => item_not_found)

deleteItem(itemID)：
- transition: (itemID ∈ S => S = (𝑆 - readItem(itemID))  
- output: out := none
- exception: exc := (itemID ∉ S => item_not_found)

addItem(itemInfoObj):
- transition: S = S ∪ {itemInfoObj} 
- output: out := none
- exception: exc := invalid format of item object => ValueError

readItems():
- output: out := S
- exception: exc := none


#### Assumptions
None


### 7.5 MIS for Transaction Module
#### Module
Transaction
#### Uses
None
#### Syntax
##### Exported Constants
None
##### Exported Types
transactionInfoObj = tuple of (transaction_id: string, order_id: string, seller_id: string, buyer_id: string, transaction_date: Date, currency_amount: ℝ)\
S = set of transactionInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readTransaction|string |transactionInfoObj|transaction_not_found|
|addTransaction|transactionInfoObj| | transaction_not_found|
|readTransactionsForUser|string | S | user_not_found |

#### Semantics
##### State Variables
S: set of transactionInfoObj
##### State Invariants
None
##### Access Routine Semantics
readTransaction(transactionID):
- output: out := obj such that (∃obj: S | (obj.transaction_id == transactionID) )
- exception: exc := (transactionOD ∉ S => transaction_not_found)


addTransaction(transactionInfoObj):
- transition: S = S ∪ {transactionInfoObj} 
- output: out := none
- exception: exc := invalid format of transaction object => ValueError

readTransactionsForUser(userId):
- output: out := S such that (∀obj: S | (obj.seller_id == userId ⋁ obj.buyer_id == userId) ) 
- exception: exc := (userId ∉ S => user_not_found)


#### Assumptions
None

### 7.6 MIS for Wallet Module
#### Module
Wallet
#### Uses
Transaction
#### Syntax
##### Exported Constants
None
##### Exported Types
None

##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readBalanceInfo|string |walletInfoObj|user_not_found|
|readAccountHistory|string| | user_not_found|
|transferCreditTo|string, string, ℝ | | user_not_found |

#### Semantics
##### State Variables
walletInfoObj = tuple of (user_id: string, balance: ℝ)\
S: set of walletInfoObj
##### State Invariants
None
##### Access Routine Semantics
readBalanceInfo(userId):
- output: out := obj such that (∃obj: S | (obj.user_id == userId) )
- exception: exc := (userId ∉ S => user_not_found)


readAccountHistory(userId):
- output: out := Transaction.readTransactionsForUser(userId)
- exception: exc := (userId ∉ S => user_not_found)

transferCreditTo(senderId, receiverId, creditUnit):
- transition:  
obj.balance = obj.balance - creditUnit  where (∃obj: S | (obj.user_id == senderId) )\
obj.balance = obj.balance + creditUnit  where (∃obj: S | (obj.user_id == receiverId) )
- exception: exc := ((senderId ∉ S ⋁ receiverId ∉ S) => user_not_found)


#### Assumptions
None


### 7.7 MIS for Login Module
#### Module
Login
#### Uses
None
#### Syntax
##### Exported Constants
None
##### Exported Types
None

##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|login|string, string ||login_failed|

#### Semantics
##### State Variables
user_name: string\
user_password: string
##### State Invariants
None
##### Access Routine Semantics
login(user_name, user_password):
- transition: The backend confirms the user name and password are matching => login succeeds
- exception: Incorrect password for the corresponding user name => login_failed

#### Assumptions
None

### 7.8 MIS for User SignUp Module
#### Module
SignUp
#### Uses
None
#### Syntax
##### Exported Constants
None
##### Exported Types
UserInfoObj = TODO
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
| registerUser | list of strings | UserInfoObj |  |　amount_of_info_error, invalid_input_error |
| validateInput | list of strings, list of strings | Boolean | number_of_items_error, number_of_rules_error |

#### Semantics
##### State Variables
None
##### State Invariants
None
##### Access Routine Semantics
registerUser(inputList):
output: UserInfoObj := userInfoObject
exception: len(inputList) != 10 => number_of_items_error, validateInput(inputList) == False => invalid_input_error

validateInput(inputList, ruleset):
output: validation := False if (∃ item ∈ inputList | item violates the corresponding rule in the ruleset)
exception: len(inputList) != 10 => number_of_items_error, len(ruleset) != 10 => number_of_rules_error


#### Assumptions
- Rules in the ruleset has the same order with the input list for user registration
- Programs can be developed to determine if an input is valid or not, based on the corresponding rule in the ruleset
- All input fields are required during the registration process so that the number of items in the input list equals the number of input fields that appear during the registration process

### 7.9 MIS for Purchase Module
#### Module
TradeLogic
#### Uses
Order, User
#### Syntax
##### Exported Constants
None
##### Exported Types
None
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
| buyerRequireOrder | int, int, int |  | buyer_not_found, seller_not_found, item_not_found |
| sellerReceiveOrder | int, int |  | seller_not_found, order_not_found |
| sellerCompleteOrder | int, int |  | seller_not_found, order_not_found |
| buyerCompleteOrder | int, int |  | buyer_not_found, order_not_found |

#### Semantics
##### State Variables
orderChecked : Boolean
orderCompleted : Boolean
##### State Invariants
None
##### Access Routine Semantics
buyerRequireOrder(buyerId,sellerId,itemId):
- transition: orderChecked:= False
- exception: validateUser(buyerID) == False => buyer_not_found,  validateSeller(sellerID) == False => seller_not_found, validateItem(itemID) == False => item_not_found

sellerReceiveOrder(sellerId,orderId):
- transition: orderChecked:= True
- exception: validateSeller(sellerID) == False => seller_not_found, validateItem(itemID) == False => item_not_found

sellerCompleteOrder(sellerId,orderId):
- transition: orderCompleted:= False
- exception: validateSeller(sellerID) == False => seller_not_found, validateItem(itemID) == False => item_not_found

buyerCompleteOrder(buyerId,orderId):
- transition: orderCompleted:= True
- exception: validateUser(buyerID) == False => buyer_not_found,  validateItem(itemID) == False => item_not_found

#### Assumptions
None

### 7.10 MIS for Feedback module
#### Module
Feedback
#### Uses
Purchase
#### Syntax
##### Exported Constants
None
##### Exported Types
feedbackInfoObj = tuple of (feedbackID: int, feedbackContent: string, userID: int, itemID: int, orderID: int), S = set of feedbackInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
| readFeedback | Int | feedbackInfoObj | feedback_not_found |
| readFeedbacksItem | Int | S | item_not_found |
| readFeedbacksUser | int | S | user_not_found |
| removeFeedbcak | int | | feedback_not_found |
| editFeedback | int, feedbackInfoObj | | feedback_not_found |
| addFeedback | int, int, string | feedbackInfoObj | order_not_found |


#### Semantics
##### State Variables
S: set of communityInfoObj 
##### State Invariants
None
##### Access Routine Semantics
readFeedback(feedbackID):
- output: out := obj such that (∃obj: S | (obj.feedback_id == communityID) )
- exception: exc := (communityID ∉ S => feedback_not_found)

readFeedbacksItem(itemID):
- output: S :=  {feedbackInfoObj | (obj.item_id == itemID)}
- exception: exc := valiadateItem(itemID) == False => item_not_found

readFeedbacksUser(userID):
- output: S :=  {feedbackInfoObj | (obj.user_id == userID)}
- exception: exc := valiadateUser(userID) == False => user_not_found

removeFeedback(feedbackID):
- transition: (feedbackID ∈ S => S = (𝑆 - readFeedback(feedbackID))
- exception: exc := (feedbackID ∉ S => feedback_not_found)

editFeedback(feedbackID, feedbackInfoObj):
- transition: obj = feedbackInfoObj where (∃obj: S | (obj.feedback_id == feedbackID) )
- exception: exc := (feedbackID ∉ S => feedback_not_found)

addFeedback(feedbackID, orderID, feedbackContent):
- output: new_feedbackInfoObj := feedbackInfoObj(feedbackID, feedbackContent, Order.getUserId(orderID), Order.getItemID(orderID), orderID)
- exception: exc := validateOrder(orderID) == False => order_not_found

#### Assumptions
None

### 7.11 MIS for Admin Module
#### Module
Admin
#### Uses
User, Blockchain Client
#### Syntax
##### Exported Constants
None
##### Exported Types
None
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
| validateUser | Int | Boolean | |
| promoteUserToAdmin | Int | | user_not_found |
| adjustUserBalance | Int, Int | | user_not_found |


#### Semantics
##### State Variables
pendingRequestList
##### State Invariants
None
##### Access Routine Semantics
validateUser(userID):
- output: result := true if (∃obj: userInfoObj | (obj.userID == userID) )

promoteUserToAdmin(userID):
- transition: pendingRequestList ∪ {userID}
- exception: exc := validateUser(userID) == False

adjustUserBanalce(numberOfCredit, userID):
- transition: obj.balance += numberOfCredit, where (obj.userID == userID)
- exception: exc:= validateUser(userID) == False

#### Assumptions
- The only way to change the balance of a certain user is to add the original credit amount to its account

### 7.12 MIS for Search Module
#### Module
Search
#### Uses
Item
#### Syntax
##### Exported Constants
None
##### Exported Types
S = Set of itemInfoObj 
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
| search | string | S | item_not_found |
| rankResults | S |  | empty_set |

#### Semantics
##### State Variables
S: set of orderInfoObj
##### State Invariants
None
##### Access Routine Semantics
search(string):
- output: out:= {itemInfoObj: S| name and description of the item partially match the search keyword }
- exception: exc := (S = ∅ => item_not_found)

rankResults(S):
- transition: {itemInfoObj: S| items are in order}
- exception: exc := (S = ∅ => empty_set)

#### Assumptions
- All items from different categories have certain criteria to be compared so that an algorithm can be designed to rank searching results


### 7.13 MIS for Community Module
#### Module
Community
#### Uses
None
#### Syntax
##### Exported Constants
None
##### Exported Types
communityInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
| readCommunity | Int | communityInfoObj | community_not_found |
| updateCommunity | Int, communityInfoObj | | community_not_found |
| deleteCommunity | Int | | community_not_found |
| addCommunity | communityInfoObj | | ValueError |
| readCommunities | | set of communityInfoObj | |


#### Semantics
##### State Variables
S: set of communityInfoObj 
##### State Invariants
None
##### Access Routine Semantics
readCommunity(communityID):
- output: out := obj such that (∃obj: S | (obj.community_id == communityID) )
- exception: exc := (communityID ∉ S => community_not_found)

updateCommunity(communityID, communityInfoObj)：
- transition: obj = communityInfoObj where (∃obj: S | (obj.community_id == communityID) )
- output: out := none
- exception: exc := (communityID ∉ S => community_not_found)

deleteCommunity(communityID)：
- transition: (communityID ∈ S => S = (𝑆 - community(communityID))
- output: out := none
- exception: exc := (communityID ∉ S => community_not_found)

addCommunity(communityInfoObj):
- transition: S = S ∪ communityInfoObj}
- output: out := none
- exception: exc := invalid format of community object => ValueError

readCommunities():
- output: out := S
- exception: exc := none

#### Assumptions
None



## 8. SRS changes

A list of changes has been made based on the feedback for requirements and the above design details in this document, and the changes can be viewed in the [comparison of version 1.0 and version 2.0](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_compare/dc6cbb30e3313b0491101708ded53eddfc6b6b48...df4532319a283a433aea6c06f348ee44abc0d579). The detailed changes and the links are shown in the following table.

Table 8. A list of changes in version 2 of SRS

| No. | Changes                                                                                                                                                                                                                                                                                                                                                                              | Reasons                                                 | Links to SRS                                                                                                                                           | SRS Commits                                                                                                                                                  |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Update Use Case Diagram                                                                                                                                                                                                                                                                                                                                                              | Adding more functionalities for administrators and users | [1.3 Product Scope: Use Case Diagram](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)             | [update use case diagram(5552581)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                              |
| 2   | Update Use Case - User Management                                                                                                                                                                                                                                                                                                                                                    | Adding more functionality for administrators            | [1.3 Product Scope: PUC No. 5](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)                    | [add more functionalities for administrator and users(e3a8ab8)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history) |
| 3   | Update Use Case - Query Item/Currency Balance /Transaction History                                                                                                                                                                                                                                                                                                                   | Adding more functionality for users                     | [1.3 Product Scope: PUC No. 11](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)                   | [add more functionalities for administrator and users(e3a8ab8)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history) |
| 4   | Update Stakeholders                                                                                                                                                                                                                                                                                                                                                                  | Adding the administrator as a stakeholder               | [2.4 Stakeholders](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#24-stakeholders)                                 | [add administrator as a stakeholder(81af0d3)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                   |
| 5   | Update Assumptions and Dependencies                                                                                                                                                                                                                                                                                                                                                  | Adding software design dependencies                     | [2.6 Assumptions and Dependencies](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#26-assumptions-and-dependencies) | [add software design dependencies(b4b3710)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                     |
| 6   | Update User Interface                                                                                                                                                                                                                                                                                                                                                                | Adding more details for UI                              | [3.1.1 User interface](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces)                         | [update user interfaces(0c99f64)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                               |
| 7   | Update Functional Requirement                                                                                                                                                                                                                                                                                                                                                        | Add three more functional requirements                  | [3.2 Functional](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional)                                     | [add three more functional requirements(7d833de)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)               |
| 8   | Number the quality requirements                                                                                                                                                                                                                                                                                                                                                      | For traceability                                        | [3.3 Quality of Service](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#33-quality-of-service)                     | [number the quality requirement(c3c1f5e)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                       |
| 9  | Add sources of funding                                                                                                                                                                                                                                                                                                                                                               | feedback from SRS                                       | [3.5.6 Cost](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost)                                              | [number the quality requirement(c3c1f5e)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                       |
| 10  | Update Verification  | Due to the functional requirements changes | [4 Verification](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#4-verification)  |  [update verification(1ffe530)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)   |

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













