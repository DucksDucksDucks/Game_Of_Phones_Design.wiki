[[TOC]]

# Use Case Diagram
[[https://github.com/DucksDucksDucks/Game_Of_Phones_Design/blob/master/Wiki/images/usecasediagram.png]]

# Use Case Actors
| Actor   | Description                                                                                                                            |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Student | A student is a user who uses the Game of Phones application on their mobile device in a class in order to answer questions             |
| Teacher | A teacher is a user who uses the Game of Phones application on a terminal in order to create questions for students to answer in class |

# Use Case Description

| Use Case                 | Description                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Answer Questions         | Allows student users to answer displayed questions on their phones.                                           |
| Vote on Answers          | Allows student users to vote on which answer they believe is correct from a set of displayed student answers. |
| See if Answer is correct | Checks student answer vs. a predefined answer.                                                                |
| See if Answer is chosen  | Displays a notification on the student users phone if their answer is selected to be displayed.               |
| Select Displayed Answers | Allows a teacher user to select answers from student users to display.                                        |
| Display Questions        | Allows a teacher user to display a question to student users for answering.                                   |
| Add Questions            | Allows teacher users to create questions.                                                                     |
| Edit Questions           | Allows teacher users to edit already created questions.                                                       |
| Ask Student Questions    | Allow teacher users to ask students questions without displaying them.                                        |

# Deployment Diagram

![Deployment Diagram](https://raw.githubusercontent.com/DucksDucksDucks/Game_Of_Phones_Design/master/Wiki/images/Capture.PNG)

# Technology Plan

### Phone App Technologies

o iOS (none)

o Android (Tutorial)

### Application and Web Development

o Java (Moderate)

o Swift (None)

o HTML 5 (Moderate)

o JavaScript (Small Scale)

o JQuery (Small Scale)

o Bootstrap (Small Scale)

### Web Server Scripting

o PHP (Small Scale)

o Microsoft ASP .NET (None)

# Effort Estimate

| Screen/Report                             | Complexity | Object Points | Notes                                                                                    |
| ----------------------------------------- | ---------- | ------------- | ---------------------------------------------------------------------------------------- |
| Answer questions                          |            |               | Multiple screens for multiple types of questions                                         |
|       Multiple Choice                     | 1          | 1             | Select answer from list                                                                  |
|       Fill in the blank                   | 1          | 1             | Input own answer                                                                         |
|       Draw                                | 2          | 2             | Draw answer on screen                                                                    |
| Vote on answers                           | 1          | 1             | Straightforward vote between answers                                                     |
| See if answer is correct                  | 2          | 2             | Student can check their answer for correctness                                           |
| See if answer is chosen                   | 1          | 1             | Notification that student answer was selected                                            |
| Ask students questions                    | 2          | 2             | Allows teachers to select questions  questions to ask students                           |
| Display questions                         | 1          | 1             | Teachers display questions from selected question list                                   |
| Select displayed answers                  |            |               |                                                                                          |
|       Random selection                    | 1          | 1             | Select based on RNG                                                                      |
|       Manual selection                    | 2          | 2             | Select based on teacher input                                                            |
| Add questions                             | 2          | 2             | Allows teachers to create questions of types multiple choice, fill in the blank, or draw |
| Edit Questions                            | 1          | 1             | Allows teachers to edit already created questions                                        |
| Total                                     |            | 17            |                                                                                          |
| Communication between devices and desktop | 10         | 10            | Communication between desktops, server, and devices                                      |
| Total                                     |            | 10            |                                                                                          |
| Total Object Ponts                        |            | 27            |                                                                                          |

***

Total of five person months (adjusted for creating both android and apple applications along with a desktop version)

***
This should come out to 4.25 complete months for a 4.3 person team (since Stephanie will be leaving us 1/3rd of the way through the project) to complete the project.