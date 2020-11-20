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
| Test 
No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
| --- | --- | --- | --- | --- | --- |
