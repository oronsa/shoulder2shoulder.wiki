# User Manual
## Table of Content
- [Getting Started](#getting-started)
- [Sign-Up Process](#sign-up-process)
- [Log-In Process](#log-in-process)
 - [Forgot Password](#forgot-password)
   - [Stage One](#stage-one)
    - [Stage Tow](#stage-tow)
- [Using User Dashboard](#using-user-dashboard)
 - [Admin Home](#admin-home)
 - [User Home](#user-home)
- [Admin Options](#admin-options)
 - [Special Functionallity For Super Admin](#special-functionallity-for-super-admin)
- [User Options](#user-option)
 - [Add report](#add-report)
 - [View Reports](#view-reports)
 - [Add bill](#add-bill)
 - [View Bills](#view-bills)
- [Edit Details](#edit-details)
10. [How to Use](#how-to-use)
11. [Troubleshooting](#troubleshooting)
12. [FAQ: General](#faq-general)
13. [FAQ: Operational](#faq-operational)

## Getting Started<br>
Accounting Shoulder is a Web Based system aimed to assist underprivileged families improve their finance status,
within the website you will find a variety of options that will make sure of that.
Some of the features are: Messaging system, requesting finance reports with different views and time ranges, reporting daily expenses, and in the background allowing admins to monitor their proteges, which will increase the transparency.
 
### Sign-Up Process<br>
Each user will receive a security Token from an admin (with Super permissions) which will act as a security key,<br>to assure users control.
All the personal data will be filled in the sign up form.

[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/signUp.png]]


### Log-In Process
By a user name and a password, as well as "Forgot password" mechanism 
<br>

[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/signIn.png]]


##Forgot Password
After validation with the DB about the email address, after that message been sent to user with temporary token
that in stage 2 of recovery is required to continue with the process<br>

##Stage One

[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/recovery1.png]]<br>

##Stage Tow

[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/recovery2.png]]<br>

### Using User Dashboard
A navigation bar with buttons which will navigate the users through options of the application<br>
Different users will get different views of the website 

##Admin Home<br>
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/adminHome.png]]

##User Home<br>
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/userHome.png]]

##Admin Options
Admin that is not a "super admin" can only see the families that he leads them,
he also can see their monthly balance or any other mounth in range of year forward and year backwards (like a user).
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/userViewForAdmin.png]]

##Special Functionallity For Super Admin
Users that has super admin permission can do more actions, like removing user from system or send key<br>
to new user end even  connect between guide and family, the last important addition that the super admin has is the ability to see details about **all** the family in the organization<br>

[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/superAdminOption.png]]

###User Options
Regular user can see his monthly balance in his home page and either able to  see  other months.<br>
Additional functionality for user is add bills for his expenses and also  filling reports about his revenues.<br>
The summaries of accounts and reports can be seen as mentioned above on the home page or specific pages for more detailed and additional information about bills and reports by dates 

##Add report:
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/monthlyReport.png]]

##View Reports:
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/reportsView.png]]

##Add bill:
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/addBills.png]]

##Viwe bills:
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/viewBills.png]]

###Edit Details
All the users be able to edit their details, the edit need to pass the same validation like in sign-up form but here <br>
user can decide which detail he want  change, the ability to change email and password require to pass full validation about the old details and the new.
[[https://raw.githubusercontent.com/oronsa/shoulder2shoulder/master/Doc/Images/user%20menual%20photos/editProfilePage.png]]  

### Contacting Team Leader
in any case of problem or bugs, our team is always at your service at software.a.team@gmail.com<br>
You can also find our contact information in the website.


### Security 
The website manage separate page access control by server side sessions which will redirect the users to their next state by their role and show locally the appropriate navigation bar 

## How to Use
The product will suitable for all devices, which will run as a web application with a URL.<br>[Accounting Shoulder] (http://accountingshoulder.azurewebsites.net/)

## FAQ: General
1. What do I need to do in order to use the website?<br>
Nothing, the website is ready to use without any add-ons from any websites browser

2. How do I Sign Up?<br>
Find the label "Sign Up" in the navigation bar, just make sure that you received your Token in advanced

3. How do I get my Token?<br>
Ask for your Token from your administrator in the organization

4. How do I retrieve my password?
In the Log-In page you will be able to press the link "Forgot Password?" and follow the instructions to do so
(mention above)

## FAQ: Operational
Yet to come