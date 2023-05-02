# Batting Aid Specification Document

![](https://github.com/JC-JavaCoding/ReddamBattingSystem/blob/main/TeacherBattingProject/git/wiki/Images/Blue_Medkit.png)

Developer:
 ![Jan-Christiaan Jacobs](mailto:janchristiaan.jacobs@reddam.house)

Content Page
1. Problem summary	
> 1. What is the problem?
> 2. Brief program Functionality
> 3. Target users

2. Motivation and Research
> 1. Existing solution	
>> 1. Reference:	
>> 2. You can tell this app:	
>> 3. Factors taken into account	
>> 4. Outputs	

> 2. How my project will differ from the current available programs	
>> Inspiration	

3. Specifications of program functionality	
> 1. Teacher Manager specifications	
> 2. Batting Manager specifications	
> 3. User Manager specification	
4. Specifications of interface	6
4.1. Theme	6
4.2. Font	6
4.3. UI Component	6
4.3.1. Teacher Manager UI specifications	6
4.3.2. Batting Manager UI specifications	6
4.3.3. User Manager UI specifications	7
5. Specifications of help	8
Error Messages	8
ToolTips on the edges of the input fields	8
Tutorial & Help	8
6. Specifications of permanent data storage	9
Teacher	9
Batting Lesson	9
User	9
7. Hardware and software requirements	10
7.1 Programmer Requirements	10
7.1.1 Software	10
7.1.2 Hardware	10
7.2 User Requirements	10
7.2.1 Software	10
7.2.2 Hardware	10
1. Problem summary
What is the problem?
In my school, teachers’ valuable and limited time is used to manually sort out batting for absent teachers. This is tedious, consequently I wish to alleviate the stress on the teachers by writing a program that can sort out the batting in a margin of the time. Therefore giving some time back to the teachers.
Brief program Functionality
The program has two main sections: 1) Teacher Manager, 2) Batting Manager, 3) Statistics

Teacher Manager is concerned with the teachers, adding to, deleting from and updating teachers in the database. 
Batting Manager is concerned with finding replacement teachers for lessons that an absent teacher would have. Selecting what teacher(s) was/were absent should result in a Batting Schedule being outputted. There will also be an option to manually create a batting list if the admin wishes to. This should be sent - via email - to the teachers who are batting and the register teachers of the classes who have batting.
Statistics is mainly a viewing platform for the administrator of the batting schedules. This enables them to view which teacher has the most free lessons per week, which teacher has done the most batting, has the most extra mural activities, has been absent the most, etc.
Target users
This program is meant for Reddam House Ballito exclusively. In the future, it can be expanded to be diversified for any school. Specifically, the program aims to better the experience of the teacher in charge of the batting program.



2. Motivation and Research
2.1. Existing solution: TimeTabler
Reference:
[Timetabler](https://www.timetabler.com/staffcover/) (ca. 2020) Welcome to StaffCover Available At: https://www.timetabler.com/staffcover/ (11/03/2023) 
You can tell this app:
who is absent (and whether for all or part of the day),
the names of any special events needing Cover (eg. a French exam),
the names of any supply teachers available (and, if you wish, whose timetable they should Cover),
which staff who, although present, are doing special tasks in their ‘free’ periods today and so are not available to do Cover.
StaffCover then automatically assigns cover staff on the basis of many factors. These include:
Factors taken into account
the length of time since a teacher was last used for Cover,
the number of ‘frees’ lost compared with other colleagues,
whether the teachers are in the same faculty (eg. a science teacher to Cover science, for safety),
whether they are of the same sex for covering P.E. or Games,
whether the ‘free’ teacher prefers to cover older or younger classes, or is on the correct site of a split-site school, etc. ,etc.
StaffCover automatically assigns staff for you but you can easily edit/swap teachers if you wish.
Outputs 
a ‘Master’ cover timetable for your notice-board, and if you wish,
individual slips to be given to each affected teacher, or emails sent automatically.
The program keeps a record of all Cover done, in order to provide full statistics at any time.

2.2. How my project will differ from the current available programs
In my application, I incorporate the functions above, but I have discluded some of the abovementioned factors as they do not apply or have reason to be included into my app.
Special events such as exams can be included later, but the program’s main focus is lessons replacing absent teachers, not creating exam batting schedules.
Time to past batting is replaced by the amount of battings this teacher has done
Because we are a small school the teachers cannot really choose their preferred classes or classes with relevance to what they teach.
The rest of the functionality is included in my application and I included a manual method option. The program must output an editable `Master` schedule which is editable by the Administrator.
	2.2.2. Inspiration
‘Lord of the Geeks’, Clifton Lloyd Bartholomew was hugely my motivation and the idea was his. My mother is a teacher at my school and as such I am aware of how tired educators can get from doing their job. Consequently, I would like to make the teachers’ lives a bit easier by balancing the batting load of teachers without placing the pressure on anyone to make the decisions themselves. 

In essence, I want to ensure that my educators are not unevenly overstressed, but that everyone has the same load to bear.

3. Specifications of program functionality
3.1. Teacher Manager specifications (View/Edit)
View
Teacher Combobox, for selected teacher, see:
Full Name in a text field, 
Birth Date in a date picker object, 
ExtraMural Activities in a list and what term they apply to,
Reddam House Email Address under the name,
The teacher’s weekly timetable,
The dates the teacher was/will be absent, in a text format.
Add/Edit
For each selected teacher, be able to:
Delete Teacher,
Edit Teacher fields listed below, by clicking on the `editable` button, which enables the changing of those fields.
Add a teacher to the system by clicking on an `add new` button
3.2. Batting Manager specifications (View/Edit)
Have a visible list of all of the teachers, 
Click on a teacher(s) to select them as absent for the day (day is chosen manually)
Select a lesson range that/those the teacher(s) is/are absent for,
Click a button to preview the Master Batting schedule (this should be in a layered pane)
This must have the lessons for the day in columns and 
the same number of rows as teachers absent, with 
whichever teacher for their corresponding batting lesson, and
the description of work to be done in the lesson available
MUST BE EDITABLE
should give possible substitutions for other teachers free in that lesson.
Exit/Back button to access previous screen,
Send out the batting schedule to all teachers who have batting lessons via email.

3.3. Statistics Specifications (View)
Battings completed
Admin can see what teacher has done the most batting lessons
Holds the teacher and corresponding amount of batting lessons completed
This is in descending order
Nr Free Lessons
Admin can see which teacher has the most free lessons per week
Holds the teacher name and corres- ponding number of free lessons per week
This is in descending order
Nr Extramural Activities
Admin can see what teacher has the most extramural activities
Holds the teacher name and number of activities they have after school
This is in descending order
Absent days
Admin can see what teacher has been absent the most in a given date range
Holds the teacher name and number of days they have been absent
This is in descending order



4. Specifications of interface
4.1. Theme
The colour scheme will be in relation to the school colours: navy blue (#000033), white(#ffffff) and gold(#A68E3C). 
At the top of the screen is the Reddam House Logo, which is a constant header to all the screens.
4.2. Font
Title: Times New Roman (36)
Heading 1: Playfair Display (20)
Heading 2: Roboto Sans (16)
Heading 3: Lexend (14) 
Normal Text: Montserrat (12)

4.3. UI Component

4.3.1. Teacher Manager UI Specifications
Teacher Absent Date: datePicker
Teacher Absent Lessons: jList 
Teacher TimeTable: jTable
Teacher Extramural Activities: jList
4.3.2. Batting Manager UI Specifications
Automatic Mode: 
Batting Schedule: jTable (output) 
This holds the Main batting schedule, containing the batting lesson, teacher on duty, and work to be done
Manual Mode:
Choose a day from a calendar: jTable
in each lesson slot(jTextArea), double-click = edit lesson slot 
Choose a day and from there select a lesson, and a corresponding teacher which will be provided
4.3.3. Statistics Specifications
Hospital Partners – JList holding the teachers who have been absent the most
Free Bees - JList holding the teachers who have the most free lessons per week
Extramural Activities - JList holding the teachers who have the most extramural activities
Busy Bees - JList of teachers with the most batting during the week.






5. Specifications of help
Error Messages
Similar to the DVT task we did earlier in term 1, I will display error messages above the inputs for the program user to see. These will be precise and consist of: format, length and complexity checks, etc.
ToolTips on the edges of the input fields
If a user forgets how something works, they can hover over the tooltips on the edges of the input components, over a ‘❓’ sign. 
Tutorial & Help
Upon creating an account, the user will have the option of a tutorial so that they can understand how the program works.
Additionally, should the user have a problem after the tutorial and struggle to remember how something works, they can re-do the tutorial by clicking on the ‘ 🏋️Help’ button at the top of the screen

6. Specifications of permanent data storage

<Write a short description of what data needs to be stored in permanent storage. This should describe WHAT data needs to be stored not necessarily the EXACT layout in permanent storage and not what type of permanent storage will be used (don’t mention database/text files).>

Student
Name - the fullname of the student.
Grade - the grade the student is in.
Subjects - a list of subjects that the student takes. 
Teacher
firstNames → the first & middle names of the teacher, 
surname → The surname of the teacher, 
emailAddress → The teacher’s Reddam House email address,
classCode → The teacher’s class code, e.g. “F10”,
gradesTaught → A list of the grades which the teacher teaches.
battingHours → the total number of hours the teacher has been batting.
timeTable → The teacher’s timetable, 
extraMuralActivities → A list of the teacher’s extramural Activities.
Batting Lesson
lesson → the nth lesson of the day at which the batting takes place.
day_of_month → The day on which this batting takes place,
month → The Month the batting takes place,
teacherID → The database-ID of the teacher batting,
classCode → Where the batting is taking place,
description → Work that has to be done in this batting lesson
User
emailAddress → The user’s email address,
password → The user’s password,
adminPermissions → Whether the user has admin permissions.


7. Hardware and software requirements

7.1 Programmer Requirements

7.1.1 Software
Windows 7 Professional (and later versions) Operating System
Java 15 or later versions
Netbeans 12 or later versions
Google Docs
MySQL (get the proper name and version)
Java MySQL Connector (get the proper name)
7.1.2 Hardware
Processor: Intel ® CoreTM i7 – 3520M CPU @ 2.90GHz
RAM: 8.00 GB
Hard disk Space: Minimum 2 GB

7.2 User Requirements
7.2.1 Software
Windows 7 Professional (and later versions) Operating System
Java 17 or later versions
Netbeans 12 or later versions? (unsure)
7.2.2 Hardware
Processor: 1.90GHz or faster
RAM: minimum 4.00 GB
Hard disk Space: 50 MB