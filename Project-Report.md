## TABLE OF CONTENTS

**LIST OF FIGURES**

**LIST OF TABLES**

**ABSTRACT**

**ÖZET**

1. [INTRODUCTION](#1-introduction)

1.1. [Problem Statements](#11-problem-statements)

1.2. [Solution Statements](#12-solution-statements)

2. [LITERATURE SEARCH](#2-literature-search)

2.1. [Literature Review](#21-literature-review)

3. [SOLUTIONS](#3-solutions)

3.1. [Technologies Will Be Used](#31-technologies-will-be-used)

4. [SOFTWARE REQUIREMENTS SPECIFICATION](#4-software-requirements-specification)

4.1. [Introduction](#41-introduction)

4.1.1. [Purpose](#411-purpose)

4.1.2. [Scope of Project](#412-scope-of-project)

4.1.3. [Glossary](#413-glossary)

4.1.4. [Overview of Document](#414-overview-of-document)

4.2. [Overall Description](#42-overall-description)

4.2.1. [System Environment](#421-system-environment)

4.2.2. [Functional Requirements Specification](#422-functional-requirements-specification)

4.2.2.0 [General Use Case About Login](#4220-general-use-case-about-login)

4.2.2.1. [Student Use Case](#4221-student-use-case)

4.2.2.2. [Teacher Use Case](#4222-teacher-use-case)

4.2.2.3. [Assistant Use Case](#4223-assistant-use-case)

4.2.2.4. [Department Chair Use Case](#4224-department-chair-use-case)

4.2.2.5. [Dean Use Case](#4225-dean-use-case)

4.2.2.6. [Rector Use Case](#4226-rector-use-case)

4.2.2.7. [Admin or Main User Use Case](#4227-admin-or-main-user-use-case)

4.2.3. [User Characteristics](#423-user-characteristics)

4.2.4. [Product Perspective](#424-product-perspective)

4.2.4.1. [Development Methodology](#4241-development-methodology)

4.3. [Requirement Specification](#43-requirement-specification)

4.3.1. [External Interface Requirements](#431-external-interface-requirements)
 
4.3.1.1. [User Interfaces](#4311-user-interfaces)

4.3.1.2. [Hardware Interfaces](#4312-hardware-interfaces)

4.3.1.3. [Software Interfaces](#4313-software-interfaces)

4.3.1.4. [Communications Interfaces](#4314-communications-interfaces)

4.3.2. [Functional Requirements](#432-functional-requirements)

4.3.2.1. [Student Use Case](#4321-student-use-case)

4.3.2.1.1. [Login to the System](#43211-login-to-the-system)

4.3.2.1.2. [Set the Personal Information](#43212-set-the-personal-information)

4.3.2.1.3. [View the Exam Calendar](#43213-view-the-exam-calendar)

4.3.2.1.4. [View the Taken Courses](#43214-view-the-taken-courses)

4.3.2.1.5. [View the Announcements](#43215-view-the-announcements)

4.3.2.1.6. [View the Personal Information](#43216-view-the-personal-information)

4.3.2.2. [Teacher Use Case](#4322-teacher-use-case)
		
4.3.2.2.1. [Login to the System](#43221-login-to-the-system)

4.3.2.2.2. [Set the Personal Information](#43222-set-the-personal-information)
	
4.3.2.2.3. [View the Exam Calendar](#43223-view-the-exam-calendar)	

4.3.2.2.4. [View the Given Courses](#43224-view-the-given-courses)

4.3.2.2.5. [View the Announcements](#43225-view-the-announcements)

4.3.2.2.6. [View the Personal Information](#43226-view-the-personal-information)

4.3.2.2.7. [Make an Announcement](#43227-make-an-announcement)

4.3.2.2.8. [Request for an Exam](#43228-request-for-an-exam)

4.3.2.3. [Assistant Use Case](#4323-assistant-use-case)

4.3.2.3.1. [Login to the System](#43231-login-to-the-system)

4.3.2.3.2. [Set the Personal Information](#43232-set-the-personal-information)

4.3.2.3.3. [View the Assigned Exam Calendar](#43233-view-the-exam-calendar)

4.3.2.3.4. [View the Announcements](#43234-view-the-announcements)

4.3.2.3.5. [View the Personal Information](#43235-view-the-personal-information)

4.3.2.4. [Department Chair, Dean, and Rector Use Cases](#4324-department-chair,-dean,-and-rector-use-cases)

4.3.2.4.1. [Login to the System](#43241-login-to-the-system)

4.3.2.4.2. [Set the Personal Information](#43242-set-the-personal-information)

4.3.2.4.3. [View the Exam Calendar Specifically](#43243-view-the-exam-calendar-specifically)

4.3.2.4.4. [View the Announcements](#43244-view-the-announcements)

4.3.2.4.5. [View the Personal Information](#43245-view-the-personal-information)

4.3.2.5. [Main User Use Case](#4325-main-user-use-case)

4.3.2.5.1. [Login to the System](#43251-login-to-the-system)

4.3.2.5.2. [Set the Personal Information](#43252-set-the-personal-information)

4.3.2.5.3. [View the Whole Exam Calendar](#43253-view-the-whole-exam-calendar)

4.3.2.5.4. [View the Announcements](#43254-view-the-announcements)

4.3.2.5.5. [View the Personal Information](#43255-view-the-personal-information)

4.3.2.5.6. [Give Authorizations to Any User](#43256-give-authorizations-to-any-user)

4.3.2.5.7. [Start the Exam Proctor and Class Assignment System](#43257-start-the-exam-proctor-and-class-assignment-system)

4.3.3. [Non-functional Requirements](#33-non-functional-requirements)

5. [SOFTWARE DESIGN DESCRIPTION](#5-software-design-description)

5.1. [Introduction](#51-introduction)

5.1.1. [Purpose](#511-purpose)

5.1.2. [Scope of Project](#512-scope-of-project)

5.1.3. [Glossary](#513-glossary)

5.1.4. [Overview of Document](#514-overview-of-document)

5.1.5. [Motivation](#515-motivation)

5.2. [Deployment Diagram](2#-deployment-diagram)

5.2.1. [Client](#521-client)

5.2.2. [Server](#522-server)

5.2.3. [MsSQL](#523-mssql)

5.2.4. [ASP.NET](#524-Asp.net)

5.2.5. [C#](#525-c#)

5.2.6. [HTML CSS JS](#526-html-css-js)

5.3. [System Architecture](#53-system-architecture)

5.3.1. [Architectural Design](#531-architectural-design)

5.3.1.1. [User](#5311-user)

5.3.1.2. [Student](#5312-student)

5.3.1.3. [Teacher](#5313-teacher)

5.4. [Database Design](#54-database-design)

5.4.1. [Tables](#541-tables)

5.4.2. [Database Diagram](#542-database-diagram)

5.4.3. [ER Diagram](#543-er-diagram)

5.4.4. [UML Class Diagram](#544-uml-class-diagram)

5.5. [Interface Design](#55-interface-design)

6. [CONCLUSION](#6-conclusion)

7. [ACKNOWLEDGEMENT](#7-acknowledgement)

8. [REFERENCES](#8-references)


**Abstract**

The key problem of all schools and universities is scheduling of classes and exams. Many lecturers face problems when they try to arrange their exam schedule. Also, students may have overlaps in exam dates or exam time. With this project; we aim to develop a system which can distribute exams performed at an educational organization to the classes by arranging suitable proctors. Preventing overlaps and conflicts between any exam dates, classrooms and proctors of the exam is the main goal of this project. The system does not provide manual intervention so that overlaps and conflicts will not occur.

_**Keywords**_

Exam, School, Proctor, Exam Assignment, Class Assignment, Proctor Assignment, School System, University

**Özet**

Okullarda ve üniversitelerde, sınıfları ve sınavları programlamak başlıca problemlerden biridir. Pekçok öğretmen sınav programlarını ayarlamaya çalışırken problemlerle karşılaşıyor. Aynı zamanda öğrenciler sınav tarihleri ve sınav zamanlarının çakışmasıyla karşılaşabilirler. Bu proje ile biz eğitim kurumlarında sınavları sınıflara uygun öğretmenlere göre dağıtan bir sistem geliştirmeyi amaçladık.Bu projenin asıl amacı sınav günlerindeki, sınav yerlerindeki ve sınava atanan gözetmenler arasındaki çakışmayı önlemektir. Bu sistem manüel bir müdahele gerektirmediği için çakışmalar meydana gelmeyecektir.

_**Anahtar Kelimeler**_

Sınav, Okul, Sınav Gözetmeni, Sınav Dağıtımı, Sınıf Dağıtımı, Gözetmen Dağıtımı, Okul Sistemi, Üniversite 

# **1. INTRODUCTION**

Nowadays, a procedure of distributing exams and proctors by time or class is done manually. However, this method takes more time than needed and it can cause conflicts in terms of exam dates and classes. People who organize the exam dates and time need to make the exam calendar again and it causes waste of time. Also, students, especially double-major students, face with the conflicts of exam places and time. There are several web applications to solve this problem but they are still not enough to handle all conflicts. This leads to making chaos in exam weeks so it decreases motivation of students and proctors.

 ## **1.1. Problem Statements**

There are few systems which can make basic exam tables but they do not let lecturers choose the exam day, start time and assistant. In addition, existing systems do not make enough interaction with lecturers and have not system security. Also, even students get the exam calendar; there can occur some changes like exam place or time. This situation negatively affects the productivity of lecturers and students.

## **1.2. Solution Statements**

As a solution to problems that we mentioned, Exam Proctor and Class Assignment System aim to make people show less effort but much more productivity. The system interacts with lecturers who request an exam and have high-security such as in every important step, the system asks for a confirmation code.

