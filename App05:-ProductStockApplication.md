# App05: Product Stock Application (with console based UI)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench. It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the StockManager and Product classes from App04 and adds a user interface class StockApp and a Program class which can be used to run the application without having to create any objects first.

The InputReader class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA/blob/master/app05-stockManagerApplication/images/BlueJ_Diagram_1.png?raw=true)

![](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA/blob/master/app05-stockManagerApplication/images/BlueJ_Diagram_2.png?raw=true)

![](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA/blob/master/app05-stockManagerApplication/images/BlueJ_Diagram_3.png?raw=true)
## Requirements
### Feature Stage 1 - User Output
The application is a standard Java Application with a Program class and a main() method which can be used without creating a Program object. The main() method in the Program class creates a StockApp which prints out a simple heading with the name of the application and the author name. It looks like what is shown below
![](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA/blob/master/app05-stockManagerApplication/images/Application_Heading.png?raw=true)

Most methods accessed by the user include good, clear messages to the user, and any method prints out messages to the user that cover most of the simple mistakes a user could make.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices. The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application

## Program Design
### UML: Class Diagram
[![UML diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app05-stockManagerApplication/images/UML_Diagram.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app05-stockManagerApplication/images/UML_Diagram.png)
## Testing
### Black Box Testing
| Test<br>No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
| :---: | --- | --- | :---: | --- | --- |
| 01 | Add Product                    | id = 111,<br>Name = "Samsung Galaxy S10" | Product added | 111: Samsung Galaxy S10 stock level: 0<br>has been added on stock.
| 02 | Add Product                    | id = 112,<br>Name = "Samsung Galaxy S20" | Product added | 112: Samsung Galaxy S20 stock level: 0<br>has been added on stock.
| 03 | Add Product                    | id = 113,<br>Name = "Apple iPhone 11"    | Product added | 113: Apple iPhone 11 stock level: 0<br>has been added on stock.
| 04 | Add Product                    | id = 114,<br>Name = "Apple iPhone 12"    | Product added | 114: Apple iPhone 12 stock level: 0<br>has been added on stock.
| 05 | Add Product                    | id = 115,<br>Name = "Motorola G9 Plus"   | Product added | 115: Motorola G9 Plus stock level: 0<br>has been added on stock.
| 06 | Add Product<br>(duplicate ID)  | id = 103,<br>Name = "New Product"        | Error Message      | Id 103 is duplicate,<br>please provide different id! |
| 07 | Add Product<br>(blank name)    | id = 116,<br>Name = ""                   | Error Message      | Product name cannot be empty! | 
| 08 | Remove Product                 | id = 113                                 | Product<br>removed | 113: Apple iPhone 11 stock level: 0<br>has been deleted from stock list! | 
| 09 | Remove Product<br>(invalid ID) | id = 203                                 | Error Message      | Product with id: 203 cannot be found! | 
| 10 | Print All<br>Products          | Print Chosen                             | 4 products listed  | 111: Samsung Galaxy S10 stock level: 0<br>112: Samsung Galaxy S20 stock level: 0<br>114: Apple iPhone 12 stock level: 0<br>115: Motorola G9 Plus stock level: 0<br>103: New Product stock level: 0 | The last listed product was added at test No 6<br>and no other action has taken to affect it.
| 11 | Deliver Product                | id = 112,<br>amount = 8                  | quantity = 8       | 8 Samsung Galaxy S20 has been restocked! | 
| 12 | Deliver Product<br>(-ve amount)| id = 112,<br>amount = -4                 | Error Message      | Attempt to restock Samsung Galaxy S20<br>with a non-positive amount: -4 | 
| 13 | Sell Product                   | id = 112,<br>amount = 2                  | quantity = 6 | 2 Samsung Galaxy S20 has been sold!<br>112: Samsung Galaxy S20 stock level: 6
| 14 | Sell Product<br>(> stock)      | id = 112,<br>amount = 10                 | quantity = 0 | The requested amount of products is <br>more than the available quantity!<br>112: Samsung Galaxy S20 stock level: 6
| 15 | Sell Product<br>(-ve quantity) | id = 112,<br>amount = -2                 | Error Message | Amount cannot be less than zero!<br>112: Samsung Galaxy S20 stock level: 6
| 16 | Search Product	              | name = "Samsung"	                 | 1 Product Listed | 111: Samsung Galaxy S10 stock level: 0<br>112: Samsung Galaxy S20 stock level: 6 | There are two products<br>which contain 'Samsung' in their names.<br>They are added at tests No 1 and 2.<br>Up to this test there were no commands invoked<br>which affected those two products.	
| 17 | Low Stock	              | amount = 2	                         | 3 Products<br>Listed | 111: Samsung Galaxy S10 stock level: 0<br>114: Apple iPhone 12 stock level: 0<br>115: Motorola G9 Plus stock level: 0<br>103: New Product stock level: 0 | The last listed product was added at test No 6<br>and no other action has taken to affect it.

### Tests Files
[Tests 1 to 7.txt](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA/blob/master/app05-stockManagerApplication/StockManagerApplication.tests/tests_1_to_7.txt)

[Tests 8 to 17.txt](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA/blob/master/app05-stockManagerApplication/StockManagerApplication.tests/tests_8_to_17.txt)

## Evaluation
* Command Design Pattern which improves the code quality and readability
* Products to be stored in a database or file such as XML or Json
* Register/Login functionality
* Product model to keep info for delivery date
* Backup of the sold products for later analysis or revision