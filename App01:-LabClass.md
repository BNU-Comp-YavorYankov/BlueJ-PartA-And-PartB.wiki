<strong>App01: LabClass</strong>
<hr/>
<br>
<strong>Description</strong><br>
<br>
The LabClass represents a simple student admission system. It stores time, room, instructor and enrolled students for a given class. Every student keep information about its full name and student id, as well as the course which is following and credits assigned to it.
<br>
<br>
<hr/>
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
To validate the last three tests is invoked LabClass class`s method printList.<br>
<br>
<br>
Course test is to validate that can be created a new course and added to a student. Also, print on the terminal the student with added course and a student with non added course:
<ol>
<li>Created a new object of type Course with code number and title for parameters.</li>
<li>Created two new objects of type Student with full name and student id for parameters.</li>
<li>The first student object invoke its method addCourse with the created course instance from the first point.
<li>The two student objects invoke their methods print to validate that the first one keep record for the course and the second one no.</li>
</ol>
<br>
<hr/>
<strong>Features</strong><br>
<br>
<strong><i>Course</i></strong>:
Students can add and keep the course`s details for which they are enrolled for.
<br>
<ol>
<li>Create a new instance of type Course as pass code number and title for parameters.</li>
<li>Create a new object of type Student if there is no one already created.</li>
<li>Invoke the Student class`s method addCourse with already created Course object for parameter.</li>
</ol>