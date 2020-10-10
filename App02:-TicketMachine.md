<strong>App02: TicketMachine</strong>
<hr/>
<br>
<strong><h3>Description</h3></strong><br>
<br>
The TicketMachine represents a ticket machine that issues flat-fare tickets. The customer can choose between different destinations. The ticket's price is determined by the destination. For any purchases, the user must insert coins into the machine as every time the ticket machine will display the total balance. If the amount of money is enough to be purchased the selected ticket, the machine prints it and returns change to the customer if there is so.
<br>
<br>
<hr/>
<strong><h3>Features</h3></strong><br>
<br>
<strong><i>Ticket model</i></strong>:
It keeps data for destination, price and date of purchase.
<br>
<strong><i>Destination enum</i></strong>:
Keeps data on possible destinations and their prices.
<br>
<strong><i>Coin enum</i></strong>:
Keeps data on possible coins and their values which can be inserted into the ticket machine.
<br>
<strong><i>Available tickets</i></strong>:
Print all available tickets at the Terminal.
<br>
<strong><i>Select ticket</i></strong>:
The user can select a ticket by typing its code number or the name of the destination. If the code number or destination name is not found, a message will be shown.
<br>
<strong><i>Insert coin</i></strong>:
The customer should insert a coin into the ticket machine. If a ticket has not been selected the machine will show a message for that. Otherwise, it will show the inserted amount, current balance and how much is required to purchase the selected ticket.
<br>
<hr/>
<strong><h3>Testing</h3></strong>

<strong>1. Print all available tickets:</strong>

<strong>2. Select tickets to 3 different destinations</strong>

<strong>2.1. Select ticket with wrong name</strong>

<strong>3. Insert coins to purchase a ticket</strong> 

<strong>4. Print the selected tickets</strong>

<strong>5. Refund the outstanding balance</strong>