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
<br>
{Application_Heading------------------------------------------------------------------------------------------------}
Most methods accessed by the user include good, clear messages to the user, and any method prints out messages to the user that cover most of the simple mistakes a user could make.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices. The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-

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
{UML_image}
## Testing
### Black Box Testing
| Test<br>No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
| :---: | --- | --- | :---: | --- | --- |
| 01 | Add Product                    | id = 111,<br>Name = "Samsung Galaxy S10" | Product added
| 02 | Add Product                    | id = 112,<br>Name = "Samsung Galaxy S20" | Product added
| 03 | Add Product                    | id = 113,<br>Name = "Apple iPhone 11"    | Product added
| 04 | Add Product                    | id = 114,<br>Name = "Apple iPhone 12"    | Product added
| 05 | Add Product                    | id = 115,<br>Name = "Motorola G9 Plus"   | Product added
| 06 | Add Product<br>(duplicate ID)  | id = 103,<br>Name = "New Product"        | Error Message      |  | No messages
| 06 | Add Product<br>(duplicate ID)  | id = 103,<br>Name = "New Product"        | Error Message      |  | ok
| 07 | Add Product<br>(blank name)    | id = 116,<br>Name = ""                   | Error Message      |  | 
| 08 | Remove Product                 | id = 113                                 | Product<br>removed |  | 
| 09 | Remove Product<br>(invalid ID) | id = 203                                 | Error Message      |  | 
| 10 | Print All<br>Products          | Print Chosen                             | 4 products listed  |  | 
| 11 | Deliver Product                | id = 112,<br>amount = 8                  | quantity = 8       |  | 
| 12 | Deliver Product<br>(-ve amount)| id = 112,<br>amount = -4                 | Error Message      |  | 
| 13 | Sell Product                   | id = 112,<br>amount = 2                  | quantity = 6
| 14 | Sell Product<br>(> stock)      | id = 112,<br>amount = 10                 | quantity = 0
| 15 | Sell Product<br>(-ve quantity) | id = 112,<br>amount = -2                 | Error Message 
| 16 | Search Product	              | name = "Samsung"	                 | 1 Product Listed		
| 17 | Low Stock	              | amount = 2	                         | 3 Products<br>Listed

{Links to tests files} <br> !!! They must be separated in two files: range 1-7 and 8-17