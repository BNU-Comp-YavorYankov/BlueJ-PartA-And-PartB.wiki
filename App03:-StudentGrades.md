<strong>App03: StudentGrades</strong>
<hr/>
<br>
<strong><h3>Description</h3></strong><br>
<br>
The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course. In this first version of the App you can assume that their will only ever be four modules, and no final grade can calculated unless the student has completed four modules. Each module completed gains the student 15 credits towards completing their course.
<br>
<br>
<hr/>
<strong><h3>Features</h3></strong><br>
<br>
<strong><i>Student model</i></strong>:
It keeps data for student id, full name, credits and enrolled course.
<br>
<strong><i>Course model</i></strong>:
It keeps data for title, code number, course`s modules and a final grade after completion of all modules.
<br>
<strong><i>Module model</i></strong>:
It keeps data for title, code number, mark in percentage.
<br>
<strong><i>Enroll student</i></strong>:
A student can be enrolled for a particular course.
<br>
<strong><i>Module mark</i></strong>:
A mark in percentage can be awarded to a module after completion. The mark must be more than 39 percent, to be completed a module.
<br>
<strong><i>A course must contain 4 modules</i></strong>:
<br>
<strong><i>Module details can be printed</i></strong>:
<br>
<strong><i>Four modules can be added to a course</i></strong>:
<br>
<strong><i>The details of the course and its modules can be printed</i></strong>:
<br>
<strong><i>A final grade can be calculated for a course consisting of 4 modules</i></strong>:
<br>
<strong><i>The final grade and the marks for the modules can be printed out for a student</i></strong>:
<br>

<hr/>
<strong><h3>Testing</h3></strong>

<strong>1. Create a new student 'john'</strong>

<strong>2. Create a new course 'softwareEngineeringCourse'</strong>

<strong>3. Enroll 'john' for 'softwareEngineeringCourse'</strong>

<strong>4. Create 4 new modules 'computerArchitectureModule', 'programmingConceptsModule', 'digitalTechnologiesModule', 'webDevelopmentModule'</strong> 

<strong>5. Add all modules from the 4th test to 'softwareEngineeringCourse' course</strong>
<strong>5.1. Add one more module to validate that cannot be more than 4 modules added in a course</strong>

<strong>6. Print the course details when all of the modules are not completed</strong>

<strong>7. Complete all modules as pass more than 39 percent mark each and print the final grade of this course</strong>

<strong>8. Fail module as pass less than 39 percent mark</strong>