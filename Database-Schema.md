# Database Schema
*Updated 5/1 4am*  
  
*__Please please please__ reach out to @dhru or @Agam Sandhu on Slack to ask for any SQL queries or clarifications.*

## Entries
* [RDS Console](https://us-east-2.console.aws.amazon.com/rds/home?region=us-east-2#database:id=postgres;is-cluster=true)
* [DB Schema](https://dbdiagram.io/d/5e97803e39d18f5553fdab5a)

## DB Schema
[Click here for Full Version](https://dbdiagram.io/d/5e97803e39d18f5553fdab5a)
![dbdiagram.io](https://t1-s3-us-east-1-images.s3.us-east-1.amazonaws.com/github_wiki/04-29_db_schema.png?response-content-disposition=inline&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJHMEUCIQDrIC5nORIpykTtxTYBIUnYow80Hn0riiK7sSpFYxNkXwIgAgcvkT%2BBtwW58zfhH9Qp5W7MgGnDtcQXSy3NTCtS%2FPsq%2FQEIIRAAGgw1MDA1MTQzODE4MTYiDB7Ts0tIxNLPj%2FnWeyraARDbZ%2FYTKC3gishPyr%2FlD1WspbOMPMic1%2BNRY%2FTq5t7FVDgU9XXUuV4QrxcsvVmxGZQck0xdX2Qywa3fidHi8phWcvfvFhTcWa2ahz%2Bcvry%2FM0CeV8phgO4ZbEBY39TF%2BneumXD3NuiuNSIi2CJmo9s%2B%2Foo8gYlJm%2B2NjfuL%2FvzSJb07yiaV8LjdoRfjVGzKo7liiIOLxr%2FIYCbtpOS9rE1qjT8Cg9tU4n%2FpMZbCDNWNIu3Mxa%2F6hp2hZynL1wYUitvs4v%2Bn%2F4oaYxjhFeOO3f0ns1yh7YbwsCEHMLm9rfUFOvACO4g5LL68fKSdJYjYVCtmgYD24GK9iCsntW0oVcyvP6ddxWqQk4w5Sil%2Bxh7wyPQuZ9yHe56BFN%2BqMhkc%2FkIljf%2Be0Jnv8ObgmNfafjAHq5jZHZUiJMbMkBiNHQq1Vl8moQtf9RdTRzE8sBZWP6I3z2gOb7LlnH9pId39Lbgm5sqAzdWSPHOayFIJpfWNDmQhmwGI3BqJkjuGRYOUyAMTRNS55Vkub7UIgT2wlLzVXiRdviEt2UCPMY8%2FKqQxOXjoPGxJMycbqKbXhyf5nDaGU%2Fh9VtfM57rQHxgJcRnBI9x7CK8QN3yCZfHcJwyW%2FKcUxqgjSswPDC3ydTvtEk885QBfKquNFfcs8jWaTWCewiD467CZJtk5qQ2J8%2FVO%2B0Y3MFg5Q46hcOqyScLZf%2FoT5n2tHF6jdW1R4SGunAJIsGyR%2FWO4jQgkX6ZwK%2FbQwFC2P%2F2nLvkB1GP5gJMuRC%2B3U8MKGo7feqhN6fQPK8dW8BM%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20200501T084813Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAXJCH3L74OXHDDXNC%2F20200501%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=dfa2e0868c5997475f88d4b96789e93318f39fb413a43e4f3b00841137e4bbb9)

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
