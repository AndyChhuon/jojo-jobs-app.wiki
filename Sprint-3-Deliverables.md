## Task Breakdown

### 4. As an employer, I would like to add and manage postings to the system
  With an employer account, you should be able to add/edit/delete job postings
* Implement add/edit/delete page
* Implement add/edit/delete actions
* Ensure changes are reflected in database

### 5. As a student, I can apply to an employer's posting and get informed for an interview
  With a student account, you can use the apply button, upload your documents and submit an application to an available job posting.
* Implement apply button
   * Ensure uploaded files are added to database
* Implement user alerts when selected for an interview

### 6. As a user, I want to have a page where I can see my notifications
You should be able to see the notification received on its designated page
* Create a notification center design and get it approved.
* Implement design in HTML/CSS
* Add and update implemented design to website as a page in react

### 7. As a user, I should only be able to login if my credentials are correct
As a user, you can only log in if the correct email and password is inputted.
* Ensure you can access your information only if log in information is correct
   * Use jwt tokens to keep track of user credentials

The following excel sheet contains user stories, tasks, story points and assignees:
https://docs.google.com/spreadsheets/d/1NGPd3LcKOMYtZxiCZYADp3lOLxzcUDway6bnKDDc1b8/edit?usp=sharing 
***
## User stories points and risks 

4. As an employer, I would like to add and manage postings to the system (3 story points [see meeting minutes](Meeting-Minutes-Sprint-3))
* Risks: There exists a risk of entering invalid information.

* Countermeasures: Implement authentication measures and/or ensure correct formatting is used.

5. As a student, I can apply to an employer's posting and get informed for an interview (8 story points [see meeting minutes](Meeting-Minutes-Sprint-3))
* Risks: There exists a risk that the user will not receive the notification or will not see it.

* Countermeasures: Implement email alerts as back up to ensure user sees alert.

6. As a user, I want to have a page where I can see my notifications (8 story points [see meeting minutes](Meeting-Minutes-Sprint-3))
* Risks:

* Countermeasures: 

7. As a user, I should only be able to login if my credentials are correct (5 story points [see meeting minutes](Meeting-Minutes-Sprint-3))
* Risks: 

* Countermeasures: 