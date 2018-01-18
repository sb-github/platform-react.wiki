## Header 
![](https://github.com/sb-github/platform/blob/develop/src/UI/header%20ru.png) 
1. Company logo - link to the _Home page_.
2. Learn button - link to the _Groups page_.
3. Search:  
   - _@login_ - for searching users by username;   
   - _#direction_ - for searching skills direction;   
   - _~subdirection_ - for searching skills subdirection; 
   - _$skill_ - for searching skills.
4. Notification - latest notifications (mentor approve, new follower, training material update). Show all button - link to the _User Notification Page_.
5. Userpic with Navigation tab button:   
   - Profile - link to the _User Profile page_;   
   - Status - link to the _Status page_;   
   - Followers - link to the _User Followers page_;   
   - Admin panel - for admin only, link to the _Admin Panel Page_;
   - Settings - link to the _User Profile Settings Page_;
   - Log out.    

For unregistered users, Header contains only Company logo.  
![](https://github.com/sb-github/platform/blob/develop/src/UI/header%20uu.png)  
On _Admin Panel Page_, Header contains Company logo, Notification and Userpic with Navigation tab button.  
![](https://github.com/sb-github/platform/blob/develop/src/UI/header%20ap.png)

## Footer  
![](https://github.com/sb-github/platform/blob/develop/src/UI/footer.png)
1. Copyrights.  
2. Company contacts.  

## Home Page  
![](https://github.com/sb-github/platform/blob/develop/src/UI/home%20page.png)
1. Header.
2. Welcome phrase with:  
   - Log in button - by clicking appears _Log in page_;  
   - Sign up button - by clicking appears _Registration form_.
3. Trainee Platform description.
4. Footer.  

Red Notification block is needed when there is some special notifications or errors.  
![](https://github.com/sb-github/platform/blob/develop/src/UI/home%20page%20error.png)

## Log In Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/login.png)
1. E-mail input field.  
2. Password input field.
3. Log-in button - link to a _Status Page_.
4. Forgot password? button - link to the _Forgot password Form_.
5. Sign up button - link to a _Registration Form_.  

## Registration Form
![](https://github.com/sb-github/platform/blob/develop/src/UI/registration.png)  
Registration contains 2 Steps.  
Step 1:
1. E-mail input field.
2. Password input field.
3. OK button - link to a _Home Page_ with _Confirmation letter red notification_.  

Step 2:  
1. Name input field.
2. Country input field.
3. City input field.
4. Phone input field.
5. OK button - link to the Home Page. On the home page appears red block with a text «Wait for Admin confirmation». After a user clicks this button, Admin receives a notification about the new user, whom he/she needs to Accept.

## Forgot password Form
![](https://github.com/sb-github/platform/blob/develop/src/UI/forgot%20password.png)  
1. E-mail input field.
2. Send letter button - link to the _Home Page_ with red notification field "Please check your e-mail box!".

## Directions Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/directions.png)
1. Header.
2. Back button - link to the _Home page_.
3. Directions blocks with Continue button - link to direction’s subdirections page.
4. Footer.

## Subdirections Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/subdirections.png)
1. Header.
2. Back button - link to the _Directions Page_.
3. Subdirection list - on clicking appears subdirection's skills blocks.
4. Filter by field - user can filter skills by level, oldest and newest added skills. 
5. Skills blocks - contains skill logo, Follow/Unfollow button, View graph button - Skill Graph appears in the pop-up window.
6. Footer.

## Skills Page 
![](https://github.com/sb-github/platform/blob/develop/src/UI/skill.png)
1. Header.
2. Go Back button - link to the _Subdirections Page_.
3. Material level name (e.g. introduction).
5. Training materials blocks which include a name and a brief description of the material (texts, tests).
6. Footer.

## Material Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/material.png)
1. Header.
2. Go Back button - link to the _Skills Page_.
3. Skill name with Follow/Unfollow button.
4. Material's content.
5. Footer. 

## User Profile Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/user%20home.png)
1. Header.
2. Userpic with user sequences sunburst diagram.
3. Follow button - appears only on other users pages.
4. Edit Profile button - appear only for Admin or profile owner.
5. User's bio field.
6. Navigation tab with a number of records: 
   - Home - shows latest user's activity.
   - Followers - contains a list of user's followers with Follow/Unfollow button.
![](https://github.com/sb-github/platform/blob/develop/src/UI/user%20followers.png)
   - Following - contains a list of user's following users with Follow/Unfollow button.
   - Notifications - contains all user's notifications start from latest ones. Show more button - show more notifications.
![](https://github.com/sb-github/platform/blob/develop/src/UI/user%20notification.png)
8. Footer.

## Profile Settings Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/user%20profile%20settings.png)
1. Header.
2. Picture profile block:
   - Imagebox - profile photo;
   - Upload new photo button - button opens dialog window to choose a file from a computer.
3. Settings block:
   - Input Name field;
   - Input E-mail field;
   - Input Country field;
   - Input Region field;
   - Input Bio field;
   - Input GitHub link field;
   - Input LinkedIn link field.
   - Save button.
4. Change password block:
   - Input Old password field;
   - Input New password field;
   - Input Confirm new password field;
   - Update password button.
5. Delete account block:
   - Delete button - opens dialog window with confirmation.
6. Footer.

## Status Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/status.png)
1. Header.
2. Direction name.
3. Skills progress block:
   - Skill name;
   - Round diagram with percent of learned material;
   - Materials buttons - links to the skill's _Material Page_. If a user has already learned a material - button is green, if not - button is red.
4. Footer.

## Admin Panel Page
1. Header.
2. Navigation bar: 
   - Extractor - by clicking appears _Extractor Settings Page_;
   - Skills - by clicking appears _Skills Editing Page_;
   - Materials - by clicking appears _Materials Editing Page_;
   - Users - by clicking appears _Users Editing Page_.
3. Footer.

### Extractor Settings Page
![](https://github.com/sb-github/platform/blob/develop/src/UI/admin%20extractor.png)
1. Crawlers block:
   - Run button with search word field - to run the corresponding Crawler.
   - Crawlers info table - id, search word, creation data, status, Run/Stop button, View Graph button - by clicking crawler’s graph appears.
2. Stop words block:
   - Confirm button (by clicking this button sends a request to stop_words document to add new words) with the stop words input field (admin writes stop word separating them with commas).
   - Stop words list with delete button  on every word functional element. 

### Skills Editing Page: 
![](https://github.com/sb-github/platform/blob/develop/src/UI/admin%20skills%20ungroup.png)
1. Navigation tab: 
   - Search field - to search direction or sub-direction.
   - Ungroup skill button - to show all skills, which comes from a Crawler.
   - Group list - on clicking appears groups' subgroups list;
   - Add group button.
2. Skills block:
   - Search skills field;
   - Select items checkbox;
   - New/all buttons - to show only new skills (which aren't in any group yet) or to show all skills that Crawler collect.
   - Skills list;
   - Move button.
![](https://github.com/sb-github/platform/blob/develop/src/UI/admin%20skills%20group.png)
  
### Materials Editing Page:
![](https://github.com/sb-github/platform/blob/develop/src/UI/admin%20material.png)
1. Skill choose button - on clicking appears dialog window with skill list and search field;
2. Skill name;
3. Material block:
   - Material name;
   - Edit button - by clicking appears editor where Admin can edit skill's name and description.
   - Delete button.
4. Add button - by clicking appears editor where Admin can add skill's name and description.

#### Users Editing Page:
![](https://github.com/sb-github/platform/blob/develop/src/UI/admin%20users.png)
1. Users blocks - userpic, username, email, confirm/delete button.  
When Admin clicks Confirm button user receives an e-mail, in which said that Admin confirmed him/her.
