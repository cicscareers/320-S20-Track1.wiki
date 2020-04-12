# 4/10/2020 Weekly Release Update

Hey CICS careers team and others looking to view our progress. Here is information on what has changed, and what is next for the ReachOUT site. The site can be accessed here: 
http://t1-s3-us-east-1.s3-website.us-east-1.amazonaws.com/login
We will be posting weekly updates here for our Friday releases. We are looking forward to getting your feedback!

# **What's New:**

## Login

Login is now connected to the postgresql database via a lambda function, so any log in will be successfully handled with real data.

## Sign Up (Student)

Sign up is also connected to the database. Important note: we had to temporarily disable encryption. While HTTPS should still secure info, try to avoid using any sensitive info to be on the safe side. Definitely try making user to test it out, and then log in with those credentials. It doesn't currently validate email, so you can just use a dummy email address.

## Sign Up (Supporter)

We added a pop up window describing the verification process which we would like feedback on. Since admin settings has not been created, there is no way to verify as of yet.

## Matching

We switched the filters to be on the left side as discussed. Topics and Tags now appear in a drop down menu that is searchable, and multiple of each can be added. We changed the "No Supporters" text to be a bit more informative, but let us know what you think. The matching is currently not connected to the database, so we are just using data from our own files instead. Set the date to 3/26 or 3/27 to see the supporter (obviously we will have every day once the database is up). We also changed the wording and ordering a bit, and put the search bar in with the rest of the filters.

## Top Navigation and Routing

Currently the site's home page is the matching window. All other pages can be accessed by selecting the profile icon in the top right of the screen. You can get back to matching via the drop down, or by selecting "Find a Supporter" from the header. We also added routes for admins and supporters, which will be visible when we roll out those types of users. So there are currently pages than can only be seen if you are an admin or supporter.

## My Account

We added this page. This will soon become the account settings page for students (see whats next below)

## My Appointments

This is the same as before, other than we fixed the bug if you had no appointments. This will be more apparent when allow users to actually make appointments. So it is empty for now for a new user, but making appointments is coming soon.

## Feedback

Added the feedback screen for the supporter. See upcoming changes below.

## FAQ

Added the FAQ page. Let us know what you think of the layout.

# What's Next?

## Login

Adding bcrypt back in to hash the user information. We also will be rolling out a feature where the user selects what type of user the are logging in as (eg Chinmay chooses to log in a student or supporter). This will also be able to be switched when the user is already logged in.

## Sign Up Student

Again, re deploy encryption. Also add some sort of verification through either spire ID or email to prevent users from keep making new account with fake email addresses. This needs to be negotiated between front end and back end still.

## Sign Up Supporter

Will theoretically stay as is. They will be notified via email when they are accepted or denied by the admin when we roll out that feature

## Matching 

We need to work on reformatting a bit of the styling, like putting the supporters in cards. We will also be making it so a supporter doesn't show up twice if they have two time blocks. We will additionally be making it so it auto focuses on the first supporter in the list, so a supporter always shows up in the middle, if the list has a supporter in it. We will also be changing rating to be actual stars. We also had an idea to make it a bit more user friendly to new users. We want to add a pop up menu when a user first logs in to walk the user through how to make an appointment, and why ReachOUT will be a great tool for them to use. They will be able to opt out of seeing the pop up when they log in next time if they wish. Let us know what you think! Finally, it will be connected to the database so that a user can actually make an appointment, and the data isn't hard coded.

## Account

My account will become account settings, and we will be connecting it to the database so the user can actually change their info. With that change, my account will show the same info but statically, and more stylistically. Supporters account settings will also be changed to have their additional necessary info. We will also add the ability for users to add a profile picture, which will replace the icon in the navigation bar if they set a picture.

## Admin Settings

This page will be created, and will give admins the ability to accept supporters, set defaults, etc

## Upcoming Appointments

Will be connected to the database.

## Feedback

Will be changed so that rather than typing in a name, if shows a drop down of the users appointments that they have not yet rated. Again, this will also be connected to the database so the feedback will actually be real. We will also be adding a "My Feedback" page for supporters to view. 

# Best, The CS 320 Track 1 Development Team