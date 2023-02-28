## Task Breakdown

### 1. Browsing for available postings
  You should be able to browse through a list of job postings and click on them to see more information.
* Create a browsing page template design and implement it in HTML/CSS
* Make a job posting template design and implement it in HTML/CSS
* Create job postings database 
* Link database to front and back end and implement add/edit/delete functions


### 2. Creating and Managing Student Profile
You should be able to create a new profile with an account and edit existing accounts.
* Create Log in/Sign up pages design for students and implement with HTML/CSS.
* Create student profile page template design and implement with HTML/CSS.
* Create student profile page creation page design and implement with HTML/CSS.
  * Then implement create profile button to assign data to user in database. 
* Create student account database and link to front and back end.


** Identify 2 acceptance test suites for the user stories

### 3. Implementing search bar for job postings
You should be able to search for specific job postings.
* Create search bar and implement with HTML/CSS.
* Implement search bar with MongoDB's Atlas search to query for keywords.
* Display job postings related to keyword.


The following excel sheet contains user stories, tasks, story points and assignees:
https://docs.google.com/spreadsheets/d/1NGPd3LcKOMYtZxiCZYADp3lOLxzcUDway6bnKDDc1b8/edit?usp=sharing 
***
## User stories points and risks 

1. Browsing for available postings (8 story points [see meeting minutes](Meeting-Minutes-Sprint-2))
* Risks: There exists a risk of wrongful or unexpected CRUD operations on the Job Posts API. This is highly probably if the proper precautions are not taken.
* Countermeasures: Ensure to restrict the API to our domain and add authentication before allowing CRUD operations.

2. Creating and Managing Student Profile (8 story points [see meeting minutes](Meeting-Minutes-Sprint-2))
* Risks: There exists a risk of wrongful information entered while creating a profile. This is highly probable as we have no way to authenticate created accounts.
* Countermeasures: Implement an authentication system or ask for admin approval for every account created.