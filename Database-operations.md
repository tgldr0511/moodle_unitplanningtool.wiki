The database of the block is called block_unitplanningtool and changes to the db can be made by using the XMLDB editor on moodle and the upgrade.php for db upgrades generated with the editor. 

### Database schema of the block:

Table Field | Data Type | Specification 
--- | --- | ---
id | int(10) | auto-numbered unique identifier
course_id | int(10) | id of the unique course_id that is stored in the moodle db
course_fullname | text | title of the course including the course number 
course_teacher | text | fullname of the instructor separated by a space
course_credit | int(1) | number of the credits that the course is offered as
seating_cap | int(5) | upper limit of the student enrollment
date | date | date that the course has been added
course_fee | int(10), null | fee associated with the course
proposal_short | binary | indicating if the proposal is a first-time proposal or not

### The plugin also pulls information from the moodle db:
save_form.php - pulls the instructor name, title of the course by selecting with the course_id generated from the form.