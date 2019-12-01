# 1- INTRODUCTION
## 1.1- PURPOSE
This project will be developed for community to provide them with a social media platform to share information. System will allow users to 
* **upload** videos, audios, pictures
* **rate** or **share** to posts
* **subscribe** to other system users
## 1.2- INTENDED AUDIENCE
System shall require everyone to be at least 18 years old before they can create an account.
## 1.3- INTENDED USE
Staying connected with community members, discovering what is recently going on in the world, sharing and expressing their experiences, following improvements on their interests.
# 2- OVERALL DESCRIPTION
Purposeful community platform is a platform that allows to connect people sharing the same interests. In this platform people are able to visit communities, create communities, create posts for communities, create form layouts for community posts, publish/share/like/comment/report a post.
In this platform, semantic tags have a crucial role to be quick availability for communities and posts and be found by interested users. Therefore, semantic tags must be stated carefully in reason.

# 3- SYSTEM FEATURES AND REQUIREMENTS
## 3.1- FUNCTIONAL REQUIREMENTS
1. Users shall search a community.
2. Communities shall be found by help of semantic tags.
3. Users shall create a community if and only if the user is a community builder. For more information, please read **3.1.1 Authorization and Roles**.
4. Each community shall have a name, description and related semantic tags.
5. Each community shall have a primitive post type.
6. Each posts of a community shall inherit name, description and semantic tag from data types.
7. Community builder shall define the community specific data types of posts.
8. Community builder shall select following field types: URI, image, date, e-mail, GSM, text, multiple selection, audio, video, geolocation.
9. A user shall join a community.
10. A user shall create a post for a community if and only if the user has been accepted in that community.
11. Each community shall have a primitive data type.
12. Community builders shall edit the community posts.
13. Community builders and users shall report the community posts.
14. Community builders and users shall report comments on a post.
15. Enumerated types shall be available and user shall define user-specific enumerated fields.
16. Community owners shall deactivate their communities.
17. Community owners shall decide whether everyone allowed for joining to the community.
18. Community owners shall decide their own user-specific semantic tags.
19. Users shall edit data types and posts.
20. Users shall navigate to related wiki pages of communities semantic tags.

### 3.1.1- Authorization and Roles
> Each user shall be authorised by the developer with specific authorization objects or roles. Roles shall be the set of authorization objects. Users shall only perform specific operations which are defined in their roles or authorization settings.

Example:
Authorization Objects Master Table

| Authorization ID  | Authorization Description|
| ------------- | ------------- |
| AUTH_DEV | Authorization object for developers |
| AUTH_EDIT| Authorization object for content editing |
| AUTH_POST| Authorization object for content building|

Roles Master Table

| Role ID  | Role Description|
| ------------- | ------------- |
| ROLE_ALL| Give full authorization for customer authorization objects |
| ROLE_BUILDER | Give authorization for posting and editing  |

Roles and Authorization Objects Maintenance Table

| Role ID  | Role Description|
| ------------- | ------------- |
| ROLE_ALL|  AUTH_DEV |
| ROLE_ALL| AUTH_POST  |
| ROLE_ALL| AUTH_EDIT  |
| ROLE_BUILDER| AUTH_POST  |
| ROLE_BUILDER| AUTH_EDIT  |

User and Roles Maintenance Table

| User ID  | Role ID|
| ------------- | ------------- |
| user1 | ROLE_BUILDER |


### 3.1.2- Sign In and Login
> Each system user shall sign in to use the software and they need a valid e-mail address to be a member. They shall specify a unique user name and imponderous password to be signed in to the system and keep them to use while logining to the system afterwards. 

### 3.1.3- User Profile
> When users are signed in the system successfully, they shall be guieded to the user profile form page to input their personal data which are:
* gender (mandatory)
* birthday (mandatory)
* location (mandatory)
* area of interests
* GSM
* e-mail (sign in email address wil be shown as default)

User account shall be activated if and only if they fill mandatory inputs.

### 3.1.4- Post
> Only the users who are defined as a content builder in the system shall build a post and share it.
Followings are some sort of input areas which shall be expected to fill by users:
* Category (Academic / Thougth / News / Sales / Advertising etc )
* Title
* Audio
* Video
* Image
* Date-Time (filled with current datetime as default)

Depending on the category of post, some other inputs shall be visible.

### 3.1.5- Edit a Post
> Only the users who are authorized for editing in the system shall edit information on posts.

### 3.1.6- Recommending Topic
> If users fill area of interests information in user profile form page, related topic shall be shown in recommended topic section. 

### 3.1.7- Report
> Users shall be able to report or spam posts or other user profiles that aren't following the [Community Guidelines](https://github.com/merveminadursun/SWE573_2018719048_MinaOgur/wiki/Software-Requirements-Document#331--community-guidelines).

### 3.1.8- Direct Messages
> Users shall be able to send a direct message to another user who allowed to accept the receiving direct messages. A user shall receive a direct messages from people who are not blocked by him/her. 

### 3.1.9- Block User
> Users shall be able to block another users if they do not want to view their posts.   
 

## 3.2- NONFUNCTIONAL REQUIREMENTS
### 3.2.1- Security
* If a customer has logged into our site and the session is idle for more than 10 minutes, automatically shall terminate the users session and log them off the system. 
* Users shallchange the initially assigned login password immediately after the first successful login. Moreover, the initial should never be reused.

### 3.2.2- Performance 
* Timeout duration for responses shall be maximum 3 minutes.

### 3.2.3- Usability
* The UI will be user-friendly and every web component (button, text boxes.. ) will be obvious to define intended use.

### 3.2.4- Frequency/Severity of Failure
* There can be no unhandled exceptions from incorrect user input. 

### 3.2.5- Portability
* The software should be portable. So moving from one OS to other OS does not create any problem and should not take more than 150 person-months.

### 3.2.6- Usability
* The training video about the application should be anough for users to handle basic functionalities of the system.

## 3.3- SYSTEM FEATURES
 ### 3.3.1- Community Guidelines
