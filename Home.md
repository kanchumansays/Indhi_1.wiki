 

FRS DOC NUMBER	: DHI_FRS_INDHI_001_V2.0.
TITLE			: Functional Requirement Specification for Indhi Platform    	
LAST UPDATED	:  07 June 2022


DOCUMENT CONTROL
 
DRF
DHI_FRS_INDHI_001_V2.0.
Creation Date
26 March 2020
Author
Nikhil Karmokar
Complexity
High
Document Status
Draft



REVISION HISTORY
 
Version #
Date Modified
Modified By
Brief Description of Change
2.0
26-March-2020
Nikhil Karmokar
Created FRS document for Indhi Platform
 
 
 
 

 
 
FS APPROVAL
 
Action
Name
Signature
Date
Approved
 
 
 
Approved
 
 
 




TABLE OF CONTENTS:
 
INTRODUCTION										 3
Purpose of the document 								 3
Scope of the document								 3
Background										 3
References										 3
Acronyms and Definitions								 3
Assumptions and Constraints								 3

FEATURES & PROCESS FLOW
General
Registration
Process Flow
Page Elements


Login
Process Flow
Page Elements






















PURPOSE
The purpose of this document is to provide functional requirements for the development and deployment of indhi as a platform that allows its users to control, command and manage their IoT devices securely and effectively.

This document once approved by the appropriate authorities as mentioned in the section “Document Control” forms the basis of Technical specification and the development work by the Development team.

SCOPE
This Functional and Technical Requirements Document outlines the functional, performance, security and other system requirements identified by the Dhi Technologies Pvt Ltd as the
proposed information system solution for the indhi platform.

The scope of this work includes the beta stage development of the web-based platform, based on information and feedback gathered during the UX Study. References to future development considerations are included in this proposal for information purposes only.
BACKGROUND
[Describe the organization and its overall responsibilities.  Describe who is producing the document and why.]
REFERENCES
[List references and controlling documents, including meeting summaries, white papers, other deliverables, etc.]

ACRONYMS AND DEFINITIONS


Acronym
 Definition
Angular
Front-end Development Javascript Framework
API
Application Programming Interface, a set of protocols or standards for communicating with web-based applications
Community
Dhi Technologies Member Communities
CSS3
Cascading Style Sheets; language used to describe the presentation of a document written in markup language, e.g., HTML
Package manager
Tool for Angular, Express, NodeJs development
Git version control
Free and open-source version control system
HTML 5
HyperText Markup Language; the fifth and current version of the HTML standard
ISP
Internet Service Provider
JavaScript
Programming language used extensively in website development
JSON format
Data-interchange format
MySQL
Open-source database management system (RDBMS)

DOCUMENT CONTROL
 

DRF

DHI_FRS_INDHI_001_V2.0.

Creation Date

26 March 2020

Author

Nikhil Karmokar

Complexity

High

Document Status

Draft
MongoDB
Open-source database management system (NoSQL)
RESTful API
An API that uses a standard set of HTTP requests



ASSUMPTIONS AND CONSTRAINTS
[Provide a list of contractual or task level assumptions and/or constraints that are preconditions to preparation of the FRD.  Assumptions are future situations beyond the control of the project, whose outcomes influence the success of a project.]
A. Assumptions
Examples of assumptions include: availability of a technical platform, legal changes and policy decisions.
 
Section/ Requirement ID
Requirement Definition
ASSUM-1
Servers is always active
ASSUM-2
DNS is pointing to the right IP Address
ASSUM-1.2
DNS is pointing to a LB for scalability

 
B. Constraints
<Constraints are boundary conditions on how the system must be designed and constructed.  Examples include legal requirements, technical standards, and strategic decisions.
Constraints exist because of real business conditions.  For example, a delivery date is a constraint only if there are real business consequences that will happen as a result of not meeting the date.  If failing to have the subject application operational by the specified date places the organization in legal default, the date is a constraint.
Preferences are arbitrary.  For example, a date chosen arbitrarily is a preference.  Preferences, if included in the FRD, should be noted as such.>
 
Section/ Requirement ID
Requirement Definition
CONS-1
The system shall [parent requirement group 1].
CONS -1
The system shall [child/parent requirement].
CONS -1.1.1
The system shall [child requirement].
CONS -1.2
The system shall [child requirement].








FEATURES & PROCESS FLOW

General

Entry Points

Dhi Technologies Website
Indhi Website
Email Promotion
SMS Promotion
Social Media Promotion
Indhi User Generated Link (24 hour)
QR Code Scan via Print Media
Search Engines
Direct URL Typing
Blog Link
Android Mobile Application

PAGE ELEMENTS

Functional Requirement ID
Function Name
Requirement Description
FREQ-1
Branding
Indhi logo should be clearly visible 
Dhi Technologies logo should be clearly visible
Trademarks (if any) should be placed at the appropriate areas
Footer should contain Terms and Conditions, Privacy Policy and Disclaimer
Footer should contain Dhi technologies logo
FREQ-1.1
Icons & Imagery
 All images and icons to be consistent with brand colors
FREQ-1.2
Typography
Montserrtat and Lato fonts to be used
Use fonts as icons wherever applicable
Use Poppins as a font for H1 tags when required
FREQ-1.3
Messages
All messages should be properly visible
Messages will follow the capitalization syntax
Success messages should have a green background
Error Messages should have a red background
On Submit, user will be shown a loading message instead of the submit button




Types Of Users -
In a corporate account there are four types of users and depending on that, they have access to the features and limitations for them.

Payment Gateway


Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the Indhi Platform
User selects Monthly subscription
User is redirected to the PayU Payment page
User can select one of the available payment modes from the below list:
Wallet, UPI, Net banking, Debit card and Credit card
User clicks on one of the payment modes
User is asked to enter his/her payment details 
User clicks on Submit button
User will see the below message 
       “ Payment has been made successfully”



Registration Process

Potential User Flow 
User lands on the Welcome page where he/she selects the Corporate Account option and then he/she will be directed to the Registration page.
On the Registration page, the user is asked to add his/her First Name, Last Name, Email Address, and 10-digit phone number.
Once submitted, the user is asked for the OTP sent to their mobile number.
Once the mobile number is verified, the user is asked to add his/her Type of Company, Company Name, CIN Number, GST Number, and  Domain Name
Once submitted, the user is asked to add a TXT file.
Once verified, the User is redirected to Dashboard.
Corporate accounts can be only made through the Indhi Webapp on a desktop/laptop.
Scenario 1: User has already registered with the same email and mobile number
User submits the registration form
Message shown to the user states - 
“You have already registered on Indhi. Please click here to Login.
User clicks on Login link.
User is redirected to the Login page.
User is asked to enter the Mobile number.
User is asked to enter the OTP sent to your registered phone number 
Once the mobile number is verified
User is redirected to Dashboard.
Scenario 2: 
User has already registered with the same mobile number but a different email address


User submits the registration form
Message shown to the user states - 
“You have already registered on Indhi. Please click here to log in.
If the user clicks on the login link, he/she is redirected to the login page 
Once the user has logged in, they are asked to select any registered account from Dashboard.

Scenario 2: 
User has already registered with the same mobile number but a different email address (which is not registered with Indhi earlier)


User submits the registration form
Message shown to the user
“You have successfully registered on Indhi. Please click here to login”
User clicks on Login link.
User is redirected to login page
Once the user has logged in, he/ she is redirected to the dashboard.
User can see all the accounts associated with the same mobile number he/she has logged in.
Scenario 3: User has already registered but has been black-listed or account is blocked
User submits the registration form
Message shown to the user states - 
“You have already registered on Indhi but your account has been deactivated. To activate your account, please email us at support@indhi.io”
Scenario 4: User has already registered with the same email address but a different mobile number
User submits the registration form
Message shown to the user states - 
“This email address is already registered with some other mobile number. Please enter another email address with this mobile number to register”
If the user clicks on the register link, he/she is redirected to the Registration page 
Once the user is registered successfully, he will be redirected to Dashboard.






PAGE ELEMENTS


Functional Requirement ID
Function Name
Requirement Description
FREQ-1
Registration
 
User should be able to add his details including
First Name
Last Name
Email Address
Phone Number
Company Type
Company name
CIN Number
GST Number
Domain Name
TXT file


FREQ-1.1
Validation
First Name cannot be empty
First Name should have at least 2 characters
First Name should have max 16 characters
First Name should be letters only
Last Name cannot be empty
Last Name should have at least 2 characters
Last Name should have max 16 characters
Last Name should be letters only
Email should not be empty
Email should be of the format abc@abc.ab
Email domain extension cannot exceed 6 characters
Phone Number cannot be empty
Phone number can only contain numbers
Phone Number needs to be at least 10 digits
Company Type cannot be empty
Company Type should be selected from dropdown list
Company Name cannot be empty
Company Name should have at least 2 characters
CIN number cannot be empty
CIN number can only  contain 21 alphanumerics characters
GST number cannot be empty
GST number can only  contain 15 alphanumerics characters
Domain name cannot be empty
Domain name should contain text only
Domain format should be  CompanyName.DomainName
TXT file cannot be empty
TXT file Extension must be .txt only



FREQ-1.2
Pre-populated
User has the option to change the Country code
FREQ-1.3
Submission
Submit button should not be active until all the fields are filled and validated
On submit, the user is redirected to the OTP screen
FREQ-1.4
Messages
All messages should be properly visible
Messages will follow the capitalization syntax
Success messages should have a green background
Error Messages should have a red background
On Submit, user will be shown a loading message instead of the submit button
FREQ-1.5
Verification
User email address or mobile number should exist as verified by the API
 



Login Process

Entry Points

Dhi Technologies Website
Indhi Website
Email Promotion
Search Engines
Direct URL Typing
Blog Link
Android Mobile Application

Potential User Flow 
User lands on the login page
On the Login page, the user is asked to add his/her 10 digit Phone Number.
 Once submitted, the user is asked for the OTP sent to their mobile number. 
If OTP is not received on the 2nd attempt, User is asked to enter the password on the 3rd attempt.
Once verified, the user is redirected to the Dashboard
Scenario 1: User has not registered with the mobile number
User is asked to Sign In to the platform
User fills up the registration form
User is redirected to the login screen after registration is complete
Scenario 2: User has already registered but has been black-listed or account is blocked
User submits the login form
Message shown to the user states - 
“Your account has been deactivated. To activate your account, please email us at support@indhi.io”




PAGE ELEMENTS

Functional Requirement ID
Function Name
Requirement Description
FREQ-1
Login
 
User should be able to add his/her 10 digit mobile number
FREQ-1.1
Validation
Email should not be empty
Email should be of the format abc@abc.ab
Email domain extension cannot exceed 6 characters
Country code cannot be empty
Country code list should be pre-populated
Phone Number cannot be empty
Phone number can only contain numbers
Phone Number needs to be at least 10 digits
Password cannot be empty
Password should contain 8-16 characters
FREQ-1.2
Submission
Submit button should not be active until all the fields are filled and validated
On submit, the user is redirected to the Dashboard on successful verification
FREQ-1.3
Messages
All messages should be properly visible
Messages will follow the capitalization syntax
Success messages should have a green background
Error Messages should have a red background
On Submit, user will be shown a loading message instead of the submit button
FREQ-1.4
Verification
User’s email address should exist
User’s email address should be verified by the API
User’s password should be verified by the API
User’s account should be active



Dashboard

Entry Points

Indhi Dashboard
Android Mobile Application
Website

Potential User Flow
User lands on the dashboard
Dashboard has following Menu : 
Top Bar : Notification, Search option and hamburger. 
Body : Favourite devices (if any) and Add button to add more favourite  devices
Bottom Bar : Home, Groups, Devices, Reports and Accounts.





Home

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on Home option
User is redirected to the Home page directly.
Scenario1 : User clicks on Home/Dashboard icon 
User lands on the dashboard
User browse on different  pages 
User is wants to go the  Home page anytime directly
User clicks on Home icon
User is redirected to the Home page.
Add Device

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on Device icon
User is redirected to the Device page where he/she will get a list of already added devices (If any) with the Change Ownership and add devices option.
User clicks on  Add icon 
User will see a list of devices available on the same network
User  is asked to add one device from the list.
User will click  on Add Device button
Owner of the device will get notification about changing ownership
Owner is asked to give permission for changing ownership
If owner clicks on No, User will see the below message:
“Your request of changing ownership has been rejected, please check with the Owner”
If Owner clicks on Yes , User will see message:
“Device added successfully”

Potential Owner Flow
Owner lands on the dashboard
Owner clicks on Device icon
Owner is redirected to the Device page where he/she will get a list of already added devices (If any) with the Change Ownership and add devices option.
Owner clicks on  Add icon 
Owner will see a list of devices available on the same network
Owner  is asked to add one device from the list.
Owner clicks on Add Device button
Owner will see message:
“Device added successfully”

Scenario1 : Owner wants to add new device for the  first time
Owner lands on the dashboard
Owner clicks on Device icon
Owner is redirected to Device page where he/she will get add icon
Owner will see a list of available devices in the same network
Owner is asked to add one  of the  available device from the list
Owner clicks on add device button
Owner will see message:
“Device is added successfully”
Scenario 2 : Owner wants to add new device for the  first time manually
Owner lands on the dashboard
Owner clicks on Device icon
Owneris redirected to Device page where he/she will get add icon
Owner clicks on add device manually option
Owner will ask to scan the QR code of the device 
Owner will see the new device in the list
Owner is asked to add the device from the list
Owner clicks on add device button
Owner will see message:
“Device added successfully”
Scenario 3 : Owner wants to add new device which is not available in the same network
Owner lands on the dashboard
Owner clicks on Device icon
Owner is redirected to Device page where he/she will get add icon
Owner clicks on add WIFI details option from top bar
Owner is asked to add  WIFI SSID and  WIFI Password 
Owner clicks on submit button
Owner connected to the WIFI, User will see a list of devices in the same network
Owner is asked to add one  of the  available device from the list
Owner clicks on add device button
Owner will see message:
“Device added successfully”
Scenario 4 : Owner wants to remove a device which is there in the list
Owner lands on the Dashboard
Owner clicks on Device icon
Owner is redirected to Device page where he/she will get remove device option
Owner clicks on the Remove device option
Owner will see the below message:
“Do you want to Remove the device? YES or NO”
If Owner clicks on NO, he/she will be redirected to device page
If Owner clicks on YES, user will see the below message:
“Device is removed successfully”

Potential Admin Flow
Admin lands on the dashboard
Admin clicks on Device icon
Admin is redirected to Device page where he/she will get list of added devices (If any) with add icon
Admin clicks on  Add icon 
Admin will see a list of devices available on the same network
Admin  is asked to add one device from the list.
Admin clicks on Add Device button
Admin will see message:
“Device added successfully”



Scenario1 : Admin wants to add new device for the  first time
Admin lands on the dashboard
Admin clicks on Device icon
Admin is redirected to Device page where he/she will get add icon
Admin will see a list of available devices in the same network
Admin is asked to add one  of the  available device from the list
Admin clicks on add device button
Admin will see message:
“Device is added successfully”
Scenario 2 : Admin wants to add new device for the  first time manually
Admin lands on the dashboard
Admin clicks on Device icon
Admin is redirected to Device page where he/she will get add icon
Admin clicks on add device manually option
Admin will ask to scan the QR code of the device 
Admin will see the new device in the list
Admin is asked to add the device from the list
Admin clicks on add device button
Admin will see message:
“Device added successfully”
Scenario 3 : Admin wants to add new device which is not available in the same network
Admin lands on the dashboard
Admin clicks on Device icon
Admin is redirected to Device page where he/she will get add icon
Admin clicks on add WIFI details option from top bar
Admin is asked to add  WIFI SSID and  WIFI Password 
Admin clicks on submit button
Admin connected to the WIFI, User will see a list of devices in the same network
Admin is asked to add one  of the  available device from the list
Admin clicks on add device button
Admin will see message:
“Device added successfully”
Scenario 4 : User wants to remove a device which is there in the list
Admin lands on the Dashboard
Admin clicks on Device icon
Admin is redirected to Device page where he/she will get remove device option
Admin clicks on the Remove device option
Admin will see the below message:
“Do you want to Remove the device? YES or NO”
If Admin clicks on NO, he/she will be redirected to device page
If Admin clicks on YES, user will see the below message:
“Device is removed successfully”
Potential Manager Flow
Manager lands on the dashboard
Manager clicks on Device icon
Manager is redirected to Device page where he/she will get list of added devices (If any) with add icon
Manager clicks on  Add icon 
Manager will see a list of devices available on the same network
Manager is asked to add one device from the list.
Manager clicks on Add Device button
Manager will see message:
“Device added successfully”
Scenario1 : Manager wants to add new device for the  first time
Manager lands on the dashboard
Manager clicks on Device icon
Manager is redirected to Device page where he/she will get add icon
Manager will see a list of available devices in the same network
Manager is asked to add one  of the  available device from the list
Manager clicks on add device button
Manager will see message:
“Device is added successfully”
Scenario 2 : Manager wants to add new device for the  first time manually
Manager lands on the dashboard
Manager clicks on Device icon
Manager is redirected to Device page where he/she will get add icon
Manager clicks on add device manually option
Manager will ask to scan the QR code of the device 
Manager will see the new device in the list
Manager is asked to add the device from the list
Manager clicks on add device button
Manager will see message:
“Device added successfully”
Scenario 3 : Manager wants to add new device which is not available in the same network
Manager lands on the dashboard
Manager clicks on Device icon
Manager is redirected to Device page where he/she will get add icon
Manager clicks on add WIFI details option from top bar
Manager is asked to add  WIFI SSID and  WIFI Password 
Manager clicks on submit button
Manager connected to the WIFI, User will see a list of devices in the same network
Manager is asked to add one  of the  available device from the list
Manager clicks on add device button
Manager will see message:
“Device added successfully”
Scenario 4 : Manager wants to remove a device which is there in the list
Manager lands on the Dashboard
Manager clicks on Device icon
Manager is redirected to Device page where he/she will get remove device option
Manager clicks on the Remove device option
Manager will see the below message:
“Do you want to Remove the device? YES or NO”
If Manager clicks on NO, he/she will be redirected to device page
If Manager clicks on YES, user will see the below message:
“Device is removed successfully”

Potential Developer Flow
Developer lands on the dashboard
Developer clicks on Device icon
Manager is redirected to Device page where he/she will get list of added devices (If any) with add icon
Manager clicks on  Add icon 
Manager will see a list of devices available on the same network
Manager is asked to add one device from the list.
Manager clicks on Add Device button
Manager will see message:
“Device added successfully”
Scenario1 : Developer wants to create a device before add device
Manager lands on the dashboard
Manager clicks on Device icon
Manager is redirected to Device page where he/she will get add icon
Manager will see a list of available devices in the same network
Manager is asked to add one  of the  available device from the list
Manager clicks on add device button
Manager will see message:
“Device is added successfully”

Potential Viewer Flow
Viewer lands on the dashboard
Viewer clicks on Device icon
Viewer is redirected to the Device page where he/she will get a list of already added devices (If any) 
Viewer is only able to view all the details

Groups
Entry Points

Indhi Dashboard
Android Mobile Application
Website

Potential User Flow
In a corporate account only an administrator can make these changes.
User lands on the dashboard
User clicks on Group icon
User is redirected to Groups page where he/she will get list of already existed groups  (If any)User clicks on  Add icon 
User  is asked to fill Group name, Category name(optional)
User clicks on submit button
User will see message:
“Group added successfully”
Scenario1 : User wants to Create  group
User lands on the dashboard
User clicks on Groups icon
User is redirected to Groups page 
User clicks on add icon
User is asked to fill group name
User clicks on Create group button
User will see a  message:
“Group is  created successfully”
Scenario 2 : User wants to add a group
User lands on the dashboard
User clicks on Groups icon
User is redirected to Groups page where he/she will get list of already existed groups (if any)
User clicks on add group option
User is asked to fill group name
User clicks on Add group button
User will see a message:
“Group is added successfully”
Scenario 3 : User wants to Update  group
User lands on the dashboard
User clicks on Groups icon
User is redirected to Groups page where he/she will get list of already existed groups (if any)
User clicks on add group option
User clicks on Update group option
User asked to make necessary changes
User clicks on submit button
User will see a message:
“Group is updated successfully”
Scenario 4 : User wants to remove a Group which is there in the list
User lands on the Dashboard
User clicks on Group icon
User is redirected to Group page where he/she will get remove Group option
User clicks on the Remove Group option
Group is removed successfully
Scenario 5 : User wants to send a group invite.
User lands on the dashboard (Group invite can be sent by  either the owner or the administrator of the group.)
User clicks on Groups icon
User is redirected to Groups page 
User selects a group
User selects the send invite option.
User selects the person he/she wants to send an invite to from contacts.
User clicks on the send button.
User will see a  message:
“Group invite  is sent successfully”
Scenario 6: User wants to remove a member of the group.
User lands on the Dashboard
User clicks on Group icon
User is redirected to the Group page where he/she will select an existing group from which he/she wants to remove.
If the user has the access to remove a member then he/she will get a remove option.
User clicks on it.
Group Member is removed successfully

Category

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on Group icon
User is redirected to Groups page where he/she will get list of already existed groups  (If any)
User clicks on any existed group
User clicks on category option belongs to current group
Scenario1 : User wants to Create  a new category
User lands on the dashboard
User clicks on Group icon
User is redirected to Groups page where he/she will get list of already existed groups  (If any)
User clicks on any existed group
User click on create category option
User is asked to fill Group Id and Category Name
Once user done with the form he clicks on Submit button
User will see a message:
“Category  is created successfully”
Scenario 2 : User wants to Add a category
User lands on the dashboard
User clicks on Group icon
User is redirected to Groups page where he/she will get list of already existed groups  (If any)
User clicks on any existed group
User clicks on category option belongs to current group
User click on add category option
User is asked to fill Group Id and Category Name
Once user done with the form he clicks on Submit button
User will see a message:
“Category  is added successfully”
Scenario 3 : User wants to Update category
User lands on the dashboard
User clicks on Group icon
User is redirected to Groups page where he/she will get list of already existed groups  (If any)
User clicks on any existed group
User clicks on category option belongs to current group
User click on edit category option
User is asked to fill necessary changes
Once made all changes he/she clicks on Submit button
User will see a message:
“Category  is updated successfully”
Scenario 4 : User wants to Remove  category
User lands on the dashboard
User clicks on Group icon
User is redirected to Groups page where he/she will get list of already existed groups  (If any)
User clicks on any existed group
User clicks on category option belongs to current group
User click on remove category option
User is asked to confirm if he/she wants to remove the category or not
If user clicks on No option
User will redirected to the previous page 
If user clicks on Yes option
User will see a message:
“Category  is removed successfully”

PAGE ELEMENTS

Functional Requirement ID
Function Name
Requirement Description
FREQ-1
Dashboard
 
User should be able to navigate to their Group page.
FREQ-1.1
Group
User should be able to see all the added groups (if any) and subsequent changes.
FREQ-1.2
Category
User should be able to see all the available categories (if any) and subsequent changes.
FREQ-1.3
Pre-populated
All available values should be pre-populated
User has the option to change all fields except verified fields like group id
FREQ-1.3
Submission
Submit (Save) button should not be active until any fields are being updated
On submit, the user is redirected to the Group page if there are no errors and a message should be shown stating - Your Group/Category has been updated
FREQ-1.4
Messages
On successful submission, Users will be shown the following message - ‘Your Group/Category has been updated successfully’
On any type of Error, User will be shown the following message - ‘We are unable to update your Group/Category. Please try again in some time.’
FREQ-1.5
Verification
User’s account should be active


Profile

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on his/her profile picture to access the dropdown
User clicks on ‘Personal Information’
User is redirected to their profile page
User make the necessary changes and clicks on ‘Save profile’
On successful submission, User is shown the message - ‘Your profile has been updated’


PAGE ELEMENTS

Functional Requirement ID
Function Name
Requirement Description
FREQ-1
Dashboard
 
User should be able to navigate to their profile page.
FREQ-1.1
Profile
User should be able to see all the details they have filled up during registration and subsequent changes.
FREQ-1.2
Pre-populated
All available values should be pre-populated
User has the option to change all fields except verified fields like email address, contact number, aadhar card, pan card and passport number 
FREQ-1.3
Submission
Submit (Save) button should not be active until any fields are being updated
On submit, the user is redirected to the Profile page if there are no errors and a message should be shown stating - Your profile has been updated
FREQ-1.4
Messages
On successful submission, Users will be shown the following message - ‘Your profile has been updated successfully’
On any type of Error, User will be shown the following message - ‘We are unable to update your profile. Please try again in some time.’
FREQ-1.5
Verification
User’s account should be active





Update Password

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on his/her profile picture to access the dropdown
User clicks on ‘Personal Information’
User is redirected to their profile page
User clicks on ‘Update Password’ 
User adds the current password, new password and confirms the password
User is redirected to the OTP screen.
User adds OTPs from their registered email and contact number
On successful submission, User is shown the message - ‘Your password has been updated’





PAGE ELEMENTS

Functional Requirement ID
Function Name
Requirement Description
FREQ-1
Profile
 
User should be able to see all the details they have filled up during registration and subsequent changes.
FREQ-1.1
Update Password
User should be able to navigate to the ‘Update Password’ screen
FREQ-1.2
Pre-populated
No values should be pre-populated
FREQ-1.3
Submission
Submit (Save) button should not be active until any fields are being updated
On submit, the user is redirected to the OTP page for verification. If  there are no errors and a message should be shown stating - Your password has been updated
FREQ-1.4
Messages
On successful submission, Users will be shown the following message - ‘Your password has been updated’
On any type of Error, User will be shown the following message - ‘We are unable to update your password. Please try again in some time.’
FREQ-1.5
Verification
User’s account should be active



Reports ( This feature is coming soon)

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on Reports option
User is redirected to the Reports page
User can check for any Reports here (A Report is a document containing information organized in a narrative, graphic, tabular form or as required basis.)
Scenario 1 : User clicks on Reports option which is empty 
User lands on the dashboard
User clicks on Reports option
User is redirected to the Reports page
User will see the message:
“You have no reports to check.”
Scenario 2 : User clicks on Reports option
User lands on the dashboard
User clicks on Reports option
User is redirected to the Reports page
User can check the Reports as per his/her requirement.

Search

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on Search option
User is redirected to the Search  page
User can search for existed  Devices and Groups 
User will see the list according to his/her search
Scenario1 : User searches for already existed device or group
User lands on the dashboard
User clicks on Search option
User is redirected to the Search  page
User can search for existed  Devices and Groups 
User will see the list according to his/her search
Scenario 2 : User searches for non existent device or group
User lands on the dashboard
User clicks on Search option
User is redirected to the Search  page
User  types,  Devices or  Group names, If does not exist
 	Below message should be displayed for non existent devices and groups :
 “This Device/Group does not exist. you can add this device by clicking  add icon”

Security

Entry Points

Indhi Dashboard
Android Mobile Application
Website

Potential User Flow
User lands on the dashboard
User clicks on his/her profile
User selects security option
User is redirected to the security page. 
User makes the changes.
User clicks on the save button.
User receives a message 
       “The changes have been saved.”

Company Profile.

Entry Points

Indhi Dashboard
Android Mobile Application
Website

Potential User Flow
User lands on the dashboard
User selects the company profile option.
During registration the user was asked for company details.
The company details are displayed there.
User can make the changes if they want to.
User clicks on the save button.
User receives a message 
       “The changes about the company  have been saved.”

Admin Roles

Entry Points

Indhi Dashboard
Android Mobile Application
Website

Potential User Flow
User lands on the dashboard
User clicks on admin roles.
In a corporate account there are four types of users - Owner, Administrator,User and Viewer.
The roles and what all features can a user use is described here.

    
      





Notification 

Entry Points

Indhi Dashboard
Android Mobile Application

Potential User Flow
User lands on the dashboard
User clicks on Notification option
User is redirected to the Notification page
User can check for any notification here ( A notification is a message, email, icon or another symbol that appears when an application wants you to pay attention)




Scenario 1 : User clicks on notification option which is empty 
User lands on the dashboard
User clicks on Notification option
User is redirected to the notification page
User will see below message :
	“You don’t have any notification till now”
Scenario 2 : User wants to clear notification
User lands on the dashboard
User clicks on Notification option
User is redirected to the notification page
User clicks on Clear notification option
User will see below message :
	“You have cleared all the Notification ”
Scenario 3 : User wants to change notifications status to viewed
User lands on the dashboard
User clicks on Notification option
User is redirected to the notification page
User clicks on view notification option
User will see below message :
	“You have changed notification status to viewed successfully”
Scenario 4 : User receives an actionable notification. ( these are those for which user can take an action)
User lands on the dashboard
User clicks on Notification option
User is redirected to the notification page
User receives a notification like you have a group invite.
User decides whether he/she wants to join the group or not.
User receives a message.	
                        “Action performed successfully ”


Apps

Payment Gateway 
Entry Points

Indhi Dashboard
Android Mobile Application
Indhi website.

Potential User Flow
User lands on the dashboard
User clicks on Account
User is redirected to the Account page
User selects Monthly subscription
User is redirected to the PayU Payment page
User can select one of the available payment mode from the below list:
Wallet, UPI, Net banking, Debit card and Credit card
User clicks on one of the payment modes
User is asked to enter his/her payment details 
User clicks on Submit button
User will see the below message 
       “ Payment has been made successfully”

Scenario 1: User wants to Add the subscription
User lands on the dashboard
User clicks on Account
User will redirected to the Accounts page
User clicks on Add Subscription button
User clicks on one subscription(Monthly/ Yearly subscription) option from the available list
User selects PayU mobile wallet to make payment
User is redirected to the payment details page
User is asked to enter his/her debit/Credit card details 
User clicks on Submit button
User will see the below message:
“ Subscription has been added successfully”
Scenario 2: User wants to Update the subscription
User lands on the dashboard
User clicks on Account
User will redirected to the Accounts page
User can see his/her subscription details
User clicks on Update option
User makes necessary changes
User clicks on submit button 
User is redirected to the payment details page
User is asked to enter his/her debit/Credit card details 
User clicks on Submit button
User will see the below message:
“Your subscription has been Updated successfully”

Scenario 3: User wants to Delete the Subscription
User lands on the dashboard
User clicks on Account
User will redirected to the Accounts page
User can see his/her subscription details
User clicks on Delete Subscription
User is asked to confirm before delete the subscription
User clicks on Yes button 
User will see the below message:
“Your Subscription has been Deleted successfully”
Scenario 4 : User wants to download previous Tax Invoice 
User lands on the dashboard
User clicks on Account
User will redirected to the Accounts page
User is redirected to the payment details page
User go to Tax Invoice 
User is able to view and download Tax Invoice
User clicks on download icon
User will see the below message:
“You have successfully downloaded Tax Invoice”

User Flow:











Logout
Entry Points

Indhi Dashboard
Android Mobile Application
Indhi website.

Potential User Flow
User lands on the dashboard
User clicks on his/her profile picture to access dropdown.
User selects the logout option.
User is logged out of the account. 
User is redirected to the login page.


Scenario 1:   User 

