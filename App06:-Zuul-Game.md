# App06: Zuul Game Console Application
***

## Description


## User Requirements

You have been tasked with creating a new small version of Zuul to use as proof of concept.
For this purpose you game should contain a minimum of 8 rooms for individual programmers, 12 rooms for a team of two and 16 rooms for a team of 3.<br>
The game prototype must include the following new features:
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.

## UML Use Case Diagram


## UML Class Diagram


## Black Box Testing
| Test<br>No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
| :---: | --- | --- | :---: | --- | --- |
| 01 | Valid name                     | yavor | welcome msg. | Great yavor, let`s your journey begin now...
| 02 | Invalid name                   | hi | error msg. | Player name cannot be less than 3 symbols!
| 03 | South from Lab                 | go south | no exit | There is no door!
| 04 | West from Theatre              | go west | new location description | 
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

## Game Walkthroughs


## Programming Issues

[#11 [31/12/2020] Apple item does not receive its name](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/11)
<br>

[#12 [01/01/2021] Player decrease health method isn`t working](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/12)
<br>

[#13 [02/01/2021] Stat command isn`t printing out correct message](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/13)
<br>

## Application Evaluation
