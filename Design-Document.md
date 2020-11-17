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
- 4 [Modular Decomposition](#4-modular-decomposition)
  - 4.1 [Architecture Overview](#41-architecture-overview)
  - 4.2 [User Interface Components](#42-user-interface-components)
  - 4.3 [Modules](#43-modules)
- 5 [Module Interface Specification](#5-module-interface-specification)
- 6 [SRS changes](#6-srs-changes)
- 7 [Dependency Diagram](#7-dependency-diagram)
- 8 [Significant Design](#8-significant-design)
- 9 [User Interface Specification](#9-user-interface-specification)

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
- Section 4 provides the overview of the software architecture, a list of modules and their secrets and the traceability matrices for tracking the requirements
- Section 5 provides the detailed interfaces of each module
- Section 6 provides the changes that have been made for SRS after designing the web application in details
- Section 7 provides the use relationship between all modules
- Section 8 provides a list of significant design in some modules
- Section 9 provides the detailed UI/UX design at the level of individual pages

## 2. Anticipated and Unlikely Changes

A list of anticipated changes (and its rationale).
These are the things that might change in the future, either during your implementation, or in some potential future life for your project. Common items here are a) data representation, b) behaviour, c) hardware specifics, d) configuration, e) security requirements. There are, of course, many more categories, the above are just for illustration. The rationale should trace back to the SRS (hopefully with explicit links).
A list of unlikely changes (and rationale).
These are the things that are basically imposed on you externally. They can be in all the same categories as the anticipated changes but, for one reason or another (that you should document), will not change. These are things that you can rely on. The rationale should trace back to the SRS (hopefully with explicit links).

### 2.1 Anticipated Changes

| ID  | Changes                                              | Rationale                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Links to SRS                                                                                                           |
| --- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| AC1 | Representation of Involved Data                      | The representation form of relative data on user information, categories, items, purchase history and wallet is expected to change for optimizing the layout of front-end design. For example, it is possible to change the representation of each items for the principle of user experience best practice.                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#34-compliance                       |
| AC2 | Functional Updates for Actors or the Software System | The clients are likely to update their requirements in the process of sofeware development, and we are supposed to modify our SRS for satisfying their demands. Therefore, adding or cutting functions for actors or the software system is highly possible. We need to anticipate those functional changes.                                                                                                                                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (Use Case Diagram) |
| AC3 | Configuration                                        | The application is expected to be installed in various configuration systems, including Windows, Mac OS, Android, IOS, Linux systems and so on. Additionally, it should be viewed in varied kinds of browsers, including Internet Explorer 4.0 or later, Netscape Navigator/Communicator 3.0 or later, and the America Online web browser version 3.0 or later. Thus it should be changable for being compatible with configuration systems and browsers. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#351-installation                    |
| AC4 | Security Requirements                                | It is possible for software developers to keep optimizing safety requirements for the application. We may enhance the level of software safety by utilizing more advanced algorithms or principles. For instance, we may introduce the method of using uppercase letters, lowercase letters, special symbols and numbers for strengthening the privacy of actors passwords. The level of security depends on the ongoing changes of client needs.         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#332-security                        |
| AC5 | Project Scope                                        | This application is initially designed for communities in Canada, US and Brasil, and is expected to be enlarged for more regions all over the world in the future.                                                                                                                                                                                                                                                                                        | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#352-distribution                    |
| AC6 | Performance                                          | As the change of user number, we may modify the capacity of this application and use some advanced algorithms with higher efficiency to enhance system performance. These changes are based on the number of users and further software optimization.                                                                                                                                                                                                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#331-performance                     |
| AC7 | Cost                                                 | The current cost plan is roughly estimated. The amount of required funds is expected to change with different factors, such as possible price raise on renting a server to host the application.                                                                                                                                                                                                                                                          | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost                            |
| AC8 | Verification Methods                                 | As the functional requirement changes, we need to update our verification methods as well. We may also need to replace some current methods with more efficient ones.                                                                                                                                                                                                                                                                                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#4-verification                      |

### 2.2 Unlikely Changes

| ID  | Changes                | Rationale                                                                                                                                                                             | Links to SRS                                                                                                   |
| --- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| UC1 | Developing Tools       | We have decided to use React as our developing tool for this project. It is a perfect fit for our front-end design.                                                                   | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#353-maintainability         |
| UC2 | Cost                   | The cost for this project should be reasonable and less than a thousand dollars, due to tight budget on our client. We need to understand the unchanged maximum boundary of the cost. | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost                    |
| UC3 | Software Developers    | Our team members are fixed and no more developers is expected to join in this moment.                                                                                                 | none                                                                                                           |
| UC4 | Definition of Category | The categories are clearly defined as product/service/competence in this problem set.                                                                                                 | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (PUC No.6) |

## 3. Concepts

A list of concepts pertaining to your problem domain, and whether these concepts are design-time entities or run-time entities.
For example, if 'sorting' was an important item in your problem domain, then 'permutations' would be an important concept too; however, it is extremely unusual for permutations to exist in code, they are a design-time concept in most sorting algorithms. In the same domain, comparison functions are another concept, but needs to exist at run-time (when sorting proper names or addresses, the comparison functions involved are highly non-trivial if one is to respect usual conventions). There will be overlap between these and points 1-2 above. (The specification for sorting says:There exits a permutation of the input such that If you apply it, the output is ordered )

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

## 4. Modular Decomposition

| Module                                | ID  | Secret                                                                                 | Interface Input                                  | Interface Output            | Anticipated Change |
| ------------------------------------- | --- | -------------------------------------------------------------------------------------- | ------------------------------------------------ | --------------------------- | ------------------ |
| User Info Read                        | M1  | User info attribute details & backend api interface                                    | readUserInfo(username)                           | userInfoObject              | AC1,AC5            |
| User Info Update                      | M2  | User info attribute details & backend api interface                                    | updateUserInfo(username,userInfoObject)          | updatedUserInfoObject       | AC1,AC5            |
| Category Info Read                    | M3  | Category info attribute details & backend api interface                                | getCategory(categoryId)                          | CategoryInfoObject          | AC2,AC5            |
| Category Info Update                  | M4  | Category info attribute details & backend api interface                                | updateCategory(categoryId,categoryInfoObj)       | updatedCategoryInfoObject   | AC2,AC5            |
| Category Delete                       | M5  | backend api interface                                                                  | deleteCategory(categoryId)                       | None                        | AC5                |
| Category Add                          | M6  | Categories Info attribute & backend api interface                                      | addCategory(categoryInfoObj)                     | CategoryInfoObject          | AC2,AC5            |
| Get Categories                        | M7  | Categories Info attribute & backend api interface                                      | getCategories()                                  | listOf(categoryInfoObj)     | AC2,AC5            |
| Order Info Read                       | M8  | Orders Info attribute & backend api interface                                          | getOrder(OrderId)                                | OrderInfoObj                | AC3,AC5            |
| Order Info Update                     | M9  | Orders Info attribute & backend api interface                                          | updateOrder(OrderId,OrderInfoObj)                | updatedOrderInfoObj         | AC3,AC5            |
| Order Delete                          | M10 | Orders Info attribute & backend api interface                                          | deleteOrder(OrderId)                             | None                        | AC3,AC5            |
| Order Add                             | M11 | Orders Info attribute & backend api interface                                          | addOrder(OrderInfoObj)                           | OrderInfoObj                | AC3,AC5            |
| Get Orders                            | M12 | Orders Info attribute & backend api interface                                          | getOrders()                                      | listOf(OrderInfoObj)        | AC3,AC5            |
| Item Info Read                        | M13 | Items Info attribute & backend api interface                                           | getItem(ItemId)                                  | ItemInfoObj                 | AC4,AC5            |
| Item Info Update                      | M14 | Items Info attribute & backend api interface                                           | updateItem(ItemId,ItemInfoObj)                   | updatedItemInfoObj          | AC4,AC5            |
| Item Delete                           | M15 | Items Info attribute & backend api interface                                           | deleteItem(ItemId)                               | None                        | AC4,AC5            |
| Item Add                              | M16 | Items Info attribute & backend api interface                                           | addItem(ItemInfoObj)                             | ItemInfoObj                 | AC4,AC5            |
| Get Items                             | M17 | Items Info attribute & backend api interface                                           | getItems()                                       | listOf(ItemInfoObj)         | AC4,AC5            |
| LogIn                                 | M18 | Login Authentication Logic & Backend authentication protocol & user info attributes    | login(loginParams)                               | userInfoObj                 | AC1,AC8,AC5        |
| User Balance Info                     | M19 | Blockchain Currency api interface & Backend api interface                              | getBalanceInfo(userId)                           | currentCreditAmount         | AC5,AC6            |
| Get Transaction Detail                | M20 | Blockchain Currency api interface & Backend api interface & Transaction data attribute | getTransaction(transactionId)                    | transactionsInfoObj         | AC5,AC6,AC7        |
| User Transaction History              | M21 | Blockchain Currency api interface & Backend api interface & Transaction data attribute | getTransactionHistory(userId)                    | listOf(transactionsInfoObj) | AC5,AC6,AC7        |
| Transfer Credit                       | M22 | Blockchain Currency api interface & Backend api interface                              | transferCreditTo(senderId,receiverId,creditUnit) | transactionInfoObj          | AC5,AC6,AC7        |
| User SignUp                           | M23 | User SignUp Required Info & Backend api Interface                                      | registerUser(signUpParams)                       | userInfoObj                 | AC5,AC9            |
| Buyer Require Order                   | M24 | process of purchasing & Order Info Attribute & Backend api Interface                   | buyerRequireOrder(buyerId,sellerId,itemId)       | orderInfoObj                | AC3,AC10,AC5       |
| Seller Receive Order                  | M25 | process of purchasing & Order Info Attribute & Backend api Interface                   | sellerReceiveOrder(sellerId,orderId)             | updatedOrderInfoObj         | AC3,AC10,AC5       |
| Seller Complete Order                 | M26 | process of purchasing & Order Info Attribute & Backend api Interface                   | sellerCompleteOrder(sellerId,orderId)            | updatedOrderInfoObj         | AC3,AC10,AC5       |
| Buyer Receive Order                   | M27 | process of purchasing & Order Info Attribute & Backend api Interface                   | buyerCompleteOrder(buyerId,orderId)              | updatedOrderInfoObj         | AC3,AC10,AC5       |
| Add Feedback to Order                 | M28 | Feedbackend Info Attribute & Backend api Interface                                     | addFeedback(buyerId,orderId,feedbackInfoObj)     | None                        | AC11,AC5           |
| Update Feedback                       | M29 | Feedbackend Info Attribute & Backend api Interface                                     | editFeedback(feedbackId,feedbackInfoObj)         | updatedFeedbackInfoObj      | AC11,AC5           |
| Delete Feedback                       | M30 | Feedbackend Info Attribute & Backend api Interface                                     | removeFeedback(feedbackId)                       | None                        | AC11,AC5           |
| Read Feedback                         | M31 | Feedbackend Info Attribute & Backend api Interface                                     | readFeedback(feedbackId)                         | feedbackendInfoObj          | AC11,AC5           |
| Get Feedbacks of Item                 | M32 | Feedbackend Info Attribute & Backend api Interface                                     | getFeedbacksItem(itemId)                         | listOf(feedbackInfoObj)     | AC11,AC5           |
| Get Feedbacks of User                 | M33 | Feedbackend Info Attribute & Backend api Interface                                     | getFeedbacksUser(userId)                         | listOf(feedbackInfoObj)     | AC11,AC5           |
| Admin to Validate User Signups        | M34 | New User Validation Logic & User Info Attribute                                        | validateUser(userId)                             | updatedUserInfoObj          | AC12, AC1          |
| Admin to Promote User to be Admin     | M35 | User Promotion Logic & User Info Attribute                                             | promoteUserToAdmin(userId)                       | updatedUserInfoObj          | AC13,AC1           |
| Admin to Adjust User's Credit Balance | M36 | Blockchain Currency api interface & Backend api interface                              | adjustUserBalance(numberOfCredit)                | transactionInfoObj          | AC5,AC6,AC7        |
| Search                                | M37 | Search algorithm and data structure                                                    | search(keyword)                                  | listOf(itemInfoObj)         | AC14,AC4           |
| Community Info Read                   | M38 | Community info attribute details & backend api interface                               | getCommunity(communityId)                        | CommunityInfoObject         | AC5,AC5            |
| Community Info Update                 | M39 | Community info attribute details & backend api interface                               | updateCommunity(communityId,communityInfoObj)    | updatedCommunityInfoObject  | AC15,AC5           |
| Community Delete                      | M40 | backend api interface                                                                  | deleteCommunity(communityId)                     | None                        | AC5                |
| Community Add                         | M41 | Community Info attribute & backend api interface                                       | addCommunity(communityInfoObj)                   | CommunityInfoObject         | AC15,AC5           |
| Get Community                         | M42 | Community Info attribute & backend api interface                                       | getCommunity()                                   | listOf(communityInfoObj)    | AC15,AC5           |

## 5. Traceability Matrix

| FR ID|  Functional Requirement |Module ID  |Module Name   |
| ---- | ------- | ------- | ------- |	
| FR1 | user registration | M1, M23 |  |
| FR2 | user Login |  M18 |  |
| FR3 | user Deletion |  |  |
| FR4 | user Information update | M2  |  |
| FR5 | users information query |   |  |
| FR6 | category creation |  M3, M6 |  |
| FR7 | category delete|  M5 |  |
| FR8 | category query |  M7 |  |
| FR9 | item creation | M13, M16  |  |
| FR10 | item querying | M17  |  |
| FR11 | item update | M14 |  |
| FR12 | item delete | m15 |  |
| FR13 | item search | M37 |  |
| FR14 | item purchase |  M8, M9, M10, M11, M12, M20, M22 |  |
| FR15 | balance querying | M19, M21   |  |
| FR16 | purchase confirmation |  M24, M25 |  |
| FR17 | purchase completion |  M26, M27 |  |
| FR18 | feedbacks submission |  M28, M29, M30, M31 |  |
| FR19 | feedbacks query |  M32, M33 |  |
| FR20 | community selection |  M38, M39, M40, M41, M42 |  |
| FR21 | balance update |  M36 |  |
| FR22 | user validation | M34   |  |
| FR23 | Promote user to be admin | M35  |  |

Table 3: Trace Between Functional Requirements and Modules

| Anticipated Changes| Modules   |	
| ---- | ------- | 	
|   AC1   |      ?   |	
Table 4: Trace Between Anticipated Changes and  and Modules	

## 5. Module Interface Specification

## 6. SRS changes

A list of changes have been made based on the feedback for requirements and the above design details in this document.

| No. | Changes                                                                                                                                                                                                                                                                                                                                                                              | Reasons                                                 | Links                                                                                                                  |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 1   | Update Use Case Diagram                                                                                                                                                                                                                                                                                                                                                              | Adding more functionalities for adminitrators and users | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (Use Case Diagram) |
| 2   | Update Use Case - User Management                                                                                                                                                                                                                                                                                                                                                    | Adding more functionality for administrators            | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (PUC No. 5)        |
| 3   | Update Use Case - Query Item/Currency Balance /Transaction History                                                                                                                                                                                                                                                                                                                   | Adding more functionality for users                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (PUC No. 11)       |
| 4   | Update Stakeholders                                                                                                                                                                                                                                                                                                                                                                  | Adding the administrator as a stakeholder               | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#24-stakeholders                     |
| 5   | Update Assumptions and Dependencies                                                                                                                                                                                                                                                                                                                                                  | Adding software design dependencies                     | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#26-assumptions-and-dependencies     |
| 6   | Update User Interface                                                                                                                                                                                                                                                                                                                                                                | Adding more details for UI                              | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces                 |
| 7   | ? Update Functional Requirement?                                                                                                                                                                                                                                                                                                                                                     | improvement                                             |                                                                                                                        |
| 9   | Number the quality requirements                                                                                                                                                                                                                                                                                                                                                      | For traceability                                        | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#33-quality-of-service               |
| 10  | ?TA feedback: 3.3.1 What are these performance metrics based on? Would love references here.                                                                                                                                                                                                                                                                                         |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#331-performance                     |
| 11  | ? TA feedback:what is the availability based on? Is this realistic?                                                                                                                                                                                                                                                                                                                  |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#334-availability                    |
| 12  | ?TA feedback: how specifically will your product fit these compliance metrics? Also references, please.                                                                                                                                                                                                                                                                              |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#34-compliance                       |
| 13  | ? TA feedback: I would love some more design details on how this is coming together. What kind of software specifics you might need. I know SRS isn't supposed to talk much about the solution space (you'll get into that in the project) but some speculation goes a long way. Where is this cost coming from? State what you're assumptions are even if they're bad ones for now. |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#35-design-and-implementation        |
| 14  | Add sources of funding                                                                                                                                                                                                                                                                                                                                                               |                                                         | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost                            |

## 7. Dependency Diagram

## 8. Significant Design

## 9. User Interface Specification

UI wireframe
