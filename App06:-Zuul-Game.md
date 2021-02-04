# App06: Zuul Game Console Application
***

## Description
Zuul Game is based on the classic console based game Colossal Cave Adventure by Will Crowther (1975). The main goal of the game is to defeat the Zuul boss. The game has 8 locations where it has different items. These items increase the player\`s attack points, energy and health. There are two types of items consumable at the moment of picking and equipable. Some of the equipable items can be stacked and the player is able to carry up to two at once for example daggers. Each time the player changes location its energy levels go down. If the energy is below 0 every other turn will decrease the player\'s health and if the health is 0 the player dies. Also, each action such as picking an item or changing location increase the player\`s score. The player wins the game when he kills the Zuul boss in the dungeon.

## User Requirements

You have been tasked with creating a new small version of Zuul to use as proof of concept.
For this purpose, your game should contain a minimum of 8 rooms for individual programmers, 12 rooms for a team of two and 16 rooms for a team of 3.<br>
The game prototype must include the following new features:
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.

## UML Use Case Diagram

[![first use case diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/first%20use%20case%20diagram.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/first%20use%20case%20diagram.png)

[![second use case diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/second%20use%20case%20diagram.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/second%20use%20case%20diagram.png)

[![third use case diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/third%20use%20case%20diagram.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/third%20use%20case%20diagram.png)

[![fourth use case diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/fourth%20use%20case%20diagram.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/fourth%20use%20case%20diagram.png)

[![fifth use case diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/fifth%20use%20case%20diagram.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/fifth%20use%20case%20diagram.png)
## UML Class Diagram

### full screen
[![fullscreen diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/full_screen_uml.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/full_screen_uml.png)
### top part
[![top part diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/top_part_uml.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/top_part_uml.png)
### bottom part
[![bottom part diagram](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/bottom_part_uml.png)](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/images/bottom_part_uml.png)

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
| 20 | Quit command | quit | info msg. | Are you sure you want to quit the game? Y/N> y<br>Thank you for playing.  Goodbye.

## Game Walkthroughs
[1. Going into each of the rooms](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/tests/Going%20into%20each%20of%20the%20rooms.txt)<br>
[2. Winning the game](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/tests/Winning%20the%20game.txt)<br>
[3. Loosing the game](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/tests/Loosing%20the%20game.txt)<br>
[4. Picking up and using each item](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/tests/Picking%20up%20and%20using%20each%20item.txt)<br>
[5. Using each command word](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/blob/master/app06-zuulGame/tests/Using%20each%20command%20word.txt)<br>
6. Updating player status and score:
1. The player`s score is updated and printed out on the console each time he changes its location or picks up some item.
2. The player`s stat is tested at test number 4.

## Programming Issues

[#11 [31/12/2020] Apple item does not receive its name](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/11)
<br>

[#12 [01/01/2021] Player decrease health method isn`t working](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/12)
<br>

[#13 [02/01/2021] Stat command isn`t printing out correct message](https://github.com/BNU-Comp-YavorYankov/BlueJ-PartA-And-PartB/issues/13)
<br>

## Application Evaluation
1. Save / Load the game: <br>
    User`s progress will be kept in a JSON or XML file. Each time the game is started will ask the player to load the file. Once the player loads the file the game will continue from there where he left the game last time.
2. Database: <br>
    All components of the game will be stored in a database. The tables might be Player, Item, Location, Monster and mapping table for inventory between the player and item models. Each time the game start will retrieve and load the stored information. In this scenario, it will not necessary to have the first improvement as everything will happen automatically behind the scenes.
3. Levels: <br>
    The player can level up as gain experience from fights on the arena with monsters. Also, the experience will be given after completion of different stages and battles with other players.
4. Stages: <br>
    Stages are special locations with monsters stronger than normal. After winning a fight against any monster it will appear a treasure with special items. These items cannot be found in normal locations.
5. Multiplayer: <br>
    Multiplayer will allow players to play together. They can go pass stages and measure their powers in arena battles.