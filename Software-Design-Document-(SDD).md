## TABLE OF CONTENTS
1. [INTRODUCTION](#1-introduction)

1.1. [Purpose](#11-purpose)

1.2. [Scope of Project](#12-scope-of-project)

1.3. [Glossary](#13-glossary)

1.4. [Overview of Document](#14-overview-of-document)

1.5. [Motivation](#15-motivation)

2. [DEPLOYMENT DIAGRAM](#2-deployment-diagram)

2.1. [Client](#21-client)

2.2. [Server](#22-server)

2.3. [MsSQL](#23-mssql)

2.4. [ASP.NET](#24-Asp.net)

2.5. [C#](#25-c#)

2.6. [HTML CSS JS](#26-html-css-js)

3. [SYSTEM ARCHITECTURE](#3-system-architecture)

3.1. [Architectural Design](#31-architectural-design)

3.1.1. [User](#311-user)

3.1.2. [Student](#312-student)

3.1.3. [Teacher](#313-teacher)

3.2. [Work Plan](#32-work-plan)

4. [DATABASE DESIGN](#4-database-design)

4.1. [Exam Database 1](#41-exam-database-1)

4.1.1. [Tables](#411-tables)

4.2. [Exam Database 2](#42-exam-database-2)

4.2.1. [Tables](#412-tables)

4.3. [Database Diagram](#43-database-diagram)

4.4. [ER Diagram](#44-er-diagram)

4.5. [UML Class Diagram](#45-uml-class-diagram)

5. [INTERFACE DESIGN](#5-interface-design)

6. [REFERENCES](#6-references)



# **1. INTRODUCTION**
 ## **1.1. Purpose**
The purpose of this document is to represent the design of Exam Proctor and Class Assignment System. Detailed description of software design of the system is explained with diagrammatic representations. The purpose of this system is to distribute exams performed at an educational organization to the classes correctly by arranging suitable proctors. The main goal of this project is to prevent overlaps and conflicts between any exam dates, classrooms, and proctor at the exam. This software design document includes deployment diagram, system architecture, database design, and motivation of the project. 
 
 ## **1.2. Scope of Project**
In system’s requirement specification document, how system would behave and its interaction with users were explained in detail. In order to solve the exam conflict problem, the proctor and class assignment system is necessary that would provide efficient exam arrangement in higher education institutions. The aim of this project is to develop a system that distributes exams, classes, and proctors without conflicts and overlaps which we and many students need in real life. This project will use database of a college which includes all necessary information such as tables of users, courses, classes, etc. details of the database tables and diagrams are explained in this document. System will ask authorization to reach to certain functions. This system also considers users’ security by letting users logging in to the system with their TC ID numbers. However, users can only access to their personal accounts with the password which is sent to their GSM numbers or emails. When users reach to their personal page, they can view exam calendar which courses they are related; courses that are taken by students and given by teachers. Students can only view the exams but teachers can also make changes about exam date, exam time and exam place. This project aims to prevent exam assignment mistakes when performed manually.
 
 ## **1.3. Glossary**
| TERM  | DEFINITION |
| ------------- | ------------- |
| SDD  | Software Design Document  |
| Database | Location of all users’ information.  |
| GUI | Graphical User Interface  |
| Iterative Development  | Iterative development is an approach in which overall life cycle of the software formed of several iterations to building software.  |

 ## **1.4. Overview of Document**
This document has 5 sections. First one is introduction section which includes purpose, scope, glossary, overview of document and motivation of the project. The second one is deployment diagram. By using this diagram hardware parts of the system can be seen. The third one is that system's architecture. The fourth section is database design which includes database tables, tables' attributes, attribute types and their sizes. The last section is references.
 
 ## **1.5. Motivation**
In many colleges, exam date planning process is performed manually which creates errors like overlaps and conflicts in exam dates, classes and even proctors. This causes waste of time and stress before the exams and as a result it takes too much time to plan the exam calendars. Hence this project we aim to develop an exam proctor and class assignment system. The exam proctor and class assignment system is necessary not only for students but also for teachers to plan the exams with less conflicts and workforce.
 
We use iterative development method. Owing to iterative development, life cycle of the software product divide into many parts. It facilitates the control of the processes. That's why we prefer iterative development in the project. When using this methodology, our priority is meeting the expectation of the company. In order to be able to do this, we get feedback after each resulting software product. Thanks to cyclical nature of the project timeline, we will be able to apply the necessary rework and improvements to the project.

The interfaces of the pages that can be accessed by users with different authorities are designed. System’s architecture is composed. Deployment diagram and Entity relationship diagram are illustrated in this SDD document.

![](https://image.ibb.co/gv2ucn/iterate_UP.gif)

_**Figure 1:**_ Iterative Development System Architecture[1]

# **2. DEPLOYMENT DIAGRAM**
The purpose of the deployment diagram is to explain the working principles of Exam Proctor and Class Assignment System of the website. The main 3 submodules of the system:
1. Client: Has only web browser. Makes a connection between a system and user/main user.
2. Web server: Has web application. In web application development, Html, JavaScript and CSS will be used in the project.
3. Database server: Stores the university information; classes, class types, courses, departments, faculties and user information. MsSQL is used to accumulate all this information.

![](https://image.ibb.co/hpCq4m/deployment.png)

_**Figure 2:**_ Deployment Diagram


 ## **2.1. Client**
The client sends requests to connect the server to accomplish their operations. After connection is established, result can be seen on the web browser.
 
 ## **2.2. Server**
The system has 6 different interfaces for ASP.NET users. There are many fundamentals like email forms, SMS forms, database list.
 
 ## **2.3. MS-SQL**
Ms – SQL is a relational web hosting database that is used to store web site information. It is capable to update the data, and delete the records.
 
 ## **2.4. ASP.NET**
An open source, server-side web application framework which is a subset of the .NET Framework that focuses specifically on building web application, web sites, and web services-[2]-
 
 ## **2.5. C#**
C# is an object-oriented programming language from Microsoft that aims to combine the computing power of C++ -[3]-
 
## **2.5. HTML-CSS-JS**
HTML is used to design contents. CSS is used to determine style of the ASP.NET page. JavaScript is used for behavior such as timer to provide security.

# **3. SYSTEM ARCHITECTURE**

## **3.1. Architectural Design**
In architectural design, user types and their use cases are explained.

### **3.1.1. All User**

_**Name:**_ All Users: Student, Teacher, Assistant, Department Chair, Dean, Rector

_**Type:**_ Web Page

_**Description:**_ User should login to the system to reach the personal home page. The user can enter the system with her/his TC id and random password sent her/his telephone number by the system for the first entry. The system also sends a random security code to the user for each entry. The user can view announcements on her/his main page. In the main page, user’s personal information is seen in the middle of the screen. At top of the main page, there is a header navigation that includes Settings and Exam Calendar buttons. When the user clicks Settings button, settings page is divided into 4 parts; contact information settings, notification settings, password settings and change photo. After clicking Contact Information Settings button, the user can add or delete a new GSM or e-mail address. There is a Save button which saves the chosen information to the database. After clicking Notification Settings button, the user can choose the way(by GSM or Email) of receiving messages and how many days before s/he wants to be informed about coming exams.(Default: GSM, 7 days ago). After clicking Password Settings button, the user can change his/her own password. When user wants to change the password, a confirmation code is sent and popup screen is opened on the website. By approving the confirmation code truly, the password is changed successfully. After clicking Change Photo buttons, user can change the photo if the photo format is correct (.jpg, .png etc.)When clicking Exam Calendar button, an exam calendar can be seen. Below the calendar, there are 2 buttons which are export in pdf, and export in the word. 

_**Operations:**_ 

These 4 operations which are Login(), Set personal information(), view personal information(), view announcement() are common for other user types.


_**Name:**_ Login()

_**Pre-condition:**_ All information comes from the Exam Proctor and Class Assignment database about users

_**Post-condition:**_ User can be able to view exam calendar, taken/given/assigned courses by him/her, the announcement of his/her courses, and personal information. It can be able to set the personal information

_**Exception Path:**_ If the all written information, TC no and password, security code is not true, or click on the Logout button

_**Flow of Events:**_ 

**1.** The user opens Exam Proctor and Class Assignment System website.

**2.** User clicks the Login button.

**3.** The system displays textboxes for login. The user enters his/her TC id and password which is given by university for the first time and clicks Login buttons.

**4.** A random confirmation code is sent to the user’s phone/e-mail address. If the user correctly enters this code, s/he can access the personal home page. If the user does not enter the code 6 times truly, s/he will be on the blacklist of the system.



_**Name:**_ View Announcements()

_**Pre-condition:**_ Login to the system

_**Post-condition:**_ User can be able to view the announcements about her/his taken/given/assigned courses

_**Exception Path:**_ If there are no announcements

_**Flow of Events:**_ 
When the user enters to the main page of the system, he/she can view announcements which are located on the right side of the website.



_**Name:**_ View the personal Information()

_**Pre-condition:**_ Login to the system

_**Post-condition:**_ User can be able to view her/his personal information

_**Exception Path:**_ None

_**Flow of Events:**_ 

When user logins to the system, her/his personal information can be seen at the left side of the website.



_**Name:**_ Set the personal information()

_**Pre-condition:**_ Access the settings page

_**Post-condition:**_ User can be able to change the approval situation about the platform where the random security code comes, password, alert attribute of the system and photo for herself/himself

_**Exception Path:**_ The attempt may be abandoned at anytime

_**Flow of Events:**_ 

**1.** When the user clicks Settings button which is on the menu, he/she can change the personal information.

**2.** After clicking Contact Information Settings button, the user can add or delete a new GSM or e-mail address. There is a Save button which saves the chosen information to the database. 

**3.** After clicking Notification Settings button, the user can choose the way(by GSM or Email) of receiving messages and how many days before s/he wants to be informed about coming exams.(Default: GSM, 7 days ago). 

**4.** After clicking Password Settings button, the user can change his/her own password. When user wants to change the password, a confirmation code is sent and popup screen is opened on the website. By approving the confirmation code truly, the password is changed successfully.

**5.** After clicking Change Photo button, the user can change his/her own photo. If format of the photo is available, user can save the photo.


### **3.1.2. Student**

_**Name:**_ View the taken courses()

_**Pre-condition:**_ Login to the system

_**Post-condition:**_ Student reaches the taken courses information that are course name, course code, course’s teacher name

_**Exception Path:**_ If the student does not take any lessons

_**Flow of Events:**_ 

**1.** In the student’s menu, there is a button whose name is View taken courses. 

**2.** When the student clicks this button, he/she can view taken courses.


### **3.1.3. Teacher**

_**Name:**_ View the given courses()

_**Pre-condition:**_ Login to the system

_**Post-condition:**_ Teacher reaches the given courses information

_**Exception Path:**_ If the teacher does not give any lessons

_**Flow of Events:**_ 


**1.** In the teacher’s menu, there is a button whose name is View given courses. 

**2.** When teacher clicks this button, he/she can view given courses.



_**Name:**_ Make an announcement()

_**Pre-condition:**_ Click on the Given Courses section, and fill all necessary information about an announcement

_**Post-condition:**_ Teacher’s announcement can be seen

_**Exception Path:**_ Clicks to the Cancel button

_**Flow of Events:**_ 

**1.** In the teacher’s menu, there is a button whose name is Add an announcement.

**2.** When teacher clicks this button, he/she can add an announcement. 

**3.** An announcement has announcement name, start and end date, title.



_**Name:**_ Request for an exam()

_**Pre-condition:**_ Login to the system, and fill all necessary information about the exam

_**Post-condition:**_ Teacher has been requested for an exam

_**Exception Path:**_ If the teacher has already been requested for this exam, or clicks to the Cancel button

_**Flow of Events:**_ 

**1.** In the teacher’s menu, there is a button whose name is Request for an exam.

**2.** When teacher clicks this button, he/she can request an exam.

**3.** An exam has the class capacity, type, exam duration, assigned assistant, exam subject, exam starting time.

## **3.2. Work Plan**

![](https://image.ibb.co/deXogx/plan.jpg)

_**Figure 3:**_  Work Plan

The workload schedule of the project can be seen in gantt chart in Figure 3. In each week of the month, it is able to seen that the workload will be done by who. Workload description is detailed explanation also can be found. There are some time periods worked together on the task. The time periods which have different tasks for each team member are performed by the assigned team member.

# **4. DATABASE DESIGN**

## **4.1. Exam Database 1**

### **4.1.1. Tables**

#### **4.1.1.1. Class Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK) | int |  |
| className | varchar |  |
| classCapacity | int |  |
| ipAddress | nvarchar |  |
| classTypeId (FK) | int |  |
| classStatus | bit |  |

**TABLE 1: CLASS**

### **4.1.1.2. Class Type Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	|  |
| classTypeName	| nvarchar	| 100 |
| ipAddress	| nvarchar	| 16 |
| classTypeStatus	| bit	| |

**TABLE 2: CLASS TYPE**

### **4.1.1.3. Course Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int | | 	
| courseName	| nvarchar	| 100 |
| ipAddress	| nvarchar	| 16 |
| courseStatus | bit	| | 
| courseClassDegree	| int	| |
| courseIsActive	| bit	| |

**TABLE 3: COURSE**

### **4.1.1.4. Department Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int | |	
| departmentName	| varchar | 100 |
| refFacultyId (FK)	| int	| |
|totalAssistantNumber	| int	| |
| yearNumber	| int	| |
| isPrepSchool	| bit	| |
| ipAddress	| varchar | 16 |
| departmentStatus | bit | |	

**TABLE 4: DEPARTMENT**

### **4.1.1.5. Admin Calendar Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	|  |
| examStartDate	| int	|  |
| examFinishDate	| datetime |  |	
| requestStartDate	| datetime | | 	
| requestFinishDate	| datetime | |	
| refFacultyId (FK)	| int	| |
| refDepartmentId (FK)	| int	| |
| durationBetweenExams	| int | |	
| userCount	| int	| |
| selectedAssistantNumberbyUserCount	| int	| |
| selectedAssistantNumberbyClassCount	| int	| |
| ipAddress	| varchar | 16 |
| adminCalendarStatus | bit | |	

**TABLE 5: ADMIN CALENDAR**

### **4.1.1.6. Capacity Assistant Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| | 
| refDepartmentId (FK)	| int | |
| refFacultyId (FK)	| int | |
| selectedAssistantNumber	| int	| |
| ipAddress	| nvarchar	| 16 |
| capacityAssistantStatus	| bit	| |

**TABLE 6: CAPACITY ASSISTANT**

### **4.1.1.7. User Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| userName	| nvarchar	| 100 |
| userSurname	| nvarchar	| 100 |
| userTC	| bigint	| int |
| userStudentNo	| int	| |
| userEmail	| nvarchar	| 100 |
| userPassword	| nvarchar	| 20 |
| refDepartmentId (FK)	| int	
| refFacultyId (FK)	| int | |	
| userStatus	| bit	| |
| userTypeId (FK)	| int | |	
| userTitle	| nvarchar	| 30 |
| userClassDegree	| int | |	
| userPhoneNumber	| varchar	| 12 |
| userPhoneNumber2	| varchar	| 12 |
| userEmail2	| nvarchar	| 100 |
| userSelectedApprovalPlatformValue	| nvarchar	| 100 |
| userApprovalDay	| int | | 	
| userApprovalTime	| varchar	| 10 |
| isInformedChecked	| bit	
| ipAddress	| varchar |	16 |

**TABLE 7: USER**

### **4.1.1.8. User Type Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| userTypeName	| nvarchar	| 30 | 
| ipAddress	| varchar	| 16 |
| userTypeStatus	| bit | |	

**TABLE 8: USER TYPE**

### **4.1.1.9. User Course Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| refUserId	| int	| |
| refCourseId	| int	| |
| ipAddress	| varchar	| 16 |
| userCourseStatus	| bit	|  |
  	 	 	
**TABLE 9: USER COURSE**

### **4.1.1.10. Faculty Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| facultyName	| varchar	| 100 |
| ipAddress	| varchar	| 16 |
| facultyStatus	| bit	| |

**TABLE 10: FACULTY**

### **4.1.1.11. Class Department Index Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)  | int  |   |
| refDepartmentId (FK)  | int| |
| refClassId (FK)  | int| |

**TABLE 11: CLASS DEPARTMENT INDEX**

### **4.1.1.12. Exam Calendar Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| refAdminCalendarId (FK)	| int | 	
| refDepartmentId (FK)	| int | | 	
| refCourseId (FK)	| int | |
| examStartDate	| datetime | |	
| examEndDate	| datetime | |	

**TABLE 12: EXAM CALENDAR**

### **4.1.1.13. Course Faculty Department Class Index Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| courseClassDegree	| int	| |
| refDepartmentId (FK)	| int	| |
| refCourseId (FK)	| int	| |
| ipAddress	| nvarchar | 16 |
| indexStatus	| bit | |	

**TABLE 13: COURSE FACULTY DEPARTMENT CLASS INDEX**

### **4.1.1.14. Exam Class List Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| refExamCalendarId (FK) | int	| |
| refClassId (FK)	| int | |	

**TABLE 14: EXAM CLASS LIST**

### **4.1.1.15. Exam Request Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| refClassTypeId (FK)	| int	|  |
| refCourseId (FK)	| int	| |
| refUserId (FK)	| int	 | |
| capacity	| int	| |
| numOfAssistant	| int	| |
| examDuration	| int	| | 
| requestDate	| datetime | |	
| isOptionalClassType	| bit	| |
|isOnlyAssistant	| bit	| |
| ipAddress	| varchar	 | 16 |
| examRequestStatus	| bit | |	

**TABLE 15: EXAM REQUEST**

### **4.1.1.16. Except This Department Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int |  |
| refDepatmentId (FK)	| int |  |
| refCourseId (FK)	| int |  |
| userClassDegree	| int |  |
| totalCount	| int |  |

**TABLE 16: EXCEPT THIS DEPARTMENT**

### **4.1.1.17. Same Department Different Degree Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int |  |
| refDepatmentId (FK)	| int |  |
| refCourseId (FK)	| int |  |
| userClassDegree	| int |  |
| totalCount	| int |  |

**TABLE 17: SAME DEPARTMENT DIFFERENT DEGREE**

### **4.1.1.18. Activation Code Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| Id (PK)	| int	| |
| refUserId (FK)	| int |  |	
| activationCode	| nvarchar	| 10 |
| smsMessageId	| varchar	| 30 |
| ipAddress	| nvarchar	| 16 |
| activationDate	| datetime |  |	
|activationCodeStatus	| bit	|  |

**TABLE 18: ACTIVATION CODE**

## **4.2. Exam Database 2**

### **4.2.1. Tables**

#### **4.2.1.1. Photo Table**
| Attribute Name  | Attribute Type | Attribute Type |
| ------------- | ------------- | ------------- |
| imageId (PK)  | int  |   |
| userPhoto  | nvarchar  | 400 |
| userPhotoSize | int |   |
| userImageData | varbinary | MAX  |
| userReferenceId (FK)  | bigint |   |

**TABLE 14: PHOTO**

## **4.3. Database Diagram**

![](https://image.ibb.co/iobRdy/UML.png)

_**Figure 3:**_ Database Diagram
The database diagram is required to specify the primary and foreign keys in the database tables.


## **4.4. ER Diagram**

![](https://serving.photos.photobox.com/140823784ccb6699626387cdbefda13a2cd3db210e97888e3f23d5b5120bf43c8270c045.jpg)

_**Figure 4:**_ ER Diagram of Exam Database 1

![](https://image.ibb.co/npaKsn/database2_7.png)

_**Figure 5:**_ ER Diagram of Exam Database 2

ER diagram shows the database tables in the system and the relationships between them. There are twelve tables in the system. These are activation code, admin calendar, capacity assistant, class, class department index, class type, course, course faculty department index, department, exam calendar, exam class list, exam request, except this department, faculty, same department different degree, user, user course and user type. Attributes of the tables can be seen in the diagram. The types of relationships between tables are shown in the diagram.

## **4.5. UML Class Diagram**

![](https://preview.ibb.co/c2Q1cn/UML_Diagram.png)

_**Figure 6:**_ UML CLASS Diagram

**-Login():** User can login into the system.

**-Logout():** User can logout from the system.

**-ViewAnnouncements():** User can view announcements.

**-ViewTakenCourses():** User can view courses which are taken by his or her.

**-ViewExamCalendar():** User can view her/his exam calendar.

**-ViewPersonalInformation():** User can view her/his personal information.

**-SetPersonalInformation():** User can update her/his personal information.

**-MakeAnnouncement():** User can make an announcement.

**-MakeExamRequest():** User can request for an exam.

**-ViewGivenCourses():** User can view courses which are given by his or her.

**-ViewAssignedCourses():** User can view courses which are assigned to him or her.


# **5. INTERFACE DESIGN**

In this section, forms pages that user will use in the system are given in modules and objects basically to show main functionality of pages. Design of form pages will be developed in next stages of the project.

![](https://preview.ibb.co/e8rdnn/login.jpg)

_**Figure 7:**_ Login Page

After login page, user has to enter confirmation code correct in Login Access page to access his or her home page. Confirmation code is sent to user’s GSM by system.

![](https://image.ibb.co/nzkonn/sendmsg.jpg)

_**Figure 8:**_ Login Access Page - First Part

![](https://preview.ibb.co/ceJ8nn/sendmsg2.jpg)

_**Figure 9:**_ Login Access Page - Second Part

After login into system and access to homepage, user can change his or her contact information in Contact Information Settings.

![](https://preview.ibb.co/hcmsf7/contactinfo.png)

_**Figure 10:**_ Contact Information Page

User can change his or her exam notification settings in Notification Settings. 

![](https://preview.ibb.co/ismsf7/notification.png)

_**Figure 11:**_ Notification Settings Page

User can change his or her password in Password Settings.

![](https://preview.ibb.co/kDjCf7/change_Password.png)

_**Figure 12:**_ Password Settings Page

User has to enter confirmation code correct in popup box to change his or her password.

![](https://preview.ibb.co/i4FtL7/changephoto.png)

_**Figure 13:**_ Change Photo Page 


# **6. REFERENCES**

[1] (n.d.). Retrieved March 07, 2018, from http://www.upedu.org/references/bestprac/im_bp1.htm

[2] CENG382, Çankaya University - Webonline, Murat SARAN Lecture Notes

[3] SearchWinDevelopment. (n.d). Retrieved December 22, 2017, from http://searchwindevelopment.techtarget.com/

