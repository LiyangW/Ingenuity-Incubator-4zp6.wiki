# COMPSCI 4ZP6: Capstone Project Meeting Minutes 05
**Project Name:**       Ingenuity Incubator <br>
**Time:**               Dec 10, 2020 10:00am-10:32am  <br>
**Attendees :**         
 * Client: Dr. Benson Honig
 * Team Aquafina: Liyang Wang, Shanghong Shen, Kexin Liu, Weijie Liang, Fang Ye

**Meeting Objective:** Functional Requirements Discussion <br>

## Meeting Agenda
   * Check-in(10:00am)
   * Team Aquafina discussed the delivery process, source of Reframery currency, and transaction status with Dr. Benson Honig (10:00-10:25)
   * Team Aquafina presented the initial prototype to Dr. Benson Honig (10:25-10:32)
   * Check-out(10:32am)

## Discussion
* Discussion about the delivery process
  * Fang confirmed whether the seller should pay in Reframery currency or actual currency for delivery service when the product needed to ship to the buyer.
  * Dr. Benson Honig answered that the fee should be paid by the seller in actual currency, which had already been paid by the buyer in Reframery currency when the order placed. The seller should upload the tracking number on the website to allow the buyer to track the item but the shipping cost should be invisible to the buyer. 

* Discussion about the source of Reframery currency
  * Shanghong asked how could a buyer gain Reframery currency except selling products or services.  
  * Dr. Benson Honig answered that all users could buy Reframery currency with actual currency at any time, but the reverse transaction (selling Reframery currency for actual currency) was limited and possibly restricted to once a month. 
  * Dr. Benson Honig would like to integrate PayPal into the checkout process when the user bought Reframery currency with actual currency, and there would be a bank account for each country dealing with the transaction between Reframery currency and actual currency.
  * Liyang and Kexin would be responsible for implementing this functionality.

* Discussion about the transaction status
  * Team Aquafina asked the blockchain would take a few minutes to complete a transaction, would it be better to leave the transaction pending during this time or marked it completed and had it continue running in the backend. 
  * Dr. Benson Honig answered it was okay to have the users wait for the transaction to be completed. Pending would be fine.
  * Shanghong raised a question that what if two buyers placed the order on the same service. Dr. Benson Honig agreed with Fang's suggestion that when the buyer placed an order on the service, it was pending until the seller finalized it. The seller could contact the buyer to either confirm the order or cancel it (Given the circumstance that for a lawn mowing service, the buyer lives far away from the seller so the seller would not like to take this order). Dr. Benson Honig added that the seller could list his or her available time in the description of the item page. 

* A quick walk-through of our first prototype
  * Dr. Benson Honig agreed with Fang's idea of having two types of administrators. A super administrator was the only one who had the authority to update the user's balance, while other administrators were restricted to other tasks. 
  * Dr. Benson Honig suggested that he would like the rating of the product represented in star rating icon rather than text (e.g. three stars -> ⭐︎⭐︎⭐︎) and have the country displayed in the product's location.

* Other suggestions from Dr. Benson Honig
   * The seller should have an option to add taxes on the products/ services they sell.
 

## Action items  
   * Team Aquafina will work on integrating the mockup UI into our second prototype.
   * Team Aquafina will discuss with team BlockchainBoyz for the API needed from the backend.




