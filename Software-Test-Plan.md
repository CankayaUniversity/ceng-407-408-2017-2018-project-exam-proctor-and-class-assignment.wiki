## TABLE OF CONTENTS

1. [INTRODUCTION](#1-introduction)

1.1. [Version Control](#11-version-control)

1.2. [Overview](#12-overview)

1.3. [Scope](#13-scope)

1.4. [Terminology](#14-terminology)

2. [FEATURES TO BE TESTED](#2-features-to-be-tested)

2.1. [Graphical User Interface](#21-graphical-user-interface)

3. [ITEM PASS/FAIL CRITERIA](#3-item-pass/fail-criteria)

3.1. [Exit Criteria](#31-exit-criteria)

3.2. [Suspension Criteria](#32-suspension-criteria)

3.3. [Resumption Criteria](#33-resumption-criteria)

4. [RISKS](#4-risks)

5. [TEST APPROACH](#5-test-approach)

6. [REFERENCES](#6-references)

7. [TEST DESIGN SPECIFICATION](#7-test-design-specification)

7.1. [Graphical User Interface](#71-graphical-user-interface)

7.1.1. [Subfeatures to be tested for all user types](#711-subfeatures-to-be-tested-for-all-user-types)

7.1.2. [Subfeatures to be tested for teachers department chair and dean](#712-subfeatures-to-be-tested-for-teachers-department-chair-and-dean)

7.1.3. [Subfeatures to be tested for admin](#713-subfeatures-to-be-tested-for-admin)

8. [TEST CASES](#8-test-cases)

9. [DETAILED TEST CASES](#9-detailed-test-cases)

10. [TEST RESULTS](#10)

10.1. [Individual Test Result](#101-individual-test-result)

10.2. [Summary Of Test Results](#102-summary-of-test-results)

# **1. INTRODUCTION**
 ## **1.1. Version Control**
| Version No | Description of Changes | Date |
| --- | --- | --- |
| 1.0 | First Version | March,10 2018 |

## **1.2. Overview**
 Exam Proctor and Class Assignment System’s users such as student, lecturers, assistants, department chair, dean and admin’s use cases which had been detected in SRS will be tested.

## **1.3. Overview**
 This document contains the test plan of use cases, test design specifications and test cases.
 
## **1.4. Terminology**
| Acronym | Definition |
| --- | --- |
| GUI | Graphical User Interface |

# **2. FEATURES TO BE TESTED**
This section contains a list and brief explanations of all main features to be tested.  At the end of this document, there will be a Test Design Specification added for each main feature.

## **2.1. Graphical User Interface**
In GUI part of the project, users will view same type of pages with different authorization by their user type. Test of functions of GUI components which are used in the project like textboxes, buttons, dropdown lists and etc. are included in GUI part.

# **3. ITEM PASS/FAIL CRITERIA**
 ## **3.1. Exit Criteria**
* 100% of the test cases are executed
* 98% of the test cases passed
* All high and medium priority test cases passed

## **3.2. Suspension Criteria**
* Encountering a defect that causes inability to continue any further testing.

## **3.3. Resumption Criteria**
* When a resolution is implemented and the test can become available to proceed.

# **4. RISKS**
| Risks | Probability | Impact | Mitigation Plan |
| --- | --- | --- | --- |
| SCHEDULE: If phases of project will take more time or be late than planned, the testing will be delayed | High | High | Beforehand, team members are able to control to task and communicate with each other. 
| DEFECTS: Defects can be found at the end of each iteration.(life cycle of project) | Medium | Low | Due to our development methodology, expected defects can be handled as we planned |
| SCOPE: Scope is defined in our documentation | Medium | Medium | For review all over the project duration makes an ordered list. |
| Delayed Test Depending on New Issues | Medium | Medium | If new defects are discovered, the defect management procedure is in place to provide a resolution |

# **5. TEST APPROACH**
Iterative development methodology is used in the system so at the end of each iteration, the requirements which are analyzed will be delivered to team members and will be tested. We get iterations of software product so tests for scheduled functionality will be composed.

# **6. REFERENCES**
**[1]** Exam Proctor and Class Assignment System SRS, Available:” https://github.com/CankayaUniversity/ceng-407-408-project-exam-proctor-and-class-assignment/wiki/Software-Requirements-Specification(SRS)”

**[2]** Exam Proctor and Class Assignment System SDD, Available:” https://github.com/CankayaUniversity/ceng-407-408-project-exam-proctor-and-class-assignment/wiki/Software-Design-Document-(SDD)”

# **7. TEST DESIGN SPECIFICATION**
## **7.1. Graphical User Interface**
### **7.1.1. Subfeatures to be tested for all user types**
#### **7.1.1.1. Login Button(GUI.LOGIN_BTN)**
After filling the T.C. ID and password boxes users enter the system and directed to Login Access Page with selecting Login Button.

#### **7.1.1.2. Day Button(GUI.DAY_BTN)**
When users select the “DAY” button, which is on the top of calendar, calendar is viewed as day by day in homepage.

#### **7.1.1.3. Week Button(GUI.WEEK_BTN)**
When users select the “WEEK” button, which is on the top of calendar, calendar is viewed as week by week in homepage.

#### **7.1.1.4. Month Button(GUI.MONTH_BTN)**
When users select the “MONTH” button, which is on the top of calendar, calendar is viewed as month by month in Homepage.

#### **7.1.1.5. Export PDF Button(GUI.PDF_BTN)**
Users can select “PDF” button to export his or her exam calendar into PDF.

#### **7.1.1.6. Export EXCEL Button(GUI.EXCEL_BTN)**
Users can select “EXCEL” button to export his or her exam calendar into EXCEL.


#### **7.1.1.7. My Profile Save Button (GUI.CISAVE_BTN)**
When users select the “SAVE” button, the changes about contacting which is made with checkboxes, textboxes in My Profile Page can be saved.

#### **7.1.1.8. Notification Settings Save Button(GUI.NSSAVE_BTN)**
When users select the “SAVE” button, the changes about getting notification which is made with radio buttons, dropdown lists and checkboxes in Notification Settings Page can be saved.

#### **7.1.1.9. Password Settings Control Button(GUI.PCONTROL_BTN)**
When users change his/her password, “Control Information” is used for checking if new password is written true for two times in Password Settings Page.

#### **7.1.1.10. Password Settings Popup Okay Button(GUI.PSOK_BTN)**
When users want to save their new password, they have to write activation code true. After selecting Control Information button, a popup comes out. When users write to activation code they can click to “Okay” button to save activation code.

#### **7.1.1.11. Password Settings Popup Cancel Button(GUI.PSCANCEL_BTN)**
When users want to save their new password, they have to write activation code true. After selecting Control Information button, a popup comes out. When users write to activation code they can click to “Cancel” button to cancel to save changes.

#### **7.1.1.12. Password Settings Save Button(GUI.PSAVE_BTN)**
After users complete Control Information and Popup checking, they can save their new password by selecting “SAVE” button in Password Settings Page.

#### **7.1.1.13. Change Photo Choose File Button(GUI.PHCHOOSE_BTN)**
Users can select “Choose File” button to upload a new photo of them if photo’s format is JPG, PNG, GIF OR BMP in Change Photo pages.

#### **7.1.1.14. Change Photo Upload Button(GUI.PHUPLOAD_BTN)**
Users can select “Upload” button to save their new photo in Change Photo pages.

### **7.1.2. Subfeatures to be tested for teachers department chair and dean**
#### **7.1.2.1. Request an Exam Button(GUI.REQEXAM_BTN)**
Teachers, department chair and dean (if department chair and dean also give lecture/lecturers) can make an exam request depending on their choices (starting, duration, assistant, class type and etc.) by selecting “Request Exam” button.

#### **7.1.2.2. Sort Exams(GUI.SORT_BTN)**
Teachers, department chair and dean can sort the exams (by course code, course name, date of exam etc.) by selecting “Sort Exams” button.

### **7.1.3. Subfeatures to be tested for admin**
#### **7.1.3.1. Start System Button(GUI.STARTSYS_BTN)**
Admin or main user can start the system by selecting “Start System” button.

#### **7.1.3.2. Create Exam Calendar Button(GUI.CREEX _BTN)**
Admin can make an exam calendar (by teachers’ chosen properties) for all users by selecting “Create Exam Calendar” button.

#### **7.1.3.3. Save Department Button (GUI.SDEP_BTN)**
Admin can add new department to the university by “Save Department Button” button.

#### **7.1.3.4. Save  Faculty Button (GUI.SFAC_BTN)**
Admin can add new faculty to the university by “Save  Faculty Button” button.

#### **7.1.3.5. Save  Class Button (GUI.SCLASS_BTN)**
Admin can add new class to the university by “Save  Class Button” button.


# **8. TEST CASES**
![](https://image.ibb.co/iH9eYS/2.jpg)

![](https://image.ibb.co/g8CYtS/4.jpg)
![](https://preview.ibb.co/kntOtS/5.jpg)
![](https://image.ibb.co/nr757n/6.jpg)
![](https://preview.ibb.co/b0ydSn/7.jpg)
![](https://preview.ibb.co/mziZ07/8.jpg)
![](https://preview.ibb.co/nMNu07/9.jpg)
![](https://image.ibb.co/dngjdy/reqexam.jpg)

![](https://preview.ibb.co/jNeUYS/12.jpg)

![](https://preview.ibb.co/mBDZ07/13.jpg)

![](https://image.ibb.co/mG8JQo/sdep.jpg)

![](https://image.ibb.co/nwLMd8/sfac.jpg)

![](https://image.ibb.co/i459WT/sclass.jpg)

# **9. DETAILED TEST CASES**
## **9.1. GUI.LOGIN_BTN**
![](https://image.ibb.co/j5gySn/14.jpg)

## **9.2. GUI.DAY_BTN**
![](https://preview.ibb.co/mtxoSn/18.jpg)

## **9.3. GUI.WEEK_BTN**
![](https://preview.ibb.co/k6xNnn/19.jpg)

## **9.4. GUI.MONTH_BTN**
![](https://preview.ibb.co/iOdHL7/20.jpg)

## **9.5. GUI.PDF_BTN**
![](https://preview.ibb.co/k62zYS/21.jpg)

## **9.6. GUI.EXCEL_BTN**
![](https://preview.ibb.co/nj6F7n/22.jpg)

## **9.7. GUI.CISAVE_BTN**
![](https://image.ibb.co/h469dy/c_save.jpg)

## **9.8. GUI.NSSAVE_BTN**
![](https://preview.ibb.co/iR7cL7/28.jpg)

## **9.9. GUI.PCONTROL_BTN**
![](https://preview.ibb.co/gdzeYS/29.jpg)

## **9.10. GUI.PSOK_BTN**
![](https://preview.ibb.co/gSNcL7/30.jpg)

## **9.11. GUI.PSCANCEL_BTN**
![](https://preview.ibb.co/cGp2nn/31.jpg)

## **9.12. GUI.PSAVE_BTN**
![](https://preview.ibb.co/fr0gf7/32.jpg)

## **9.13. GUI.PHCHOOSE_BTN**
![](https://preview.ibb.co/huXitS/33.jpg)

## **9.14. GUI.PHUPLOAD_BTN**
![](https://preview.ibb.co/g23Z07/34.jpg)

## **9.15. GUI.REQEXAM_BTN**
![](https://preview.ibb.co/crkD5d/reqexam.jpg)

## **9.16. GUI.SORT_BTN**
![](https://preview.ibb.co/gWX57n/38.jpg)

## **9.17. GUI.STARTSYS_BTN**
![](https://preview.ibb.co/eNuJSn/39.jpg)

## **9.18. GUI.CREEX _BTN**
![](https://image.ibb.co/ePJBrJ/creex.jpg)

## **9.19. GUI.SDEP _BTN**
![](https://preview.ibb.co/jOm0Jy/dep.jpg)

## **9.20. GUI.SFAC _BTN**
![](https://image.ibb.co/cVxUBJ/fac.jpg)

## **9.21. GUI.SCLASS _BTN**
![](https://preview.ibb.co/bQ9brJ/class.jpg)



# 10. **TEST RESULTS**




## 10.1. **INDIVIDUAL TEST RESULT**

![](https://image.ibb.co/hgJXJ8/1general.jpg)
![](https://image.ibb.co/m27gBT/2general.jpg)
![](https://image.ibb.co/dTdA5o/3general.jpg)

## 10.2. **SUMMARY OF TEST RESULTS**

![](https://image.ibb.co/fE2yrT/recent.jpg)