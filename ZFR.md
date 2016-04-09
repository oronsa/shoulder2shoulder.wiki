#ZFR - Zero Feature Release

## Table of Contents
- [Introduction Document Goals] (#introduction-document-goals)<br>
- [Prototype] (#prototype)<br>
- [User Stories And Evaluations] (#user-stories-and-evaluations)<br>
 - [Introduction] (#introduction)<br>
 - [Analysis monthly report of the finance status] (#analysis-monthly-report-of-the-finance-status)<br>
 - [Send a message between the users] (#send-a-message-between-the-users)<br>
 - [Security system] (#security-system)<br>
 - [Monitoring the users activity] (#monitoring-the-users-activity)<br>
 - [Requirement to use the organization existing data-base] (#requirement-to-use-the-organization-existing-data-base)<br>
- [Sub Contracting Assignments] (#sub-contracting-assignments)<br>
- [Iteration ONE] (#iteration-one)<br>

## Introduction Document Goals

This document will describe the first iteration of the milestones, in the developing of the Accounting Shoulder product.<br>

##Prototype - Under construction, visit our [live application](http://accountingshoulder.azurewebsites.net/)<br>

##User Stories And Evaluations<br>

* ####Introduction<br>
  All time assessments below will relay on the fact that we're a team of 4 members,<br>who have to combine learning new features among implementing them into a raw product.<br>View our [Class Diagram] (https://github.com/oronsa/shoulder2shoulder/blob/master/Doc/Images/Diagram%20photos/class-diagram-SDS.jpg)<br>

* ####Analysis monthly report of the finance status<br>
     As a family member I wish to receive a monthly report that will help me in the<br>future to manage my account better<br>
  * Effort Evaluation-<br>
    Processing The users financial objects and creating a general report,<br>working on 3 classes with the required functionality. Our assessment is 7 hours.<br>
    
* ####Inserting daily transactions and processing reports<br>
     As a family member I wish to insert transactions I made on a daily basis, and receiving<br>different views over my financial status<br>
  * Effort Evaluation-<br>
    Forms system - creating and extracting data from forms which will be pulled/pushed to the data-base<br>
    View system - a system that will represent data in lists/graphs by the users choice<br>
    Our assessment is 7 to 10 hours.<br>
    
* ####Send a message between the users<br>
     As a user in the system I would like to have the possibility to communicate<br>with others in the application<br>
  * Effort Evaluation-<br>
    Implementing messaging system which will allow the users to communicate. Our assessment is 5 hours.<br>

* ####Security system<br>
    All the personal information will be protected by a Login system<br>
  * Effort Evaluation-<br>
    Creating a security Token which the only the designated users will receive to allow them signing up.<br>
    As well as Log-in and out system to allow access control by privileges. Our assessment is 6 hours.<br>

* ####Monitoring the users activity<br>
    As an employee of organization I would like to have the possibility to watch<br>and monitor the finance status of the   families in my responsibility<br> 
  * Effort Evaluation-<br>
    Allowing a specific view to users with privileges over the financial status of the families.<br>
    As sub-object of the Security system with some additional functionality. Our assessment is 4 hours.<br>

* ####Requirement to use the organization existing data-base<br>
    We will use the existing data-base the organization owns, to allow the consistency of prior data <br>
    Kakadu [[http://www.kakadotech.co.il/]]
    * Effort Evaluation-<br>
    We are still waiting for further information from the client regarding the implementation of the environment.<br>

### Iteration ONE - [MVP page] (https://github.com/oronsa/shoulder2shoulder/wiki/MVP)