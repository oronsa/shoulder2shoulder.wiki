# Minimum Viable Product

### Table of Contents
* [Iteration Goals](#iteration-goals)
* [Iteration Roles](#iteration-roles)
* [Iteration Current Tasks](#iteration-current-tasks)
* [Main Stories For The Current Iteration](#main-stories-for-the-current-iteration)
 * [Sign Up](#sign-up)
 * [Sign In and Out](#sign-in-and-out)
* [Screenshots before Iteration](#screenshots-before-iteration)
* [Screenshots after Iteration](#screenshots-after-iteration)
* [Completion Points Assumptions](#completion-points-assumptions)
* [Iteration Zoom-In Class Diagram](#iteration-zoom-in-class-diagram)
* [Sprint Issues](#sprint-issues)
 * [Client Feedback](#client-feedback)
 * [Team Meeting](#team-meeting)
 * [Weekly Summary](#weekly-summary)
* [Iteration Conclusions](#iteration-conclusions)
* [Next iteration planning](#next-iteration-planning)


## Iteration Goals
This iteration's main goal will be to create a general view of the product, meaning the creation of:
* Home page
* User dashboard 
* Sign-up system (Token permissions)
* Sign-in and out
The client will be able to check the main view of the product, and give us the initial feedback.


## Iteration Roles:
* Scrum Master: Oron Sason
* Product Owner: Amir Lavi
* Development team: Shimri Peretz and Maen Abu-Gosh


## Iteration Current Tasks:
* [Open Issues](https://github.com/oronsa/shoulder2shoulder/issues)
* [![HuBoard](https://img.shields.io/badge/link-HuBoard-8674D1.svg?style=flat)](https://huboard.com/oronsa/shoulder2shoulder#/)

## Main Stories For The Current Iteration
* ###Sign Up<br>
    Creating a security Token which the only the designated users will receive to allow them signing up.<br>
    * Possible scenario<br>
     * 1. Given that Solomon is registered to the organization
     * 2. Solomon receive an e-mail from his admin with his unique Token
     * 3. Solomon enters the site to the sign-up section
     * 4. Solomon fill in the sign-up with his unique Token and his personal information
     * 5. The system match the key, upon success creates the objects necessary to maintain the Account,<br>otherwise return failure
     * 6. Solomon receive an e-mail upon success or a pop-up message upon failure with the reason 
    * Verification of the scenario
     * Creating a Mock Object which will run in the Sand-box for testing

* ###Sign In and Out<br>
    Creating a sign-in/out system<br>
    * Possible scenario<br>
     * 1. Given that Solomon is registered to the application
     * 2. Solomon enters the site to the sign-in section
     * 3. Solomon fill in his username and password
     * 4. The system match the username and password by a Map, upon success creates a view by the user permissions,<br>otherwise return a password recovery message
     * 5. Solomon choose to recover his password via his username or e-mail
     * 6. Solomon receive an email with his new random password and a link to the password recovery page
     * 7. Solomon enters the link to the password recovery page and fill his e-mail and the new password
     * 8. return to step 4
     * Note: Signing out will be done by a button "Sign Out"
    * Verification of the scenario
     * Creating a Mock Object which will run in the Sand-box for testing


## Screenshots before Iteration
[![pre-iteration-issues](https://github.com/oronsa/shoulder2shoulder/blob/master/Doc/Images/pages%20images/iterations/Iteration-1-before.jpg)](https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/pages%20images/iterations/Iteration-1-before.jpg)


## Screenshots after Iteration
> will get updated after the iteration summery


## Completion Points Assumptions:
* Project Page effort - 20 Points
* Basic Dashboard Page - 18 Points
* Sign-up system - 22 Points
**Total: 60**


## Iteration Zoom-In Class Diagram:
[[https://github.com/oronsa/shoulder2shoulder/blob/master/Doc/Images/Diagram%20photos/mpv-diagram.jpg]]


## Sprint issues<br>
* ### Client Feedback<br>
> Will take place on Monday<br>

* ### Team Meeting<br>
> Will take place on Monday, after meeting with the client<br>

* ### Weekly Summary<br>
> After the current iteration<br>


## Iteration Conclusions
> Only once iteration is finished


## Next iteration planning
####[Iteration 2 - TDD](https://github.com/oronsa/shoulder2shoulder/wiki/TDD)