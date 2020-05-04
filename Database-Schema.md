# Database Schema
*Updated 5/4 10am*  
  
*__Please please please__ reach out to @dhru or @Agam Sandhu on Slack to ask for any SQL queries or clarifications.*

## Entries
* [RDS Console](https://us-east-2.console.aws.amazon.com/rds/home?region=us-east-2#database:id=postgres;is-cluster=true)
* [DB Schema](https://dbdiagram.io/d/5e97803e39d18f5553fdab5a)

## DB Schema
[Click here for Full Version](https://dbdiagram.io/d/5e97803e39d18f5553fdab5a)
![dbdiagram.io](https://raw.githubusercontent.com/david-fisher/320-S20-Track1/master/images/05-04_db_schema.png)

## Changes
### 4/29 6pm
* college varchar removed from students table
* recurring_id column added to appointment_block table
* Actually added specialization_for_appointment table to AWS
* supporter_major_preferences and supporter_minor_preferences are now 2 tables instead of 1 combined one

### 4/29 7am
* added tags relational table instead of storing the tags as a varchar array
* hours_before_appointment stores the time (in hours) before an appointment that supporters prefer to get appointments, this is a new field in supporter_preferences_for_students
* minors have been added to supporter_major_preferences
* in scheduled_appointments, the tags the student selected for the appointment are stored in an int array called “selected_tags"
* got rid of job_search in students and supporter_preferences_for_students table
* deleted number of students from appointment_block
* check duration in supporter_specializations is divisible by 5
* specializations_for_appointment relational table added
* check supporter_preferences_for_students_id in supporter_preferences_for_students is equal to supporter_id (the different id is important)
* added team_name for the team a supporter belongs to (varchar)
* got rid of password and salt_key in users
* added student_college relational table
* Added default table (to be used by lambdas as a config file)
