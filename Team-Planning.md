# Sprint 2 Planning
4 Core features:
1. Browsing for available postings 
2. Adding and managing postings to the system by the Employers 
3. Candidates can apply to Employers' job postings and get informed by the system in case the Employer selects them for an interview 
4. Creating and Managing Student Profile  

***

## Things to do:

Need to propose 3 new features to be approved:
 1. As a student I would like to filter my searched to find what I want more easily
 2. As an admin I would like to manage student/employer accounts and postings 
 3. As an employer, I would like to look for students that match my requirements.

- Fill in task allocation spreadsheet: with issue #, task name, and story points (explanation to be put in meeting minutes), Identify some risks related to the user stories indicating their probability, and impact ( You must provide two countermeasures.)
https://docs.google.com/spreadsheets/d/1NGPd3LcKOMYtZxiCZYADp3lOLxzcUDway6bnKDDc1b8/edit?usp=sharing 

**We will be focusing on:**
* Design home page (design needs to be approved by team) *Not a priority right now*

### a) Browsing for available postings
  You should be able to browse through a list of job postings and click on them to see more information.
* Create a browsing page template (Think of compass, indeed, etc. The design needs to be approved) (Kevin-UI figma)
* Make a posting template (create a few to demo page) (Vincent)
  * Must contain company name, job title, job description and requirements, location, etc. (think of compass, indeed, etc.)
* Job postings database (will contain demo postings)  (Andy)

### b) Creating and Managing Student Profile 
You should be able to create a new profile with an account and edit existing accounts.
* Log in/Sign up page for students ( only for name, username , email, etc.) (Tanzila)
  * Make sure input is in correct format (ex: error if email is not valid)
* Student profile page template (Make the template to be used by all other users) (Chris - UI figma)
* Student profile page creation page (will input: work experience, relevant projects, etc. (think of linkedin profiles)) (Camila)
* Implement create account button to place username and password in database
  * Then implement create profile button to assign data to user in database  (Andy/Camila)
* Identify 2 acceptance test suites for the user stories
