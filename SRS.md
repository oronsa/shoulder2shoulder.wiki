# SRS Document - Software Requirements Specification

<hr>

## Project Information:
* Application name: #Accounting Shoulder
* Web Application
* Team:
 * Amir Lavi
 * Oron Sason
 * Shimri Peretz
 * Maein Abu Gosh

#### History Log
(Yet to be)

<hr>

## Table of Contents
* [Introduction] (#introduction) <br>
 *[The Main Goal] (#goal) <br>
 *[Scope] (#scope) <br>
 *[Glossary] (#glossary) <br>
 *[Overview] (#overview) <br>
*[Use Cases] (#useCases) <br>
 *[Actors & Stackholders] (#actorStackholder) <br>
 *[Main Use Case Diagram] (#useCaseDiagram) <br>
 *[Use Case 1] (#useCase1) <br>
 *[Use Case 2] (#useCase2) <br>
*[User Stories] (#userStories) <br>
*[Environment Requirements] (#environmentRequirements) <br>
 *[Hardware requirements] (#hardwareRequirements) <br>
 *[Software requirements] (#softwareRequirements) <br>
 *[Additional requirements] (#additionalRequirements) <br>
 *[User Interface Prototype] (#UIPrototype) <br>

## Introduction

### The Main Goal
The Application "Accounting Shoulder" will be the financial solution for the current technology being used by organization "Shoulder to Shoulder" these days.
The purpose of this product is to allow managing reports and saving information regarding the clients' financial state.

### Scope
The application will be designed for Web browsers, By DCN Client Server Model

### Glossary
(Yet to be)

### Overview
* Practical description of the application structure by Use cases and UML chart to allow better understanding of the product.
* Raising possible scenarios in the life of the project development process by discussion brainstorming meeting.
* Learning by user stories by the costumer requirements
* Describing the environment requirements regarding the tools that we're going to use in the developing process. 

### Use Cases
|   | Actor | Interests | 
|---|-------|-----------|
| 1 | Employee/Volunteer | System signup, Viewing their proteges status, Massaging and status updates |
| 2 | Family | The underprivileged families, can view/update their status, submit and view reports |

### Main Use Case Diagram
[https://github.com/oronsa/shoulder2shoulder/blob/master/Doc/DeploymentDiagram.jpg]

### Use Case 1
| Subject | Description |
|---------|-------------|
| Scenario name | Sign up |
| Main actor | Guest/Owner |
| Goal | Employees and families who wants to join the organization |
| Scope | Allowing signing up to the organization |
| Description | Users will be able to join the organization as volunteers or as an underprivileged family |
| Trigger | The users enters the sign up section |
| Prerequisite | None |
| Successful completion conditions | Upon successful submittion, form processing |
| Failure end conditions | Missing parameters |
| Major success scenario | 1. Enter sign up section <br> 
                           2. Users fill in the form with all nesseccary parametes <br> 
                           3. Click on "Submit form" buttom <br> 
                           4. Form submitted successfuly <br> 
                           5. Show status "In process" or "Your report was confirmed by your maanager" |
| Extantions and error | |

### Use Case 2
| Subject | Description |
|---------|-------------|
| Scenario name | Sign up |
| Main actor | Underprivileged families |
| Goal difference | The server will process the monthly reports and will provide different views |
| Scope | Monthly report system |
| Description | the underprivileged families will have to fill in a monthly report |
| Trigger |Filling and submitting a monthly report form |
| Prerequisite | Organization member |
| Successful completion conditions | Form sent to server |
| Failure end conditions | Missing parameters |

### User Stories



*[Environment Requirements] (#environmentRequirements]
 *[Hardware requirements] (#hardwareRequirements)
 *[Software requirements] (#softwareRequirements)
 *[Additional requirements] (#additionalRequirements)
 *[User Interface Prototype] (#UIPrototype)