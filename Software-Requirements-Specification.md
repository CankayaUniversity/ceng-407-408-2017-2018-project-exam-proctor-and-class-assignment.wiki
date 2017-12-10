# **1.INTRODUCTION**
 ## **1.1.Purpose**
  
 The purpose of this document is to represent the Exam Proctor and Class Assignment System. This document explains the system's software requirements of the project. The purpose of this system is to develop a system that distributes exams performed at an educational organization to the classes correctly by arranging suitable proctors. The main goal of this project is to prevent overlaps and conflicts between any exam dates, classrooms, and supervisor at the exam. This document includes use case diagrams and initial step by step description. Also, this document explains how users and stakeholders interact with this system detaily.

 ## **1.2. Scope of Project**

In exam assignment of many colleges, there are some errors which make overlap and conflict between exam dates, classes and even proctors. It causes waste of time and stress before the exams. To solve this problem, the proctor and class assignment system is necessary to provide efficient systems for collages. The aim of this project is to develop a system that distributes exams, classes, and proctors without conflicts and overlaps which we and many students need in real life. The stakeholder is GES TELEKOM. This project use database of a college which includes tables of users, courses, classes, etc. The table of users has important attribute which shows the type of users because not all users reach the same pages (Not all users have same authority). This system also considers users'(student, teacher, assistant...) security so users will log in the system with their TC but they can only access to their personal page with the password which assigned to their GSM numbers or emails. When users reach to their personal page, they can see exam calendar which courses they are related; lessons are taken by students and given by teachers. Students can only see the information of exams but teachers can also make changes. This project offers to prevent manually assignment mistakes.

 ## **1.3. Glossary**

TABLE

 ## **1.4. Overview of Document**

This document has three main parts. The first part, “Introduction” explains purpose, scope and glossary of this project in general. The second part, “Overall Description” shows system environment and functional requirements with use case diagrams. In the last part, “Requirement Specification” there are more detailed explanation of requirements, non-functional requirements with use cases and interfaces.

# **2. OVERALL DESCRIPTION**

The following part of the project involves the overall description of the Exam Proctor and Class Assignment Project. Especially, this part elaborates on a system environment of the project as a use case diagram, all functional requirements whose eight users of the project, user characteristics, and product perspective. 

 ## **2.1. System Environment**

foto ekleyeceğim.

## **2.2. Functional Requirements Specification**

Exam Proctor and Class Assignment System has 8 users which are student, teacher, assistant, chair of department, chair of faculty, rector, school system and a main user.

### **2.2.1. General Use Case about Login **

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


### **2.2.1. Student Use Case **

**Use Case:**
* Login to the system
* See the exam calendar
* Set the personal information
* See the taken courses
* See the announcements
* See the personal information

**Diagram:**

student use case fotosu eklenecek.

**Brief Description:** 

A student can be able to login to the system, see the own exam calendar and announcements. In addition, the student shall be able to set and see the personal information and see the taken courses.

**Initial Step-by-Step Description:**

**1.** When a student enters to the system, s/he sees the login page.

**2.** Student can choose the way (by GSM or Email) of s/he get random password to use in login page.(Default: GSM)

**3.** In Settings part, student can change her/his password.

**4.** In Settings part, student can choose the way(by GSM or Email) of receiving messages and how many days before s/he want to be informed about coming exams.(Default: GSM, 7 days ago)

**5.** In Information part, there are student’s name, surname, school ID, advisor name, faculty, department, class, address, email address, phone number and picture.

**6.** Student can see exam calendar of the courses which s/he takes in the semester with gridview. 

**7.** Student can sort the exams, which are in gridview, by some properties such as course code, course name, date of the exam etc.

**8.** In exam calendar, there are course code, course name, exam’s date, class, time, duration, additional notes. For these additional notes, there are alert. When student clicks the alert link, this course’s notes will be opened as popup.

**9.** There are some options under exam calendar to print out the calendar.

**10.** Student can see courses that s/he takes in the semester with course name, course code and lecturer of the course.

**11.** Student can see announcements in her/his main page.

**12.** In Setting part, if student want to be notified when teacher assigns an exam in a certain day in the system, s/he can choose “I want to be notified” choice to get to be notified in that moment.

### **2.2.3. Teacher Use Case**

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

teacher use case eklenecek