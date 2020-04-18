# 4/17/2020 Weekly Release Update

We are back again with another weekly release update for the handshake site. This week we primarily focused on the matching page and redesigning the UI. The site can still be found at http://t1-s3-us-east-1.s3-website.us-east-1.amazonaws.com/ . You can either create a new user or use the credentials: CICS_Careers@umass.edu, CICS$password . We hope you enjoy our changes!

# Whats New:

## Matching
We completely overhauled our previous matching page, with the new page being significantly more responsive and with a better user experience. Supporters are now stored in expansion panels, that can be expanded to view more information. When you select a supporter, you select a help needed topic and appointment time bubble to set your appointment details. Supporters with a LinkedIn now have a badge to go to their LinkedIn page. 

## App Bar
We changed the color to be white by default with maroon text. The buttons were made pill shaped with a maroon background when hovered over. We also changed the user icon to be an actual picture of the user.

## Admin Settings
Added an admin settings page that fits with the new UI design. Tags cant be added or deleted yet because they are stored locally and frontend cant edit JSON files.

# Whats Next:

## Fuzzy Filtering
Right now only supporters with every field correct are shown. We are working on making it so every supporter is always shown, but sorted based on match score (right now great match is just a placeholder for that)

## The database
The back-end is working out some final issues so we haven't gotten the supporters from the database yet and cant make an appointment in the database. That will be fully up by the Thursday demo

## Switch to AWS Cognito
We will be switching log in to be handled via AWS Cognito. This means the roles will properly work and signing in as a student/supporter/admin will work as intended