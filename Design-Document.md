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

Table of Contents
=================
* [Revision History](#revision-history)
* 1 [Introduction](#1-introduction)
* 2 [Anticipated and Unlikely Changes](#2-Anticipated-and-Unlikely-Changes)
  * 2.1 [Anticipated Changes](#21-Anticipated-Changes)
  * 2.2 [Unlikely Changes](#22-Unlikely-Changes)  
* 3 [Concepts](#3-Concepts)
* 4 [Modular Decomposition](#4-Modular-Decomposition)
	* 4.1 [Architecture Overview](#41-Architecture-Overview)
	* 4.2 [User Interface Components](#42-User-Interface-Components)
	* 4.3 [Modules](#43-Modules)
* 5 [Module Interface Specification](#5-Module-Interface-Specification)
* 6 [SRS changes](#6-SRS-changes)
* 7 [Dependency Diagram](#7-Dependency-Diagram)
* 8 [Significant Design](#8-Significant-Design)
* 9 [User Interface Specification](#9-User-Interface-Specification)	

## Revision History
| Version | Date    | Reason For Changes  | 
| ---- | ------- | ------------------- | 
|    |  | |

## 1. Introduction

## 2. Anticipated and Unlikely Changes
### 2.1 Anticipated Changes

### 2.2 Unlikely Changes

## 3. Concepts

A list of concepts pertaining to your problem domain, and whether these concepts are design-time entities or run-time entities.
      For example, if 'sorting' was an important item in your problem domain, then 'permutations' would be an important concept too; however, it is extremely unusual for permutations to exist in code, they are a design-time concept in most sorting algorithms. In the same domain, comparison functions are another concept, but needs to exist at run-time (when sorting proper names or addresses, the comparison functions involved are highly non-trivial if one is to respect usual conventions). There will be overlap between these and points 1-2 above.  (The specification for sorting says:There exits a permutation of the input such that If you apply it, the output is ordered  )
      
| No. |  Concept   | Definition  | Run-time/Design time  | Reference Links  | 
| ---- | ------- | -------------- | ------------------- |------------------- |
| C1   |  Web Server | |   | https://en.wikipedia.org/wiki/Web_server  |  
| C2   |  Brower Client | |   |    |  
| C3   |  SQL | |   |  https://en.wikipedia.org/wiki/SQL  | 
| C4   |  Keyword Searching Algorithm | |   |    |
| C5   | Sorting Algorithm | |   |    |
| C6   | Numeriacal Order | |   |    |
| C7   | Chronological Order  | |   |    |
| C8   |  Lexicographic Order   | |   |    |
| C9   | Authentication  | |  Run-time and Design time |   https://docs.microsoft.com/en-us/aspnet/web-api/overview/security/authentication-and-authorization-in-aspnet-web-api |
| C10   |   | |   |    |


## 4. Modular Decomposition

### 4.1 Architecture Overview

### 4.2 User Interface Components
The UI component tree of the web application are shown in the following diagram. The detail wireframe of each UI will provided in section 9.
![avatar](https://github.com/yef2019/src/blob/master/img/UI_Component_Tree_Diagram.jpg)

### 4.3 Modules

## 5. Module Interface Specification

## 6. SRS changes
 A list of changes have been made based on the feedback for requirements and the above design details in this document. 

| No. |  Changes   | Reasons  | Links  | 
| ---- | ------- | -------------- | ------------------- |
| 1   | Update Use Case Diagram |  Adding more functionalities for adminitrators and users  |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (Use Case Diagram)  | 
| 2   |  Update Use Case - User Management    | Adding more functionality for administrators | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (PUC No. 5)  | 
| 3   |  Update Use Case  - Query Item/Currency Balance /Transaction History | Adding more functionality for users| https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (PUC No. 11)  | 
| 4   |  Update Stakeholders | Adding the administrator as a stakeholder |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#24-stakeholders | 
| 5   |  Update Assumptions and Dependencies | Adding software design dependencies |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#26-assumptions-and-dependencies | 
| 6   | Update User Interface  | Adding more details for UI |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#311-user-interfaces|
| 7   | ? Update  Functional Requirement?  | improvement  |  |
| 9   | Number the quality requirements | For traceability | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#33-quality-of-service |
| 10   |?TA feedback: 3.3.1 What are these performance metrics based on? Would love references here.    |  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#331-performance  | 
| 11  | ? TA feedback:what is the availability based on? Is this realistic? |  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#334-availability  | 
| 12   | ?TA feedback: how specifically will your product fit these compliance metrics? Also references, please.  |  |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#34-compliance | 
| 13   | ? TA feedback: I would love some more design details on how this is coming together. What kind of software specifics you might need. I know SRS isn't supposed to talk much about the solution space (you'll get into that in the project) but some speculation goes a long way. Where is this cost coming from? State what you're assumptions are even if they're bad ones for now. |  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#35-design-and-implementation  | 
| 14  | Add sources of funding  |  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost  |

## 7. Dependency Diagram

## 8. Significant Design

## 9. User Interface Specification
   UI wireframe