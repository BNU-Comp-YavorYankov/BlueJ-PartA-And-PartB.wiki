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
| 01 | Valid name                          | yavor | welcome msg. | Great yavor, let`s your journey begin now...
| 02 | Invalid name                        | hi | error msg. | Player name cannot be less than 3 symbols!
| 03 | South from Lab                      | go south | no exit | There is no door!
| 04 | West from Theatre                   | go west | new location description | [test 4 actual result](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/wiki/App06:-Black-Box-testing:-actual-results)
| 05 | Wrong direction                     | go home | go where? | go where?
| 06 | Wrong command                       | wrong command | error msg. | I don't know what you mean...
| 07 | Help command                        | help | print out all possible command | [test 7 actual result](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/wiki/App06%3A-Black-Box-testing%3A-actual-results)
| 08 | Stat command                        | stat | print out player stat | [test 8 actual result](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/wiki/App06:-Black-Box-testing:-actual-results)
| 09 | Map command                         | map | print out the game map | [test 9 actual result](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/wiki/App06:-Black-Box-testing:-actual-results)
| 10 | Pick command                        | pick hex-dagger | info msg. | Your weapon hex-dagger has been equipped...<br>yavor, your attack points are 7 <br>score: 2<br>
| 11 | Replace one of two equipped daggers | pick bronze-dagger &<br> hex-dagger | info msg. | [test 11 actual result](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/wiki/App06:-Black-Box-testing:-actual-results)
| 12 | Equip sword while there equipped daggers | pick gold-sword | info msg. | gold-sword was equipped...<br>yavor, your attack points are 18<br>score: 15
| 13 | Equip shield                        | pick shield |  | rusty-shield was equipped...<br>Your max health capacity is 110<br>score: 16
| 14 | Pick apple | pick apple | info msg. | yavor your health is full.<br>yavor your energy levels has been increased with 25%.<br>Now you have 65% energy.
| 15 | Pick energy potion | pick energy-potion | info msg. | yavor your energy levels are full.<br>score: 19
| 16 | Pick invalid item | pick axe | error msg. | yavor, the item you are trying to pick cannot be found!
| 17 | Pick item in empty location | pick | warning msg. | There are no more items in this location
| 18 | Invalid attack command | attack | error msg. | There is no monsters in this location! 
| 19 | Attack the game boss | attack | fight result | [test 19 actual result](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/wiki/App06:-Black-Box-testing:-actual-results)
| 20 | Quit command | quit | info msg. | Are you sure you want to quit the game? Y/N> y<br>Thank you for playing.  Good bye.

## Game Walkthroughs


## Programming Issues

[#11 [31/12/2020] Apple item does not receive its name](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/11)
<br>

[#12 [01/01/2021] Player decrease health method isn`t working](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/12)
<br>

[#13 [02/01/2021] Stat command isn`t printing out correct message](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/13)
<br>

## Application Evaluation
