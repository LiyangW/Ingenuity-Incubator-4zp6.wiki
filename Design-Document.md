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
  - 1.1 [Purpose](#21-purpose)
  - 1.2 [Objective and Content](#22-objective-and-content)
- 2 [Anticipated and Unlikely Changes](#2-anticipated-and-unlikely-changes)
  - 2.1 [Anticipated Changes](#21-anticipated-changes)
  - 2.2 [Unlikely Changes](#22-unlikely-changes)
- 3 [Concepts](#3-concepts)
- 4 [User Interface Components](#4-user-interface-components)
- 5 [Modules](#5-Modules)
- 6 [Traceability Matrix](#6-traceability-matrix)
- 7 [Module Interface Specification](#7-module-interface-specification)
- 8 [SRS changes](#8-srs-changes)
- 9 [Dependency Diagram](#7-dependency-diagram)
- 10 [Significant Design](#8-significant-design)
- 11 [User Interface Wireframe](#9-user-interface-wireframe)

## Revision History

| Version | Date | Reason For Changes |
| ------- | ---- | ------------------ |
|         |      |                    |

## 1. Introduction

### 1.1 Purpose

The purpose of this document is mainly to define the module decomposition, UI/UX and module interface specification of the Reframery Community Currency web application. This document is intended for the instructor and teaching assistances for course 4ZP6, the client of the project, the team Aquafina and team BlockchainBoyz.

### 1.2 Objective and Content

To follow the software engineering principles, the first step to design the web application is to identify the anticipated changes and make some design decision(unlikely changes). Based on the changes, We can decompose the system into individual modules. When decomposing the system, each anticipated change should have a separate module to hold the secret and each module should only have one secret considering the high cohesion. On the other hand, information hiding is also essential for the web application development. Thus, each module should provide essential services as a interface for other modules. Based on the above rules, this document details the module decomposition of the web application, UI/UX design and the secret and services each module should provide.

This document contains the following sections:

- Section 2 provides the anticipated changes and unlikely changes
- Section 3 provides the list of concepts pertaining the problem and solution domain
- Section 4 provides the components of the user interfaces
- Section 5 provides a list of modules based on modular decomposition according to the anticipated changes, unlikely changes and concepts.
- Section 6 provides the traceability matrices for tracking the requirements and anticipated changes
- Section 7 provides the detailed interfaces of each module
- Section 8 provides the changes that have been made for SRS after designing the web application in details
- Section 9 provides the use relationship between all modules
- Section 10 provides a list of significant design in some modules
- Section 11 provides the detailed UI design at the level of individual pages

## 2. Anticipated and Unlikely Change

### 2.1 Anticipated Changes

| ID   | Changes                                                       | Rationale                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Links to SRS                                                                                                         |
| ---- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| AC1  | User Attribute                                                | Users are expected to provide more additional attribute information for functions to be developed when they register for a new account. For example, users can optinally input their age attribute in their registration step. We can specify each users into an age group, and provide product recommendations based on the characteristics of each age groups. This change is expected to occur at the module of adding/querying/deleting/updating user information. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR2,FR3,FR4,FR5)    |
| AC2  | Category Attribute                                            | Users are expected to provide more additional attribute information for functions to be developed when they create a new categoty.Instead of only filling the category name and type, we can add more attributes to be filled while creating a new category. This can help developers further understand a new category. This change is expected to occur at the module of adding/querying//deleting/updating information for a category.                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR6,FR7,FR8)        |
| AC3  | Order Attribute                                               | We can add more attributes about users on a new order. For instance, we can add the time when users are free at their typed address or when they preferred to receive a call or message for their order information update. It can better enhance user experience with our client. This change is expected to occur at the module of adding/querying/deleting/updating information for an order.                                                                       | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR14)               |
| AC4  | Item Attribute                                                | Users are expected to provide more additional attribute information for functions to be developed when they create a new item. Instead of only providing item title, item details, item price and category id, we can add more attributes to be filled while creating a new item. This can help developers and buyers further understand a new item. This change is expected to occur at the module of adding/querying/deleting/updating information for an item.      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR9,FR10,FR11,FR12) |
| AC5  | Backend Interface Change                                      | Backend interface is expected to change for the change of user attribute, category attribute, order attribute as well as item attribute.                                                                                                                                                                                                                                                                                                                               | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional                     |
| AC6  | Blockchain Currency Interface Change                          | As the change of attributes of backend data, we may modify the blockchain currency interface of this application accordingly. It will occur at the module of wallet.                                                                                                                                                                                                                                                                                                   | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional                     |
| AC7  | Transaction Data                                              | The attributes of transaction data may change as well. We may add additional necessary attributes for data analysis or remove some unnecessary ones for improving system performance. The format of transaction data is also likely to change for the need of programming.                                                                                                                                                                                             | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR14)               |
| AC8  | Wallet Functionalities                                        | The functionalities of wallet may change as well. We may add additional necessary functions on wallet page for the need of clients.                                                                                                                                                                                                                                                                                                                                    | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR15)               |
| AC9  | Login Method                                                  | Instead of using username/Email and password for recognizing a specific user while they try to login our web app, we may introduce more login verification for safety concern. For instance, we can add a verfied function to check if an account is being logged in by a human or a robot.                                                                                                                                                                            | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR2)                |
| AC10 | Register Method                                               | Instead of simply filling username, email address and password, we may make use of more additional functions such as filling verification codes to identify a real email address.                                                                                                                                                                                                                                                                                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR1)                |
| AC11 | Purchase Logic                                                | In our current requirement specification, seller can confirm if a purchase is made to one of their selling items and sellers can confirm if their purchase is completed. But the logic of purchase is likely to change based on the efficiency of making a transaction or needs of our clients. This will occur at the module of require/complete orders from sellers/buyers.                                                                                          | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR16,FR17)          |
| AC12 | Feedback Attribute                                            | We may modify the attributes of buyer feedback based on the demand of clients or technical team. More adequate feedback can help clients or technical team to understand the defect of current system and maintain it efficiently.                                                                                                                                                                                                                                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR18,FR19)          |
| AC13 | User Validation Logic by Administrator                        | In our current requirement specification, admin can only validate users by basic information provided by them. It can not help admin predict this account is going to be used by a valid user. More optimized user validation logic is expected in the future.                                                                                                                                                                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR22)               |
| AC14 | User Status Change Logic by Administrator                     | In our current requirement specification, admin can only promote user to be admin by updating user information. It can not help admin predict this account is used by a valid user. More optimized user status change logic is expected in the future.                                                                                                                                                                                                                 | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR22)               |
| AC15 | Searching Algorithm                                           | The selection of searching algorithm to be used can change based on the efficiency of compliation and the performance of the system.                                                                                                                                                                                                                                                                                                                                   | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR13)               |
| AC16 | Community Data                                                | The attributes of community data may change as well. We may add additional necessary attributes for data analysis or remove some unnecessary ones for improving system performance. The format of community data is also likely to change for the sake of programming. It will occur at the module of adding/querying/deleting/updating information for a community.                                                                                                   | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional(FR20)               |
| AC17 | UI for product listings on homepage                           | number of items displayed, the size of thumbnail pictures, information provided as brief, and color schemes may subject to changes brought by changes in requirement specifications by the client or different supporting environment of browsers.                                                                                                                                                                                                                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC18 | Background photo and slogan on homepage                       | As an eye-catching component to attract customer attention, the background photo and slogan may subject to changes of marketing strategies of the client.                                                                                                                                                                                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC19 | UI for product specification page                             | layout of necessary pieces of information, including name, price, address and description may subject to changes, as requested by our client. These changes include the order of information displayed, the way to create emphasis and layers, and the amount of information.                                                                                                                                                                                          | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC20 | UI for purchase unit embedded into product specification page | The designs of call-to-action buttons may subject to changes to enhance user experience                                                                                                                                                                                                                                                                                                                                                                                | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC21 | UI for user registration page                                 | The layout and design for input fields of username, password, email address, community location and option for administrator log-in may subject to changes to enhance user experience                                                                                                                                                                                                                                                                                  |                                                                                                                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces |
| AC22 | UI for log-in page                                            | The layout and design for input fields of user email address and password may subject to changes                                                                                                                                                                                                                                                                                                                                                                       | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC23 | Layout of transaction records                                 | number of transactions displayed on each section, amount of information displayed for each item, and the layout of transactions may subject to changes                                                                                                                                                                                                                                                                                                                 | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC24 | Layout of shooping cart                                       | visual design of the shopping cart, the number of items displayed per page, the amount of information displayed for each item, button designs associated with each item, the design of call-to-action button for check-out may subject to changes as requested by the client                                                                                                                                                                                           | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |
| AC25 | UI for creating and editing items                             | The visual organization of input fields may change, according to the request made by the client                                                                                                                                                                                                                                                                                                                                                                        | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces               |

### 2.2 Unlikely Changes

| ID  | Changes             | Rationale                                                                                                                                                                                                  | Links to SRS                                                                                           |
| --- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| UC1 | Developing Tools    | We have decided to use React as our developing tool for this project. It is a perfect fit for our front-end design. And we also decided to use DJANGO for our back-end design and Postgresql for database. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#353-maintainability |
| UC2 | Cost                | The cost for this project should be reasonable and less than a thousand dollars, due to tight budget on our client. We need to understand the unchanged maximum boundary of the cost.                      | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost            |
| UC3 | Software Developers | Our team members are fixed and no more developers is expected to join in this moment.                                                                                                                      | NA                                                                                                     |
| UC4 | Project Form        | We are sure that our software is in the form of web app.                                                                                                                                                   | NA                                                                                                     |
| UC5 | Project Goal        | The project goal is to introduce blockchain currency for transactions within specific communities in Canada, US and Brazil.                                                                                | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#12-product-scope    |
| UC6 | Input/Output Device | Input: Keyboard; Output: Screen                                                                                                                                                                            | NA                                                                                                     |

## 3. Concepts

There are three main categories of concepts in this document. The first one is related to the software quality and software engineering principles. The second one is related to the web application architecture and the last category of concepts is the specific algorithm and design details.

- Software Engineering concepts:

The usability, reusability, maintainability will be considered as the most important qualities when design the web application and anticipation of change is the key principle when decompose the system.

- Web Application Architecture Concepts:

The web application consists of a front-end and a back-end. The front-end includes all the user interfaces that the user sees and interacts within the browser, and the back-end stores and manipulates data. The front-end and back-end communicates through the restful API.

![avatar](https://github.com/yef2019/src/blob/master/img/webArchitecture.png)

- Algorithms and Design Details:
  The CRUD operations will be the basic manipulation in the back-end because all the data will store in a database. Except that, searching and sorting will be important items according to the requirement specification.

The following table shows the meaningful concepts in this document and their definition.

| No. | Concept             | Definition                                                                                                                                                                                                                                                                                                         | Run-time/Design time     | Reference Links                                                          |
| --- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------ | ------------------------------------------------------------------------ |
| C1  | Information Hiding  | Encapsulate changeable design decisions as implementation secrets within module implementations, and implementation secrets are hidden to clients and they can by changed if they do not affect the interface.                                                                                                     | Design time              | https://www.sciencedirect.com/topics/computer-science/information-hiding |
| C2  | High Cohesion       | Each module should only have attributes and methods related to the central job that the module focus on                                                                                                                                                                                                            | Design time              | https://www.educative.io/edpresso/definition-high-cohesion               |
| C3  | Low Coupling        | Each modlue does not depend on other modlues strongly. Any change within the module will not impact the other modules if the interfaces between them do not change                                                                                                                                                 | Design time              | https://en.wikipedia.org/wiki/Coupling_(computer_programming)            |
| C4  | Category            | The Category in this web application refers product, service, competence currently. More categories or subcategories in each category might be added in future                                                                                                                                                     | Design time              | NA                                                                       |
| C5  | CRUD operation      | CRUD is the acronym for the four functions: create, read, update and delete, which are considered as the basic functionalities of a persistent storage application.                                                                                                                                                | Design time              | https://en.wikipedia.org/wiki/Create,_read,_update_and_delete            |
| C6  | Search Filter       | Search filter is an attribute that the user can refine the search results by some restricted condition                                                                                                                                                                                                             | Design time              | NA                                                                       |
| C7  | Sorting Algorithm   | A series of instructions that takes a sequence of object as an input, outputs a sorted sequence. The common sorting algorithms are Merge Sort, Insertion Sort, Bubble Sort, Quicksort, and Heapsort. We should consider the time complexity and space complexity when choose a sorting algorithm for this project. | Design Time              | https://brilliant.org/wiki/sorting-algorithms/                           |
| C8  | Numeriacal Order    | an permutations of a series of items by numbers in ascending order or descending order                                                                                                                                                                                                                             | Design Time              | NA                                                                       |
| C9  | Chronological Order | an permutations of a series of actions according to the time they happened                                                                                                                                                                                                                                         | Design Time              | NA                                                                       |
| C10 | Lexicographic Order | an permutations of a series of symbols or elements according to the alphabetical order of the dictionaries                                                                                                                                                                                                         | Design Time              | https://en.wikipedia.org/wiki/Lexicographic_order                        |
| C11 | Authentication      | The process to verify the identity of a user                                                                                                                                                                                                                                                                       | Run-time and Design time | https://blog.jscrambler.com/authentication-authorization-in-web-apps/    |

## 4 User Interface Components


## 5 Modules

| Module            | ID  | Secret                                                                                      | Interface                                                                                                                                                                                      | Anticipated Change |
| ----------------- | --- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| User              | M1  | User info attribute implementation & Database Interaction                                   | readUserInfo(userID), updateUserInfo(userID,userInfoObject), addUser(userInfoObj), deleteUser(userId)                                                                                             | AC1                |
| Category          | M2  | Category info attribute implementation & Database Interaction                               | readCategory(categoryId), updateCategory(categoryId,categoryInfoObj), deleteCategory(categoryId), addCategory(categoryInfoObj), readCategories()                                                   | AC2                |
| Order             | M3  | Orders Info attribute implementation & Database Interaction                                 | readOrder(OrderId), updateOrder(OrderId,OrderInfoObj), deleteOrder(OrderId), addOrder(OrderInfoObj), readOrdersOfUser(userId)                                                                      | AC3                |
| Item              | M4  | Items Info attribute implementation & Database Interaction                                  | readItem(ItemId), updateItem(ItemId,ItemInfoObj), deleteItem(ItemId), addItem(ItemInfoObj), readItems()                                                                                           | AC4                |
| Transaction       | M5  | Transactions Info attribute implementation & Database Interaction                           | readTransaction(TransactionId), addTransaction(TransactionInfoObj), readTransactionsForUser(userId)                                                                                              | AC7                |
| Wallet            | M6  | Transaction Module Interaction & Blockchain Module Interaction                              | readBalanceInfo(userId), readAccountHistory(userId), transferCreditTo(senderId,receiverId,creditUnit)                                                                                           | AC8                |
| LogIn             | M7  | Login Authentication Logic & User Module Interaction                                        | login(loginParams)                                                                                                                                                                             | AC9                |
| User SignUp       | M8  | User SignUp Required Info & Registration Logic & User Module Interaction                    | registerUser(signUpParams)                                                                                                                                                                     | AC10               |
| Purchase          | M9 | Purchasing Logic & Order Module Interaction & Database Interaction                          | buyerRequireOrder(buyerId,sellerId,itemId), sellerReceiveOrder(sellerId,orderId), sellerCompleteOrder(sellerId,orderId), buyerCompleteOrder(buyerId,orderId)                                      | AC11               |
| Feedback          | M10 | Feedbackend Info Attribute Implementation & Order Module Interaction & Database Interaction | addFeedback(buyerId,orderId,feedbackInfoObj), editFeedback(feedbackId,feedbackInfoObj), removeFeedback(feedbackId),readFeedback(feedbackId), readFeedbacksItem(itemId),  readFeedbacksUser(userId) | AC12               |
| Admin             | M11 | User Validation and Promotion Logic & User Module Interaction & Wallet Client Interaction   | validateUser(userId), promoteUserToAdmin(userId), adjustUserBalance(numberOfCredit)                                                                                                              | AC13,AC14          |
| Search            | M12 | Search algorithm and data structure & Database Interaction & Item Module Interaction        | search(keyword)                                                                                                                                                                                | AC15               |
| Community         | M13 | Community info attribute implementation & Database Interaction                              | readCommunity(communityId), updateCommunity(communityId,communityInfoObj), deleteCommunity(communityId),addCommunity(communityInfoObj), readCommunities()                                        | AC16               |
| Backend Client    | M14 | Backend API Endpoint & authentication protocol                                              | M1-M14 will have coresponding backend client interface in the both frontend and backend side                                                                                                   | AC5                |
| Blockchain Client | M15 | Blockchain API Endpoints & Authentication protocols                                         | readUserWalletInfo(userId), creditTransfer(user1Id,user2Id,creditUnit),  accountCreditAdjust(userId,creditUnit)                                                                                 | AC6                |

## 6. Traceability Matrix

| FR ID | Functional Requirement   | Module ID                       | Module Name |
| ----- | ------------------------ | ------------------------------- | ----------- |
| FR1   | user registration        | M1, M23                         |             |
| FR2   | user Login               | M18                             |             |
| FR3   | user Deletion            |                                 |             |
| FR4   | user Information update  | M2                              |             |
| FR5   | users information query  |                                 |             |
| FR6   | category creation        | M3, M6                          |             |
| FR7   | category delete          | M5                              |             |
| FR8   | category query           | M7                              |             |
| FR9   | item creation            | M13, M16                        |             |
| FR10  | item querying            | M17                             |             |
| FR11  | item update              | M14                             |             |
| FR12  | item delete              | m15                             |             |
| FR13  | item search              | M37                             |             |
| FR14  | item purchase            | M8, M9, M10, M11, M12, M20, M22 |             |
| FR15  | balance querying         | M19, M21                        |             |
| FR16  | purchase confirmation    | M24, M25                        |             |
| FR17  | purchase completion      | M26, M27                        |             |
| FR18  | feedbacks submission     | M28, M29, M30, M31              |             |
| FR19  | feedbacks query          | M32, M33                        |             |
| FR20  | community selection      | M38, M39, M40, M41, M42         |             |
| FR21  | balance update           | M36                             |             |
| FR22  | user validation          | M34                             |             |
| FR23  | Promote user to be admin | M35                             |             |

Table 3: Trace Between Functional Requirements and Modules

| Anticipated Changes | Modules |
| ------------------- | ------- |
| AC1                 | ?       |

Table 4: Trace Between Anticipated Changes and Modules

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
userInfoObj = tuple of (userid: string, user_name: string)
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
categoryInfoObj = tuple of (category_id: string, category_name: string)
S = set of categoryInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|getCategory|string |categoryInfoObj|category_not_found|
|updateCategory| string, categoryInfoObj| |category_not_found |
|deleteCategory|string | | category_not_found |
|addCategory|categoryInfoObj||ValueError|
|getCategories||set of categoryInfoObj||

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
orderInfoObj = tuple of (order_id: string, user_id: string, item_id: string, quantity: ℤ, transaction_time: Date, status: {paid, shipped, delivered, returned, cancelled, refunded})
S = set of orderInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readOrder|string |orderInfoObj|order_not_found|
|updateOrder| string, orderInfoObj| |order_not_found |
|deleteOrder|string | | order_not_found |
|addOrder|orderInfoObj||ValueError|
|readOrdersOfUser(userId)||set of orderInfoObj|user_not_found|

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
itemInfoObj = tuple of (item_id: string, stock_num: ℕ)
S = set of itemInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readItem|string |itemInfoObj|item_not_found|
|updateItem| string, itemInfoObj| |item_not_found |
|deleteItem|string | | item_not_found |
|addItem|itemInfoObj||ValueError|
|readItems()||set of itemInfoObj||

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
transactionInfoObj = tuple of (transaction_id: string, order_id: string, seller_id: string, buyer_id: string, transaction_date: Date, currency_amount: ℝ)
S = set of transactionInfoObj
##### Exported Access Programs
| Routine Name |  In  |  Out  | Exceptions |
| ------- | --- | --------------------------- | -------------------- |
|readTransaction|string |transactionInfoObj|transaction_not_found|
|addTransaction|transactionInfoObj| | transaction_not_found|
|readTransactionsForUser|string | set of transactionInfoObj | user_not_found |

#### Semantics
##### State Variables
S: set of transactionInfoObj
##### State Invariants
None
##### Access Routine Semantics
readTransaction(transactionID):
- output: out := obj such that (∃obj: S | (obj.transaction_id == transactionID) )
- exception: exc := (itemID ∉ S => transaction_not_found)


addTransaction(transactionInfoObj):
- transition: S = S ∪ {transactionInfoObj} 
- output: out := none
- exception: exc := invalid format of item object => ValueError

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
|transferCreditTo|string, string, ℤ | | user_not_found |

#### Semantics
##### State Variables
walletInfoObj = tuple of (user_id: string, balance: ℝ)
S: set of walletInfoObj
##### State Invariants
None
##### Access Routine Semantics
readBalanceInfo(userId):
- output: out := obj such that (∃obj: S | (obj.user_id == userId) )
- exception: exc := (userId ∉ S => transaction_not_found)


readAccountHistory(userId):
- output: out := Transaction.readTransactionsForUser(userId)
- exception: exc := (userId ∉ S => transaction_not_found)

transferCreditTo(senderId, receiverId, creditUnit):
- transition:  
obj.balance = obj.balance - creditUnit  where (∃obj: S | (obj.user_id == senderId) )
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
|login|TODO ||login_failed|

#### Semantics
##### State Variables

##### State Invariants
None
##### Access Routine Semantics
login(loginParams):
- transition:
- exception: 

#### Assumptions
None







## 8. SRS changes

A list of changes has been made based on the feedback for requirements and the above design details in this document, and the detail changes and the links are shown in the following table.

| No. | Changes                                                                                                                                                                                                                                                                                                                                                                              | Reasons                                                 | Links to SRS                                                                                                                                           | SRS Commits                                                                                                                                                  |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Update Use Case Diagram                                                                                                                                                                                                                                                                                                                                                              | Adding more functionalities for administrators and users | [1.3 Product Scope: Use Case Diagram](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)             | [update use case diagram(5552581)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                              |
| 2   | Update Use Case - User Management                                                                                                                                                                                                                                                                                                                                                    | Adding more functionality for administrators            | [1.3 Product Scope: PUC No. 5](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)                    | [add more functionalities for administrator and users(e3a8ab8)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history) |
| 3   | Update Use Case - Query Item/Currency Balance /Transaction History                                                                                                                                                                                                                                                                                                                   | Adding more functionality for users                     | [1.3 Product Scope: PUC No. 11](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope)                   | [add more functionalities for administrator and users(e3a8ab8)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history) |
| 4   | Update Stakeholders                                                                                                                                                                                                                                                                                                                                                                  | Adding the administrator as a stakeholder               | [2.4 Stakeholders](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#24-stakeholders)                                 | [add administrator as a stakeholder(81af0d3)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                   |
| 5   | Update Assumptions and Dependencies                                                                                                                                                                                                                                                                                                                                                  | Adding software design dependencies                     | [2.6 Assumptions and Dependencies](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#26-assumptions-and-dependencies) | [add software design dependencies(b4b3710)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                     |
| 6   | Update User Interface                                                                                                                                                                                                                                                                                                                                                                | Adding more details for UI                              | [3.1.1 User interface](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces)                         | [update user interfaces(0c99f64)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                               |
| 7   | Update Functional Requirement                                                                                                                                                                                                                                                                                                                                                        | Add three more functional requirements                  | [3.2 Functional](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#32-functional)                                     | [add three more functional requirements(7d833de)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)               |
| 9   | Number the quality requirements                                                                                                                                                                                                                                                                                                                                                      | For traceability                                        | [3.3 Quality of Service](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#33-quality-of-service)                     | [number the quality requirement(c3c1f5e)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                       |
| 10  | ?TA feedback: 3.3.1 What are these performance metrics based on? Would love references here.                                                                                                                                                                                                                                                                                         |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#331-performance                                                     |                                                                                                                                                              |
| 11  | ? TA feedback:what is the availability based on? Is this realistic?                                                                                                                                                                                                                                                                                                                  |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#334-availability                                                    |                                                                                                                                                              |
| 12  | ?TA feedback: how specifically will your product fit these compliance metrics? Also references, please.                                                                                                                                                                                                                                                                              |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#34-compliance                                                       |                                                                                                                                                              |
| 13  | ? TA feedback: I would love some more design details on how this is coming together. What kind of software specifics you might need. I know SRS isn't supposed to talk much about the solution space (you'll get into that in the project) but some speculation goes a long way. Where is this cost coming from? State what you're assumptions are even if they're bad ones for now. |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#35-design-and-implementation                                        |                                                                                                                                                              |
| 14  | Add sources of funding                                                                                                                                                                                                                                                                                                                                                               | feedback from SRS                                       | [3.5.6 Cost](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost)                                              | [number the quality requirement(c3c1f5e)](https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification/_history)                       |

## 9. Dependency Diagram

## 10. Significant Design

### 8.1 Architectural Design

---

As previously mentioned, this project will consist of multiple applications instead of a single monolithic application. It will have a web-frontend application, web-backend application and a blockchain application. It is designed to adapt Microservice architecture, for the benefits of easier development, increased resilience, improved scalability and rapid deployment. We will be using Docker to containerize our services and docker-compose to orchestrate the containers. The service will be running on the cloud with both the staging and production servers to enable better testing and debugging.

### 8.2 Modules Design

---

#### **Blockchain Module**

These are the core modules of the project. The modules exist in the Backend part of our project. The main functionality for it is to communicate with the Blockchain currency core from BlockchainBoyz. The major invariant consists of authentication tokens used to communicate with the Blockchain via API.

One of the most important parts is the security components that make sure the connections are secured and encrypted. Also, despite the inevitable occasional disrupted internet connections and service crash., we need to design the HTTP client components to be able to keep the credit transactions operations consistent on both the backend side and blockchain side.

For the implementation of the security part, HTTPS/TLS will be utilized at all times. We will also use OAuth to improve authentication ability. Hasing of all the tokens and secrets will take place before initiating any connections. We will append a timestamp on each request and restricted the server so that it will only take requests within valid time.

For data consistency, we will adapt event-driven architecture while designing our blockchain module. Any credit-related operations will be treated as an atomic event to keep the credit data consistent.

#### **Search Module**

The search module is another module that is worth talking about. We need to provide users with a search function for them to search for existing items using keywords. Achieving that from the ground up is itself a major project so we must take the help from other open-source projects. We plan to implement Elastic Search into our backend while utilizing MongoDB for JSON data storage.

#### **Backend Client Module**

We expect that as the number of users increasing, the data interaction between the frontend and the backend is likely to increase at a rapid speed. Improperly designed backend client module in the frontend part and the API endpoints in the backend part are likely to be a performance pit. Thus we will utilize GraphQL as our API protocol for the benefit of reduced unnecessary data transmission and better responding time.

The major invariants in the module will be the access token that authenticates the call, existing in the frontend client.

## 11. User Interface Specification

UI wireframe
