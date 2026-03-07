# Concurrent-programming-java-project-Production-plant
Independent educational concurrent programming project made in Java and Javafx. <br>
Minecraft-like graphics are not mine and belong to their owners.
## 1. Task content:
### Basic requirements: 
a. the number of sequential processes should be chosen judiciously so as to maintain the readability of the interface and at the same time enable the visualization of representative examples, <br>
b. the source code of the program must be constructed in such a way that the number of sequential processes can be modified “freely” (except for tasks with a strictly defined number of processes), <br>
c. graphical representation of concurrent processes, <br>
d. reading default input data from a formatted text data file (xml, properties, others), <br>
e. possibility to modify input data via GUI. <br>
Problem do rozwiązania: <br>
# Production plant <br>
Assumptions: <br>
The production plant manufactures products of the same type on several lines using 
two types of raw materials. <br>
Different types of raw materials are stored in separate warehouses, which 
are supplied exclusively by one truck.  <br>
Raw materials of a given type are delivered when the stock in the warehouse falls below 
a predetermined level. <br>
The production of goods on the line takes a random amount of time. Finished goods are transferred from the line to the output warehouse, from which they are taken at random intervals in the form of packages (a fixed number of items).  <br>
### My modification: 
The production plant manufactures products of the same type on several lines using 
two types of raw materials. 
Raw materials of different types are stored in separate warehouses, which 
are supplied exclusively by one truck. Raw materials of a given type are delivered when the stock in the warehouse falls below 
a predetermined level. 
The production of products on the line takes a random amount of time. Finished products are transferred from the line to the output warehouse, from which they are taken at random intervals in the form of packages (a fixed number of items).   
## 2. Synthetic description of the problem 
The aim of the project is to simulate the operation of a production plant with multiple 
lines manufacturing products from two types of raw materials. The raw materials are delivered to the appropriate warehouses by a single truck. Production and collection of products takes place at random intervals, and the key issue is the coordination of deliveries and production with limited resources. 
## 3. List of own sequential processes 
Resource warehouse (two separate ones) – stores specific raw materials. In 
the event of a drop below the critical point (pK), it calls a car from section 1 to 
bring the resource. It participates in “negotiating” with the production line (see Production line). 
Production line – consumes raw materials and manufactures products; when it runs out of 
products and resources, it searches for a resource warehouse that has a specific quantity (1) and type of resource, then calls a car from section 2. When it has a finished product, it calls a car in section 3. 
Output warehouse - shared by all production lines and the recipient of 
packages (car in section 4).    
## 4. List of shared resources 
Cars - shared between warehouses (raw materials and output) and production lines. 
## 5. List of highlighted synchronization points 
I have named these points sections. In my program, I have highlighted 4 sections:  <br>
Section 1: Delivery of raw materials to the resource warehouse – only when the 
stock level falls below the threshold.  <br>
Section 2: Raw material collection by the production line – only possible when 
the raw material is available.  <br>
Section 3: Adding a product to the output warehouse – requires checking 
the available space.  <br>
Section 4: Collection of packages from the output warehouse – requires adequate 
stock. <br>
# 6. List of synchronization objects 
Depending on the section, I used a different synchronization object 
In the first section, depending on the number of warehouses per resource, I used 
the Peterson algorithm (up to two warehouses per resource) and semaphores.
