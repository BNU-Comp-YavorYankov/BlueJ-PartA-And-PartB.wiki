<strong>App01: LabClass</strong>
<hr/>
<br>
<strong>Description</strong><br>
<br>
The LabClass represents a simple student admission system. It stores time, room, instructor and enrolled students for a given class. Every student keep information about its full name and student id, as well as the course which is following and credits assigned to it.
<br>
<br>
<strong>Testing</strong><br>
<br>
First test is for enrolling 3 new students at lab class:<br>
<ol>
<li>Created a new instance of LabClass class with name co452Lab.</li>
<li>Created 3 new instances of a Student class with variables` names of their corresponding one given as a first parameter. <br>Example: var yavor = new Student("Yavor Yankov", "12345678");</li>
<li>Invoked 3 times the LabClass class`s method enrolStudent, as every invoke is passed one of the previously created students objects.</li>
</ol>
<br>
Second test is to validate that every student will be updated with 20 credits:<br>
<ol>
<li>This test used the same students, created for the first test.</li>
<li>For every single student is invoked the Student class`s method addCredits with parameter 20.</li>
</ol>
<br>
Third test is to validate that already set name of a student can be changed:
<ol>
<li>Invoked the Student class`s method changeName with a wrong name for a parameter.</li>
<li>Invoked the Student class`s method changeName with a correct name for a parameter.</li>
</ol>
<br>
To validate the last three tests is invoked LabClass class`s method printList.
<br>
<strong>Features</strong><br>
<br>
