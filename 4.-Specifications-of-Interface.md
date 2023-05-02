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
