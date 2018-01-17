![](https://i.imgur.com/6w1trd9.png)

# Users
This table stores all data related to users. It contains:
* **id** – unique key;
* **name** – first and last user's name;
* **login** – user's login(nickname);
* **bio** – a brief description about user;
* **email** – user's email;
* **password** – hashed user's password;
* **country** – user's country;
* **city** – user's city;
* **phone** – user's phone number; 
* **role** – user's role in the platform.
# Followers
Since users can subscribe to each other it is logical to keep the user's followers in this table.
Table Followers consist of:
* **id** – unique key;
* **user_id** – unique key for table Users, needed to bind tables;
* **follower_id** – unique key for user(follower), needed to bind tables.
# Notification
Users can receive notifications about different events. All of these notifications saved in table Notification.
This table contains:
* **id** – unique key;
* **user_id** – unique key for table Users, needed to bind tables;
* **type** – type of notifications(can be followed, updated etc.);
* **message** – message which informs user what happend.
# Skills
Skill is the main entity on the platform. All information about skills stored in table Skills. This table consist of:
* **id** – unique key;
* **title** – skill's name;
* **image** – link to image which related with skill;
* **description** – a brief description of the skill(technology).
# Users_Skills
This is intermediate table which bind tables Users and Skills. Table consist of:
* **id** – unique key;
* **user_id** – unique key for table Users, needed to bind tables;
* **skill_id** – unique key for table Skills, needed to bind tables.
# Vacancy_Number
The table contains the count of vacancies for a certain period of time. This table has next fields: 
* **id** – unique key;
* **skill_id** – unique key for table Skills, needed to bind tables;
* **last_count_vacancy** – count of vacancies for skill.
# Confirms
This table used for confirming email and for forgot password action. Table consist of:
* **id** - unique key;
* **user_id** - for binding to user in Users table;
* **token** - it's unique key for security;
* **type** - type of action (confirming email and forgot password);
# Progress
Table for tracking user's progress. It has next fields:
* **id** - unique key;
* **user_id** - for linking to user in Users table;
* **material_id** - for binding to material in Materials table;
* **status** - check status of user activity.
# Materials
Table contains educational material for each skill. Table consist of:
* **id** - unique key;
* **skill_id** - for binding to skill in Skills table;
* **text** - material;
* **title** - title of material.
# Groups
Table used like a folder for one direction skills. This table have next fields:
* **id** - unique key;
* **title** - group's title;
* **image** - group's icon;
# Groups_skills
This is intermediate table which bind tables Groups and Skills. Table consist of:
* **id** - unique key;
* **group_id** - for binding to group in Groups table;
* **skill_id** - for binding to skill in Skills table;
* **subgroup** - an additional subgroup that has a narrower direction.