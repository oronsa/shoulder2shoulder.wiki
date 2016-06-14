#Test Driven Development

### Table of Contents
* [Iteration Goals](#iteration-goals)
* [Iteration Roles](#iteration-roles)
* [Iteration Current Tasks](#iteration-current-tasks)
* [Main Stories For The Current Iteration](#main-stories-for-the-current-iteration)
 * [User Main View](#user-main-view)
 * [Admin Main View](#admin-main-view)
 * [User Reports View](#user-reports-view)
 * [Admin Options View](#admin-options-view)
* [Screenshots before Iteration](#screenshots-before-iteration)
* [Screenshots after Iteration](#screenshots-after-iteration)
* [Completion Points Assumptions](#completion-points-assumptions)
* [Sprint Issues](#sprint-issues)
 * [Testing Methods](#testing-methods)
 * [Client Feedback](#client-feedback)
 * [Team Meeting](#team-meeting)
 * [Weekly Summary](#weekly-summary)
* [Iteration Team Review](#iteration-team-review)
* [Code Review](#code-review)
* [Next iteration planning](#next-iteration-planning)

## Iteration Goals
This iteration's main goal will be to work on the admin and users module, meaning the creation of:
* User and Admin entry pages
* buttons with different views for each module
* Admin Options view (Including Token testing)
* User Reports view - The client will be able to examine part of the product, and give us feedback.


## Iteration Roles:
* Back-end team: Oron Sason and Amir Lavi
* Front-end team: Shimri Peretz and Maen Abu-Gosh


## Iteration Current Tasks:
* [Open Issues](https://github.com/oronsa/shoulder2shoulder/issues)
* [![HuBoard](https://img.shields.io/badge/link-HuBoard-8674D1.svg?style=flat)](https://huboard.com/oronsa/shoulder2shoulder#/)

## Main Stories For The Current Iteration
* ### User Main View<br>
    Creating the main page that the user will be seeing after validating the sign in<br>
     * 1. Solomon is a family representative and have successfully Logged-In
     * 2. Solomon is automatically redirected to his designated main page (User's view)
     * 3. Solomon can scroll between his options in the navigation bar

* ### Admin Main View<br>
    Creating the main page that the Admin will be seeing after validating the sign in<br>
     * 1. Solomon is a family mentor-guide and have successfully Logged-In
     * 2. Solomon is automatically redirected to his designated main page (Admin's view)
     * 3. Solomon can scroll between his options in the navigation bar

* ### User Reports View<br>
    Creating the Bills page which allow the user to fill in information regarding his expenses<br>
     * 1. Given that Solomon is a family representative and have a bill to report
     * 2. Solomon can scroll to the bills view in his navigation bar
     * 3. Solomon can fill in the information regarding his report details
     * 4. Solomon can see a summary of all of his reports with details and editing options

* ### Admin Options View<br>
    Creating the Option page for the Admin. Possible scenario: <br>
     * 1. Solomon is a family mentor-guide and wants to generate a Token for a new family in the organization
     * 2. Solomon can scroll to the options view in his navigation bar
     * 3. Solomon can type the email designated to be Signed-Up in an input box and click "Generate Token"
     * 4. An e-mail with a link was sent to the family with instructions to how Signing-Up address that receives it 


## Screenshots before Iteration
[[https://github.com/oronsa/shoulder2shoulder/blob/master/Doc/Images/Iterations/iteration-2-before.jpg]]


## Screenshots after Iteration
[[https://github.com/oronsa/shoulder2shoulder/blob/master/Doc/Images/Iterations/iteration-2-after.jpg]]


## Completion Points Assumptions:
* Redirecting Modules functionality - 20 Points
* Admin's options page - 10 points
* Admin's navigation bar - 16 points
* User's navigation bar - 16 points
* Bills report page - 16 points
* Initialize front pages controllers, services and routing - 20 points<br>
Total: 104 points


## Sprint issues<br>

* ### Testing Methods<br>
 * Server side - Printing to console by "console.log(..)" results output to NodeJS command prompt
 * Client side - Opening Goggle Chrome's developer console and applying breakpoints at desired line to view data during run time
* By the creation of mock objects by [mLab's] (https://mlab.com) we are able to simulate a real environment used by the actual users and see what happens when we retrieve their data from the database during run-time

* ### Team Meeting<br>
 * Discussed and The main pages functionality and view
 * Some issues regarding the Modules switching when a user is logging-in

* ### Weekly Summary<br>
 * We overcome our frame-work issues and succeeded in routing data back and forth between the client and the server

* ### Client Feedback
 * We updated the client over the phone regarding our progress and issues. We invited her to the next week meeting and Hopefully we would be able to show her a raw product.

## Iteration Team Review
 * Trying harder to work with full communication to allow synchronized code and efficiency 
 * Shimri and Maen work with better understanding on the client side
 * Oron and Amir better focus on the server side functionality

## Code Review
 * Oron Sason : [issue] (https://github.com/oronsa/shoulder2shoulder/issues/20)
 * Amir Lavi : [issue](https://github.com/oronsa/shoulder2shoulder/issues/23)
 * Shimri Peretz : [issue](https://github.com/oronsa/shoulder2shoulder/issues/22)
 * Maen Abu-Gosh :[issue](https://github.com/oronsa/shoulder2shoulder/issues/8)


## Next iteration planning
#### [Iteration 3 - MAF](https://github.com/oronsa/shoulder2shoulder/wiki/MAF)