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


### 4.3 Modules

## 5. Module Interface Specification

## 6. SRS changes
A list of changes that you made to your SRS, because you learned of mistakes, or simply needed improvements, because of doing the above.

change No.1 to 9 : the feedback from SRS  

| No. |  Changes   | Reasons  | Links  | 
| ---- | ------- | -------------- | ------------------- |
| 1   | update the use case diagram |  correct the mistakes |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (Use Case Diagram)  | 
| 2   |  add more functionality for administrator | | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#13-product-scope (PUC No. 5)  | 
| 3   |  add the administrator as the a stakeholder |  |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#24-stakeholders | 
| 4   |  add software design dependencies |  |  https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#26-assumptions-and-dependencies | 
| 5   |? 3.3.1 What are these performance metrics based on? Would love references here.    |  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#331-performance  | 
| 6   | ? what is the availability based on? Is this realistic? |  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#334-availability  | 
| 7   | ? how specifically will your product fit these compliance metrics? Also references, please.  |  |   | 
| 8   | ? I would love some more design details on how this is coming together. What kind of software specifics you might need. I know SRS isn't supposed to talk much about the solution space (you'll get into that in the project) but some speculation goes a long way. Where is this cost coming from? State what you're assumptions are even if they're bad ones for now. |  |   | 
| 9   | Add sources of funding  |  | https://github.com/LiyangW/Ingenuity-Incubator-4zp6/wiki/Requirement-Specification#356-cost  |
| 10   |  |  |  |
| 11   |  |  |  |
| 12   |  |  |  |
| 13   |  |  |  |
| 14   |  |  |  |
| 15   |  |  |  |
## 7. Dependency Diagram

## 8. Significant Design

## 9. User Interface Specification
   UI wireframe