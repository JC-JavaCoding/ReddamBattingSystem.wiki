

# Batting Aid Specification Document

![](https://github.com/JC-JavaCoding/ReddamBattingSystem/blob/main/TeacherBattingProject/git/wiki/Images/Blue_Medkit.png)

Developer:
 ![`Jan-Christiaan Jacobs`](mailto:janchristiaan.jacobs@reddam.house)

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
4. Specifications of interface	
> 1. Theme	
> 2. Font	
> 3. UI Component	
>> 1. Teacher Manager UI specifications	
>> 2. Batting Manager UI specifications	
>> 3. User Manager UI specifications	
5. Specifications of help	
> Error Messages	
> ToolTips on the edges of the input fields	
> Tutorial & Help	
6. Specifications of permanent data storage	
> Teacher	
> Batting Lesson	
> User	
7. Hardware and software requirements	
> 1. Programmer Requirements	
>> 1. Software	
>> 2. Hardware	
> 2 User Requirements	
>> 1. Software	
>> 2 Hardware	




## 4. Specifications of interface
### 4.1. Theme
The colour scheme will be in relation to the school colours: navy blue (#000033), white(#ffffff) and gold(#A68E3C). 
At the top of the screen is the Reddam House Logo, which is a constant header to all the screens.
### 4.2. Font
# Title: Times New Roman (36)
## Heading 1: Playfair Display (20)
### Heading 2: Roboto Sans (16)
#### Heading 3: Lexend (14) 
Normal Text: Montserrat (12)

### 4.3. UI Component
#### 4.3.1. Teacher Manager UI Specifications
* Teacher Absent Date: datePicker
* Teacher Absent Lessons: jList 
* Teacher TimeTable: jTable
* Teacher Extramural Activities: jList

#### 4.3.2. Batting Manager UI Specifications
_**Automatic Mode:**_
Batting Schedule: jTable (output) 
This holds the Main batting schedule containing the:
* batting lesson, 
* teacher on duty, 
* and work to be done

**_Manual Mode:_**
* Choose a day from a calendar: jTable
* in each lesson slot(jTextArea), double-click = edit lesson slot 
* Choose a day and from there select a lesson, and a corresponding teacher which will be provided

#### 4.3.3. Statistics Specifications
* Hospital Partners – JList holding the teachers who have been absent the most
* Free Bees - JList holding the teachers who have the most free lessons per week
* Extramural Activities - JList holding the teachers who have the most extramural activities
* Busy Bees - JList of teachers with the most batting during the week.
***

## 5. Specifications of help
### Error Messages
Similar to the DVT task we did earlier in term 1, I will display error messages above the inputs for the program user to see. These will be precise and consist of: format, length and complexity checks, etc.

### ToolTips on the edges of the input fields
If a user forgets how something works, they can hover over the tooltips on the edges of the input components, over a ‘❓’ sign. 

### Tutorial & Help
Upon creating an account, the user will have the option of a tutorial so that they can understand how the program works.
Additionally, should the user have a problem after the tutorial and struggle to remember how something works, they can re-do the tutorial by clicking on the ‘ 🏋️Help’ button at the top of the screen
***

## 6. Specifications of permanent data storage
### Student
 - Name - the fullname of the student.
 - Grade - the grade the student is in.
 - Subjects - a list of subjects that the student takes. 
### Teacher
 - firstNames → the first & middle names of the teacher, 
 - surname → The surname of the teacher, 
 - emailAddress → The teacher’s Reddam House email address,
 - classCode → The teacher’s class code, e.g. “F10”,
 - gradesTaught → A list of the grades which the teacher teaches.
 - battingHours → the total number of hours the teacher has been batting.
 - timeTable → The teacher’s timetable, 
 - extraMuralActivities → A list of the teacher’s extramural Activities.
### Batting Lesson
 - lesson → the nth lesson of the day at which the batting takes place.
 - day_of_month → The day on which this batting takes place,
 - month → The Month the batting takes place,
 - teacherID → The database-ID of the teacher batting,
 - classCode → Where the batting is taking place,
 - description → Work that has to be done in this batting lesson
### User
 - emailAddress → The user’s email address,
 - password → The user’s password,
 - adminPermissions → Whether the user has admin permissions.
***

## 7. Hardware and software requirements
### 7.1 Programmer Requirements
#### 7.1.1 Software
* Windows 7 Professional (and later versions) Operating System
* Java 15 or later versions
* Netbeans 12 or later versions
* Google Docs
* MySQL (get the proper name and version)
* Java MySQL Connector (get the proper name)

#### 7.1.2 Hardware
* Processor: Intel ® CoreTM i7 – 3520M CPU @ 2.90GHz
* RAM: 8.00 GB
* Hard disk Space: Minimum 2 GB

### 7.2 User Requirements
#### 7.2.1 Software
* Windows 7 Professional (and later versions) Operating System
* Java 17 or later versions
* Netbeans 12 or later versions? (unsure)

#### 7.2.2 Hardware
* Processor: 1.90GHz or faster
* RAM: minimum 4.00 GB
* Hard disk Space: 50 MB