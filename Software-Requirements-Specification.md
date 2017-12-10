## TABLE OF CONTENTS
===============================

STATEMENT OF NON PLAGIARISM

TABLE OF CONTENTS

LIST OF FIGURES

1. [INTRODUCTION](#1-introduction)

     1.1. [Purpose](#11-purpose)

     1.2. [Scope of Project](#12-scope-of-project)

     1.3. [Glossary](#13-glossary)

     1.4. [Overview of Document](#14-overview-of-document)

2. [OVERALL DESCRIPTION](#2-overall-description)

     2.1. [System Environment](#21-system-environment)

     2.2. [Functional Requirements Specification](#22-functional-requirements-specification)

	2.2.1. [Student Use Case](#221-student-use-case)

	2.2.2. [Teacher Use Case](#222-teacher-use-case)

	2.2.3. [Assistant Use Case](#223-assistant-use-case)

	2.2.4. [Chair of Department Use Case](#224-chair-of-department-use-case)

	2.2.5. [Chair of Faculty Use Case](#225-chair-of-faculty-use-case)

	2.2.6. [Rector Use Case](#226-rector-use-case)

	2.2.7. [Admin or Main User Use Case](#227-admin-or-main-user-use-case)

     2.3. [User Characteristics](#23-user-characteristics)

     2.4. [Product Perspective](#24-product-perspective)

	2.4.1. [Development Methodology](#241-development-methodology)

3. [REQUIREMENT SPECIFICATION](#3-requirement-specification)

      3.1. [External Interface Requirements](#31-external-interface-requirements)
 
	3.1.1. [User Interfaces](#311-user-interfaces)

        3.1.2. [Hardware Interfaces](#312-hardware-interfaces)

	3.1.3. [Software Interfaces](#313-software-interfaces)

	3.1.4. [Communications Interfaces](#314-communications-interfaces)

     3.2. [Functional Requirements](#32-functional-requirements)

	3.2.1. [Student Use Case](#321-student-use-case)

		3.2.1.1. [Login to the System](#3211-login-to-the-system)

		3.2.1.2. [Set the Personal Information](#3212-set-the-personal-information)

		3.2.1.3. [See the Exam Calendar](#3213-see-the-exam-calendar)

		3.2.1.4. [See the Taken Courses](#3214-see-the-taken-courses)

		3.2.1.5. [See the Announcements](#3215-see-the-announcements)

		3.2.1.6. [Set the Personal Information](#3216-set-the-personal-information)

	3.2.2. [Teacher Use Case](#322-teacher-use-case)
		
		3.2.2.1. [Login to the System](#3221-login-to-the-system)

		3.2.2.2. [Set the Personal Information](#3222-set-the-personal-information)
	
		3.2.2.3. [See the Exam Calendar](#3223-see-the-exam-calendar)	

		3.2.2.4. [See the Given Courses](#3224-see-the-given-courses)

		3.2.2.5. [See the Announcements](#3225-see-the-announcements)

		3.2.2.6. [Set the Personal Information](#3226-set-the-personal-information)

		3.2.2.7. [Make an Announcement](#3227-make-an-announcement)

		3.2.2.8. [Request for an Exam](#3228-request-for-an-exam)

	3.2.3. [Assistant Use Case](#323-assistant-use-case)

		3.2.3.1. [Login to the System](#3231-login-to-the-system)

		3.2.3.2. [Set the Personal Information](#3232-set-the-personal-information)

		3.2.3.3. [See the Assigned Exam Calendar](#3233-see-the-exam-calendar)

		3.2.3.4. [See the Announcements](#3234-see-the-announcements)

		3.2.3.5. [See the Personal Information](#3235-see-the-personal-information)

	3.2.4. [Chair of Department, Chair of Faculty, and Rector Use Cases](#324-chair-of-department,-chair-of-faculty,-and-rector-use-cases)

		3.2.4.1. [Login to the System](#3241-login-to-the-system)

		3.2.4.2. [Set the Personal Information](#3242-set-the-personal-information)

		3.2.4.3. [See the Exam Calendar Specifically](#3243-see-the-exam-calendar-specifically)

		3.2.4.4. [See the Announcements](#3244-see-the-announcements)

		3.2.4.5. [See the Personal Information](#3245-see-the-personal-information)

	3.2.5. [Main User Use Case](#325-main-user-use-case)

		3.2.5.1. [Login to the System](#3251-login-to-the-system)

		3.2.5.2. [Set the Personal Information](#3252-set-the-personal-information)

		3.2.5.3. [See the Whole Exam Calendar](#3253-see-the-whole-exam-calendar)

		3.2.5.4. [See the Announcements](#3254-see-the-announcements)

		3.2.5.5. [See the Personal Information](#3255-see-the-personal-information)

		3.2.5.6. [Give Authorizations to Any User](#3256-give-authorizations-to-any-user)

		3.2.5.7. [Start the Exam Proctor and Class Assignment System](#3257-start-the-exam-proctor-and-class-assignment-system)

     3.3. [Non-functional Requirements](#33-nonfunctional-requirements)

4. [ENTITY RELATION MODEL AND DESCRIPTION](#4-entity-relation-model-and-description)

     4.1. [Entity Relation Model Diagram](#41-entity-relation-model-diagram)

     4.2. [Entity Specification](#42-entity-specification)

5. [CONCLUSION](#5-conclusion)

6. [REFERENCES](#6-references)





# **1. INTRODUCTION**
 ## **1.1. Purpose**
  
 The purpose of this document is to represent the Exam Proctor and Class Assignment System. This document explains the system's software requirements of the project. The purpose of this system is to develop a system that distributes exams performed at an educational organization to the classes correctly by arranging suitable proctors. The main goal of this project is to prevent overlaps and conflicts between any exam dates, classrooms, and supervisor at the exam. This document includes use case diagrams and initial step by step description. Also, this document explains how users and stakeholders interact with this system detailly.

 ## **1.2. Scope of Project**

In exam assignment of many colleges, there are some errors which make overlap and conflict between exam dates, classes and even proctors. It causes waste of time and stress before the exams. To solve this problem, the proctor and class assignment system is necessary to provide efficient systems for collages. The aim of this project is to develop a system that distributes exams, classes, and proctors without conflicts and overlaps which we and many students need in real life. The stakeholder is GES TELEKOM. This project use database of a college which includes tables of users, courses, classes, etc. The table of users has important attribute which shows the type of users because not all users reach the same pages (Not all users have same authority). This system also considers users'(student, teacher, assistant...) security so users will log in the system with their TC but they can only access to their personal page with the password which assigned to their GSM numbers or emails. When users reach to their personal page, they can see exam calendar which courses they are related; lessons are taken by students and given by teachers. Students can only see the information of exams but teachers can also make changes. This project offers to prevent manually assignment mistakes.

 ## **1.3. Glossary**

| TERM  | DEFINITION |
| ------------- | ------------- |
| Student  | The user who wants to see the own exam calendar.  |
| Teacher  | The user who wants to create the exams date with a minimum overlap.  |
| Assistant | The user who wants to learn the assigned exams.  |
| Admin or Main User| People who start the Exam Proctor and Class Assignment System and give authorizations to any users.  |
| Chair of Department  | The user who wants to see the whole exams calendar of own department.  |
| Chair of Faculty  | The user who wants to see the whole exams calendar of own faculty.  |
| Rector  | The user who wants to see the whole exams calendar of the university.  |


 ## **1.4. Overview of Document**

This document has three main parts. The first part, “Introduction” explains purpose, scope, and glossary of this project in general. The second part, “Overall Description” shows system environment and functional requirements with use case diagrams. In the last part, “Requirement Specification” there is the more detailed explanation of requirements, non-functional requirements with use cases and interfaces.

# **2. OVERALL DESCRIPTION**

The following part of the project involves the overall description of the Exam Proctor and Class Assignment Project. Especially, this part elaborates on a system environment of the project as a use case diagram, all functional requirements whose eight users of the project, user characteristics, and product perspective. 

 ## **2.1. System Environment**

![Figure 1: System Environment](https://image.ibb.co/d3Xrcw/generalusecase.jpg)

_**Figure 1:**_ System Environment

## **2.2. Functional Requirements Specification**

Exam Proctor and Class Assignment System has 8 users which are student, teacher, assistant, chair of department, chair of faculty, rector, school system and a main user.

### **2.2.1. General Use Case about Login**

The login page is used as a common page for all users in this system. 

**Initial Step-by-Step Description:**

**1.** When a user enters to the system, s/he sees the login page.

**2.** The user can enter the system with her/his TC no and random password reached her/his telephone number by the system for the first entry.

**3.** The system also sent a random security code to the user for each entry.

**3.1.** The user may enter the security code 3 times wrongly. 

**3.2.** There are 3 minutes to write one security code.

**3.2.1.** If the user does not write the true code, there is an email choice to send the code.

**3.2.2.** If the user does not write the true code 3 times in 3 minutes for each, the user will be in the black list. 

**3.3.** If all written information is true, the user can enter to the Exam Proctor and Class Assignment System.


### **2.2.1. Student Use Case**

**Use Case:**
* Login to the system
* See the exam calendar
* Set the personal information
* See the taken courses
* See the announcements
* See the personal information

**Diagram:**

![Figure 2: Student Use Case](https://image.ibb.co/drfcHw/studentusecase1.jpg)

_**Figure 2:**_ Student Use Case

**Brief Description:** 

A student can be able to login to the system, see the own exam calendar and announcements. In addition, the student shall be able to set and see the personal information and see the taken courses.

**Initial Step-by-Step Description:**

**1.** When a student enters to the system, s/he sees the login page.

**2.** Student can choose the way (by GSM or Email) of s/he gets a random password to use in the login page.(Default: GSM)

**3.** In Settings part, the student can change her/his password.

**4.** In Settings part, the student can choose the way(by GSM or Email) of receiving messages and how many days before s/he wants to be informed about coming exams.(Default: GSM, 7 days ago)

**5.** In Information part, there are student’s name, surname, school ID, advisor name, faculty, department, class, address, email address, phone number and picture.

**6.** Student can see exam calendar of the courses which s/he takes in the semester with gridview. 

**7.** Student can sort the exams, which are in gridview, by some properties such as course code, course name, date of the exam etc.

**8.** In exam calendar, there are course code, course name, exam’s date, class, time, duration, additional notes. For these additional notes, there are alert. When the student clicks the alert link, this course’s notes will be opened as popup.

**9.** There are some options under exam calendar to print out the calendar.

**10.** Student can see courses that s/he takes in the semester with course name, course code and lecturer of the course.

**11.** Student can see announcements in her/his main page.

**12.** In Setting part, if student want to be notified when the teacher assigns an exam in a certain day in the system, s/he can choose “I want to be notified” choice to get to be notified in that moment.

### **2.2.2. Teacher Use Case**

**Use Case:**

* Login to the system.
* See the exam calendar
* Set the personal information
* See the given courses
* See the announcements
* See the personal information
* Make an announcement
* Request for an exam
* Cancel the request for an exam

**Diagram:**

![](https://image.ibb.co/eAUefG/teacherusecase.jpg)

_**Figure 3:**_ Teacher Use Case

**Brief Description:**

A teacher can be able to login to the system, see the own exam calendar and announcements. In addition, the teacher shall be able to set and see the personal information and see the taken courses. Also, the teacher can be able to make an announcement for the courses given by him/her. An exam request can be done by the teacher.

**Initial Step-by-Step Description:**

**1.** The teacher can log in to the system.

**2.** He/she will be able to see the exam schedule and announcements in his / her page.

**3.** In Settings part, teacher can choose the way(by GSM or Email) of receiving messages and how many days before s/he want to be informed about coming exams which s/he give as a course.(Default: GSM, 7 days ago)

**4.** He/she will be able to change the password from the settings section.

**5.** The teacher will be able to choose to take alert how many days in advance. At the same time, he/she can choose to take via email or via. (default: gsm, 7 days in advance)

**6.** He/she will be able to see his/her personal informations in the about section. (Name, surname, department, faculty, title, address, telephone, email and picture)

**7.** He/she will be able to see courses which are given by him/her.

**8.** He/she can see his/her own exam calendar.

**9.** The parts that can be seen in the exam schedule; the code of the course, the name of the course, the date of the exam, the class, the duration of the exam, the time of the examination, approval status, the examiner supervisor in the exam.

**10.** Teacher are able to sort the exams which are in the gridview control according to certain characteristics. (course name, course code, exam date etc.)

**11.** When teacher requests for an exam; the name of the examination, which department’s, which classroom, daytime interval, time interval, supervisor assistant preference, class type, student absence information can be entered.

**12.** After teacher clicks on the request button, a pop-up which includes “You requested XXX exam’s time period in between DD-MM-YYYY and DD-MM-YYYY. Do you confirm your request?”will be opened in the screen.

**13.** When the exam is approved, teacher will receive a confirmation message such as “In DD-MM-YYYY at XX:XX you have XXX’s exam, do you confirm it?” 

**14.** When teacher confirm the confirmation message, the exam is set in the exam calendar. If teacher does not, the teacher should make a new request.

### **2.2.3. Assistant Use Case**

**Use Case:** 

* Login to the system
* See the exam calendar
* Set the personal information
* See the announcements
* See the personal information
* See the assigned exams

**Diagram:**

![](https://image.ibb.co/nDhJPb/asistantusecase.jpg)

_**Figure 4:**_ Asistant Use Case

**Brief Description:**

An assistant can be able to login to the system, see the own exam calendar and announcements. In addition, the assistant shall be able to set and see the personal information and see the assigned exams.

**Initial Step-by-Step Description:**

**1.** Assistant can login into system.

**2.** Assistant can see calendar of exam and announcements.

**3.** Assistant can choose the way (by GSM or Email) of  s/he get random password to use in login page.(Default: GSM)

**4.** In Settings part, assistant can change her/his password.

**5.** In Settings part, assistant can choose the way(by GSM or Email) of receiving messages and how many days before s/he want to be informed about coming exams.(Default: GSM, 7 days ago)

**6.** In Information part, there are chair of department's name, surname, faculty, department, address, email address, phone number and picture.

**7.** The assistant will be able to get his own exam schedule.

**8.** Course code, course name, exam date, exam class, exam duration, exam hour, exam notes and asistant of the exam can be seen in the exam schedule.

**9.** Assistant can sort the exams, which are in gridview, by some properties such as course code, course name, date of the exam etc.

**10.** When the exam is approved, the assistant will be informed by the system via Email or GSM. 

**11.** In Setting part, if assistant want to be notified when teacher assigns an exam for this assistant in a certain day in the system, s/he can choose “I want to be notified” choice to get to be notified in that moment.


### **2.2.4. Chair of Department**

**Use Case:**

* Login to the system
* See the exam calendar
* Set the personal information
* See the announcements
* See the personal information

**Diagram:**
![](https://image.ibb.co/mmW1cw/chairofdepartmentusecase.jpg)

_**Figure 5:**_ Chair of Department Use Case

**Brief Description:**

A chair of a department can be able to login to the system, see the whole exam calendar of his/her department and announcements. In addition, the chair of the department shall be able to set and see the personal information. If s/he also gives courses, s/he has teacher abilities.

**Initial Step-by-Step Description:**

**1.** Chair of department can login into system.

**2.** Chair of department can see calendar of exam and announcements.

**3.** Chair of department can choose the way (by GSM or Email) of  s/he get random password to use in login page.(Default: GSM)

**4.** In Settings part, chair of department can change her/his password.

**5.** In Settings part, chair of department can choose the way(by GSM or Email) of receiving messages and how many days before s/he want to be informed about coming exams.(Default: GSM, 7 days ago)

**6.** In Information part, there are chair of department’s name, surname, faculty, department, address, email address, phone number and picture.

**7.** In exam calendar, chair of department can reach information such as course code, course name, lecturer of the course, proctor(assistant), exam’s date, class, time, duration, additional notes. 

**8.** Chair of department can sort the exams, which are in gridview, by some properties such as course code, course name, date of the exam etc.

**9.** There are some options under exam calendar to print out the exam calendar of the department.

### **2.2.5. Chair of Faculty**

**Use Case:**

* Login to the system
* See the exam calendar
* Set the personal information
* See the announcements
* See the personal information

**Diagram:**

![](https://image.ibb.co/c9gZxw/chairoffaculty.jpg)

_**Figure 6:**_ Chair of Faculty Use Case

**Brief Description:**

A chair of a department faculty can be able to login to the system, see the whole exam calendar of his/her faculty and announcements. In addition, the chair of the faculty shall be able to set and see the personal information. If s/he also gives courses, s/he has teacher abilities.

**Initial Step-by-Step Description:**

**1.** Chair of faculty can login into system.

**2.** Chair of faculty can see calendar of exam and announcements.

**3.** Chair of faculty can choose the way (by GSM or Email) of  s/he get random password to use in login page.(Default: GSM)

**4.** In Settings part, chair of faculty can change her/his password.

**5.** In Settings part, chair of faculty can choose the way(by GSM or Email) of receiving messages and how many days before s/he want to be informed about coming exams.(Default: GSM, 7 days ago)

**6.** In Information part, there are chair of faculty’s name, surname, faculty, department, address, email address, phone number and picture.

**7.** In exam calendar, chair of faculty can reach information such as course code, course name, lecturer of the course, proctor(assistant), exam’s date, class, time, duration, additional notes. 

**8.** Chair of faculty can sort the exams, which are in gridview, by some properties such as course code, course name, date of the exam etc.

**9.** There are some options under exam calendar to print out the exam calendar of the faculty.

### **2.2.6. Rector**

**Use Case:**

* Login to the system
* See the exam calendar
* Set the personal information
* See the announcements
* See the personal information

**Diagram:**

![](https://image.ibb.co/eBOgcw/rectorusecase.jpg)

_**Figure 7:**_ Rector Use Case

**Brief Description:**

A rector can be able to login to the system, see the whole exam calendar of the university and announcements. In addition, the rector shall be able to set and see the personal information. If s/he also gives courses, s/he has teacher abilities.

**Initial Step-by-Step Description:**

**1.** Rector can login into system.

**2.** In main page, rector can see calendar of exam and announcements.

**3.** Rector can choose the way (by GSM or Email) of  s/he get random password to use in login page in Setting page.(Default: GSM)

**4.** In Settings part, rector can change her/his password

**5.** In Settings part, chair of department can choose the way(by GSM or Email) of receiving messages and how many days before s/he want to be informed about coming exams.(Default: GSM, 7 days ago)

**6.** In Information part, there are rector’s name, surname, faculty, department, address, email address, phone number and picture.

**7.** In exam calendar, rector can reach information such as course code, course name, lecturer of the course, proctor(assistant), exam’s date, class, time, duration, additional notes.

**8.**  Rector can sort the exams, which are in gridview, by some properties such as course code, course name, date of the exam etc.

**9.** There are some options under exam calendar to print out the exam calendar of the faculty.

### **2.2.7. Admin or Main User**

**Use Case:**

* Login to the system
* See the exam calendar
* Set the personal information
* See the announcements
* See the personal information
* Give authorizations to any user
* Start the Exam Proctor and Class Assignment System

**Diagram:**

![](https://image.ibb.co/kpLSHw/adminusecase.jpg)

_**Figure 8:**_ Admin Use Case

**Brief Description:**

A main user can be able to login to the system, see the whole exam calendar of the university and announcements. In addition, the main user shall be able to set and see the personal information. Main user starts the system or distribution of exams and can be able to give authorizations to any user s/he wants.

**Initial Step-by-Step Description:**

**1.** Admin can log in to the system.

**2.** Admin can see the exam schedule and announcements.

**3.** In Settings part, admin can change her/his password.

**4.** Admin can see see personal informations in the about part (Name, surname, department, faculty, title, address, telephone, email ve picture)

**5.** There are some options under exam calendar to print out the exam calendar of all exams in college.

**6.** Admin will be able to see course code, name of course, date, class, duration, time, supervisor teacher, notes in the exam schedule.

**7.** Admin can sort the exams, which are in gridview, by some properties such as course name, course code, exam date etc.

**8.** Admin will make start the exam distribution system.

**8.1.** At the end of each day, the admin will create the exam schedule for the exams that were requested on that day.

**9.** The admin will be able to authorize the requested person.

**9.1.** Admin will enter the TC number of the person whom he wants to authorize. When he/she click the give authorization named button, he/she will get through his/her phone a random password and the name of the person he/she wants to authorize.

**9.2.** When the password is entered correctly by the admin, he/she will be given the authority he wants.

**9.3.** When admin enter her/his password incorrectly for 3 times, s/he will be not able to access the authorization part for 1 hour.


 ## 2.3. User Characteristics

* Only students, teachers, assistants, chairs of departments and faculties,  rector, main user and school system can use this Exam Proctor and Class Assignment system.
* All they need is the Internet connection to use this system.

## 2.4. Product Perspective

Exam Proctor and Class Assignment Project is a project developed by the helping of the firm that is also the stakeholder of this project, GES TELEKOM. This project aims to schedule of the exams in any university with a less conflict, and it also helps the people who arrange the planning of the exams. 

### 2.4.1. Development Methodology

During the project which is focused on the education sector, the scrum method is chosen to use which is an agile development methodology. The software manager of the stakeholder firm suggested agile methodology for this project because of some reasons. A reason to choosing of agile development methodology with respect to others is that agile works more rapidly with respect to waterfall method and others. Also the circumstances and design of the project can be changed during the project and it makes the project more flexible. Most significant reason to use agile method is that teachers expect to observe the senior project in short terms, by using an agile method the project can be shown in any part of the project. By using the scrum method, new changes can be implemented during the any parts of the project. In consequence of the above reasons, the usage of scrum method is suitable for development of the project.

# 3. REQUIREMENT SPECIFICATION
## 3.1. External Interface Requirements
### 3.1.1. User Interfaces
The user interface will be worked on Windows and Web.

### 3.1.2. Hardware Interfaces
There are no external hardware interface requirements.

### 3.1.3. Software Interfaces
There are no external software interface requirements.

### 3.1.4. Communications Interfaces
There are no external communication interface requirements.

## 3.2. Functional Requirements
In this part, main functions of Exam Proctor and Class Assignment System is shown below.

### 3.2.1. Student Use Case
The main sequential functions of student-side of the system are shown in below tables.

#### 3.2.1.1. Login to the System
| Case | Description |
| --- | --- |
| Use Case Name: | Login to the system |
| Xref: | Section 2.2.1, Student Use Case |
| Trigger: | Click on the Login button |
| Pre-Condition: | All information come from the Exam Proctor and Class Assignment database about students |
| Basic Path: | Student opens the website |
| Alternative Path: | None |
| Post-Condition: | Student can be able to see exam calendar, taken courses by him/her, announcement of his/her courses, and personal information. It can be able to set the personal information |
| Exception Paths: | If the all written information, TC no and password, security code are not true, or click on the Logout button |
| Other: | Section 2.2.0, General Use Case about Login |

#### 3.2.1.2. Set the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | Set the personal information |
| Xref: | Section 2.2.1, Student Use Case |
| Trigger: | Click on the Settings button |
| Pre-Condition: | Access the settings page |
| Basic Path: | Student opens the settings page |
| Alternative Path: | None |
| Post-Condition: | Student can be able to change the approval situation about the platform where the random security code comes, password and alert attribute of the system for herself/himself |
| Exception Paths: | The attempt may be abandoned at any time |
| Other: | As a default for approval situation is chosen as GSM, and default value of alert attribute is alerting the student 7 days before the exam. |

#### 3.2.1.3. See the Exam Calendar
| Case | Description |
| --- | --- |
| Use Case Name: | See the exam calendar |
| Xref: | Section 2.2.1, Student Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Student opens the website |
| Alternative Path: | None |
| Post-Condition: | Student reaches the her/his exams’ information |
| Exception Paths: | If the exam calendar has not created yet  |
| Other: | Student can be able to print out the exam calendar as pdf export, excel export or word export. |

#### 3.2.1.4. See the Taken Courses
| Case | Description |
| --- | --- |
| Use Case Name: | See the taken courses |
| Xref: | Section 2.2.1, Student Use Case |
| Trigger: | Click on the My Courses button |
| Pre-Condition: | Login to the system |
| Basic Path: | Student clicks to the My Courses button which is in the main page of the website |
| Alternative Path: | None |
| Post-Condition: | Student reaches the taken courses information that are course name, course code, course’s teacher name |
| Exception Paths: | If the student does not take any lessons  |
| Other: | None |

#### 3.2.1.5. See the Announcements
| Case | Description |
| --- | --- |
| Use Case Name: | See the announcements |
| Xref: | Section 2.2.1, Student Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Student opens the website |
| Alternative Path: | None |
| Post-Condition: | Student can be able to see the announcements about her/his taken courses |
| Exception Paths: | If there is no announcements |
| Other: | The announcements section will be on the right side of the page |

#### 3.2.1.6. See the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | See the Personal Information |
| Xref: | Section 2.2.1, Student Use Case |
| Trigger: | Click on the Information button |
| Pre-Condition: | Login to the system |
| Basic Path: | Student clicks the Information button on the main page of the website |
| Alternative Path: | None |
| Post-Condition: | Student can be able to see her/his personal information |
| Exception Paths: | None |
| Other: | None |

### 3.2.2. Teacher Use Case
The main sequential functions of teacher-side of the system are shown in below tables.
#### 3.2.2.1. Login to the System
| Case | Description |
| --- | --- |
| Use Case Name: | Login to the system |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Click on the Login button |
| Pre-Condition: | All information come from the Exam Proctor and Class Assignment database about teachers |
| Basic Path: | Teacher opens the website |
| Alternative Path: | None |
| Post-Condition: | Teacher can be able to see exam calendar, given courses by him/her, announcement of his/her courses, and personal information. It can be able to set the personal information and make an announcement. Also, a teacher can be able to request for an exam which is given by her/him |
| Exception Paths: | If the all written information, TC no and password, security code are not true, or click on the Logout button |
| Other: | Section 2.2.0, General Use Case about Login|

#### 3.2.2.2. Set the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | Set the personal information |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Click on the Settings button |
| Pre-Condition: | Access the settings page |
| Basic Path: | Teacher opens the settings page |
| Alternative Path: | None |
| Post-Condition: | Teacher can be able to change the approval situation about the platform where the random security code comes, password and alert attribute of the system for herself/himself |
| Exception Paths: | The attempt may be abandoned at any time |
| Other: | As a default for approval situation is chosen as GSM, and default value of alert attribute is alerting the student 7 days before the exam |

#### 3.2.2.3. See the Exam Calendar
| Case | Description |
| --- | --- |
| Use Case Name: | See the exam calendar |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Teacher opens the website |
| Alternative Path: | None |
| Post-Condition: | Teacher reaches the her/his exams’ information |
| Exception Paths: | TIf the exam calendar has not created yet |
| Other: | Teacher can be able to print out the exam calendar as pdf export, excel export or word export |

#### 3.2.2.4. See the Given Courses
| Case | Description |
| --- | --- |
| Use Case Name: | See the taken courses |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Click on the My Courses button |
| Pre-Condition: | Login to the system |
| Basic Path: | Teacher clicks to the My Courses button which is in the main page of the website |
| Alternative Path: | None |
| Post-Condition: | Teacher reaches the given courses information |
| Exception Paths: | If the teacher does not give any lessons |
| Other: | None |

#### 3.2.2.5. See the Announcements
| Case | Description |
| --- | --- |
| Use Case Name: | See the announcements |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Teacher opens the website |
| Alternative Path: | None |
| Post-Condition: | Teacher can be able to see the announcements about her/his given courses |
| Exception Paths: | If there is no announcements |
| Other: | The announcements section will be on the right side of the page |

#### 3.2.2.6. See the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | See the Personal Information |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Click on the Information button |
| Pre-Condition: | Login to the system |
| Basic Path: | Teacher clicks the Information  button on the main page of the website |
| Alternative Path: | None |
| Post-Condition: | Teacher can be able to see her/his personal information |
| Exception Paths: | None |
| Other: | None |

#### 3.2.2.7. Make an Announcement
| Case | Description |
| --- | --- |
| Use Case Name: | Make an Announcement |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Click on the Add Announcement button |
| Pre-Condition: | Click to the Given Courses section, and fill all necessary information about an announcement |
| Basic Path: | Teacher clicks to the Given Courses button in the main page, and clicks the add announcement button |
| Alternative Path: | None |
| Post-Condition: | Teacher’s announcement can be seen |
| Exception Paths: | Clicks to the Cancel button |
| Other: | None |

#### 3.2.2.8. Request for an Exam
| Case | Description |
| --- | --- |
| Use Case Name: | Request for an Exam |
| Xref: | Section 2.2.2, Teacher Use Case |
| Trigger: | Click on the Request Exam button |
| Pre-Condition: | Login to the system, and fill all necessary information about the exam |
| Basic Path: | Teacher clicks to the Request Exam button in the main page |
| Alternative Path: | None |
| Post-Condition: | Teacher has been requested for an exam |
| Exception Paths: | If the teacher has already been requested for this exam, or clicks to the Cancel button |
| Other: | None |

### 3.2.3. Assistant Use Case
The main sequential functions of assistant-side of the system are shown in below tables.
#### 3.2.3.1. Login to the System
| Case | Description |
| --- | --- |
| Use Case Name: | Login to the system |
| Xref: | Section 2.2.3, Assistant Use Case |
| Trigger: | Click on the Login button |
| Pre-Condition: | All information come from the Exam Proctor and Class Assignment database about assistants |
| Basic Path: | Assistant opens the website |
| Alternative Path: | None |
| Post-Condition: | Assistant can be able to see exam calendar, announcement, and personal information. It can be able to set the personal information. |
| Exception Paths: | If the all written information, TC no and password, security code are not true, or click on the Logout button |
| Other: | Section 2.2.0, General Use Case about Login |

#### 3.2.3.2. Set the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | Set the personal information |
| Xref: | Section 2.2.3, Assistant Use Case |
| Trigger: | Click on the Setting button |
| Pre-Condition: | Access the settings page |
| Basic Path: | Assistant opens the settings page |
| Alternative Path: | None |
| Post-Condition: | Assistant can be able to change the approval situation about the platform where the random security code comes, password and alert attribute of the system for herself/himself |
| Exception Paths: | The attempt may be abandoned at any time |
| Other: | As a default for approval situation is chosen as GSM, and default value of alert attribute is alerting the student 7 days before the exam. |

#### 3.2.3.3. See the Assigned Exam Calendar
| Case | Description |
| --- | --- |
| Use Case Name: | See the exam calendar |
| Xref: | Section 2.2.3, Assistant Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Assistant opens the settings page |
| Alternative Path: | None |
| Post-Condition: | Assistant reaches the her/his exams’ information |
| Exception Paths: | If the exam calendar has not created yet |
| Other: | Assistant can be able to print out the exam calendar as pdf export, excel export or word export. |

#### 3.2.3.4. See the Announcements
| Case | Description |
| --- | --- |
| Use Case Name: | See the announcements |
| Xref: | Section 2.2.3, Assistant Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Assistant opens the settings page |
| Alternative Path: | None |
| Post-Condition: | Assistant can be able to see the announcements about her/his given courses |
| Exception Paths: | If there is no announcements |
| Other: | The announcements section will be on the right side of the page |

#### 3.2.3.5. See the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | See the Personal Information |
| Xref: | Section 2.2.3, Assistant Use Case |
| Trigger: | Click on the Information button |
| Pre-Condition: | Login to the system |
| Basic Path: | Assistant clicks the About button on the main page of the website |
| Alternative Path: | None |
| Post-Condition: | Assistant can be able to see her/his personal information |
| Exception Paths: | None |
| Other: | None |

### 3.2.4. Chair of Department, Chair of Faculty, and Rector Use Cases
The main sequential functions of chair of department, chair of faculty and rector-sides of the system are shown in below tables. These 3 users’ use case tables are nearly same with each other, so the common use case tables are used in this section.
#### 3.2.4.1. Login to the System
| Case | Description |
| --- | --- |
| Use Case Name: | Login to the system |
| Xref: |Section 2.2.4, Chair of Department Use Case , Section 2.2.5, Chair of Faculty Use Case ,Section 2.2.6, Rector Use Case |
| Trigger: | Click on the Login button |
| Pre-Condition: | All information come from the Exam Proctor and Class Assignment database about chair of department, chair of faculty and rector. |
| Basic Path: | User opens the website |
| Alternative Path: | None |
| Post-Condition: | User can be able to see exam calendar, announcement, and personal information. It can be able to set the personal information |
| Exception Paths: | If the all written information, TC no and password, security code are not true, or click on the Logout button |
| Other: | Section 2.2.0, General Use Case about Login |

#### 3.2.4.2. Set the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | Set the personal information |
| Xref: |Section 2.2.4, Chair of Department Use Case , Section 2.2.5, Chair of Faculty Use Case ,Section 2.2.6, Rector Use Case |
| Trigger: | Click on the Setting button |
| Pre-Condition: | Access the settings page |
| Basic Path: | User opens the settings page |
| Alternative Path: | None |
| Post-Condition: | User can be able to change the approval situation about the platform where the random security code comes, password and alert attribute of the system for herself/himself |
| Exception Paths: | The attempt may be abandoned at any time |
| Other: | As a default for approval situation is chosen as GSM, and default value of alert attribute is alerting the student 7 days before the exam. |

#### 3.2.4.3. See the Exam Calendar Specifically
| Case | Description |
| --- | --- |
| Use Case Name: | See the exam calendar |
| Xref: |Section 2.2.4, Chair of Department Use Case , Section 2.2.5, Chair of Faculty Use Case ,Section 2.2.6, Rector Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | User opens the website |
| Alternative Path: | None |
| Post-Condition: | Chair of department reaches the own department exam calendar. Chair of faculty reaches the own faculty exam calendar. Rector reaches the whole exam calendar of the university. |
| Exception Paths: | If the exam calendar has not been created yet |
| Other: | User can be able to print out the exam calendar as pdf export, excel export or word export. |

#### 3.2.4.4. See the Announcements
| Case | Description |
| --- | --- |
| Use Case Name: | See the announcements |
| Xref: |Section 2.2.4, Chair of Department Use Case , Section 2.2.5, Chair of Faculty Use Case ,Section 2.2.6, Rector Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | User opens the website |
| Alternative Path: | None |
| Post-Condition: | Chair of department can be able to see the announcements about own department. Chair of faculty can be able to see the announcements about own faculty. Rector can be able to see the announcements about whole university.|
| Exception Paths: | If there is no announcements |
| Other: | The announcements section will be on the right side of the page |

#### 3.2.4.5. See the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | See the Personal Information |
| Xref: |Section 2.2.4, Chair of Department Use Case , Section 2.2.5, Chair of Faculty Use Case ,Section 2.2.6, Rector Use Case |
| Trigger: | Click on the Information button |
| Pre-Condition: | Login to the system |
| Basic Path: | User clicks the About button on the main page of the website |
| Alternative Path: | None |
| Post-Condition: | User can be able to see her/his personal information|
| Exception Paths: | None |
| Other: | None |

### 3.2.5. Main User Use Case
The main sequential functions of main user-side of the system are shown in below tables.
#### 3.2.5.1. Login to the System
| Case | Description |
| --- | --- |
| Use Case Name: | Login to the system |
| Xref: | Section 2.2.7, Main User Use Case |
| Trigger: | Click on the Login button |
| Pre-Condition: | Login to the system |
| Basic Path: | Main user opens the website |
| Alternative Path: | None |
| Post-Condition: | Main user can be able to see the whole exam calendar, announcement, and personal information. It can be able to set the personal information. Main user shall be able to give authorizations to any user s/he wants and starts the Exam Proctor and Class Assignment System |
| Exception Paths: | If the all written information, TC no and password, security code are not true, or click on the Logout button |
| Other: | Section 2.2.0, General Use Case about Login |

#### 3.2.5.2. Set the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | Set the personal information |
| Xref: | Section 2.2.7, Main User Use Case |
| Trigger: | Click on the Setting button |
| Pre-Condition: | Access the settings page |
| Basic Path: | Main user opens the settings page |
| Alternative Path: | None |
| Post-Condition: | Main user can be able to change password |
| Exception Paths: | The attempt may be abandoned at any time |
| Other: | None |

#### 3.2.5.3. See the Whole Exam Calendar
| Case | Description |
| --- | --- |
| Use Case Name: | See the exam calendar |
| Xref: | Section 2.2.7, Main User Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Main user opens the website |
| Alternative Path: | None |
| Post-Condition: | Main user reaches the university’s all exam calendars |
| Exception Paths: | If the exam calendar has not created yet |
| Other: | Main user can be able to print out the exam calendar as pdf export, excel export or word export. |

#### 3.2.5.4. See the Announcements
| Case | Description |
| --- | --- |
| Use Case Name: | See the announcements |
| Xref: | Section 2.2.7, Main User Use Case |
| Trigger: | Visit main page of the system |
| Pre-Condition: | Login to the system |
| Basic Path: | Main user opens the website |
| Alternative Path: | None |
| Post-Condition: | Main user can be able to see the whole announcements |
| Exception Paths: | If there is no announcements |
| Other: | The announcements section will be on the right side of the page |

#### 3.2.5.5. See the Personal Information
| Case | Description |
| --- | --- |
| Use Case Name: | See the Personal Information |
| Xref: | Section 2.2.7, Main User Use Case |
| Trigger: | Click on the Information button |
| Pre-Condition: | Login to the system |
| Basic Path: | Main user clicks the About button on the main page of the website |
| Alternative Path: | None |
| Post-Condition: | Main user can be able to see her/his personal information |
| Exception Paths: | None |
| Other: | None |

#### 3.2.5.6. Give Authorizations to Any User
| Case | Description |
| --- | --- |
| Use Case Name: | Give authorizations to any user |
| Xref: | Section 2.2.7, Main User Use Case |
| Trigger: | Click on the Give Authorization button |
| Pre-Condition: | Enters the random security code which comes to the main user’s phone truly |
| Basic Path: | Main user clicks the Give authorizations button on main page |
| Alternative Path: | None |
| Post-Condition: | Main user can be able to give an authorization to the person whose information is written |
| Exception Paths: | If main user cannot enter the true random security code 3 times, Give Authorizations button will not be enable for an hour |
| Other: | None |

#### 3.2.5.7. Start the Exam Proctor and Class Assignment System
| Case | Description |
| --- | --- |
| Use Case Name: | Start the Exam Proctor and Class Assignment System |
| Xref: | Section 2.2.7, Main User Use Case |
| Trigger: | Click on the Create Exam Calendar button |
| Pre-Condition: | It should be a list of requested exams |
| Basic Path: | Main user clicks the Exam Requests  button on main page, and  then clicks Create Exam Calendar button |
| Alternative Path: | None |
| Post-Condition: | At the end of the each day, the exam calendars are created to be fair |
| Exception Paths: | If there is no exam requests |
| Other: | None |

## 3.3. Non-functional Requirements
Some significant non-functional requirements for the Exam Proctor and Class Assignment System are listed below.

| Non-functional Requirement  | Description |
| ------------- | ------------- |
| Security  | 1. When a user logins to the system, a random security code is sent to his/her phone or email address. The user should enter the code truly to enter the website. 2. All information of users is kept secret in the database system. 3. When a main user wants to give an authorization to any user, again a random security code is sent to admin. |
| Usability  | 1. If the written information on login page is wrong, there will be an error message. 2. If the necessary information is not written, there will be an error message.  |
| Portability  | Exam Proctor and Class Assignment System is produced by using Visual Studio, C# and ASP.Net. The system can be transport to mobile.  |













