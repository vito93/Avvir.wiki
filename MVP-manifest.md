# Users
## Registration
For the MVP it is essential to develop a user registration process based on email. The only limitation is that addresses from only some mail services will be allwed. User's email is a permanent field in user info. Additional required permanent info will be defined in further version.
Also in further versions - a "hardware hash" field may be added, making it impossible to register more than one account from this particular device.
## Authentication & Authorization
Main user ID is considered as a generated UIN - User Identification Number. Concept of the generation algorithm is in discussion (as of December 2022).
UIN is a permanent field in user info.
Users should be authenticated by a UIN - Password pair as a minimum. Other options are in discussion (as of December 2022).
## Contact/Friend List
A contact list is formed of user2user "friend"-request (FR). A FR may have one of the 3 statuses: pending, accepted, rejected.
A user may also be blocked/banned by a user if they are added into one's Ban List (BL). A user in one's BL can not send FR to this user.

# Messaging
## User2User
Avvir's main feature - private instant messaging between users. Users may send each other, make replies to each other's, resend messages from other users/groups/channels. User2User messaging should have its own privacy settings. On the privacy settings depends the contact list usage - as a whitelist or as a quick access users list.
## Groups
Users can create groups and add members to them. Members may get one of the 3 roles: Member, Moderator, Owner. The Member role means a user can read/write/comment group messages. The Moderator role gives the user the permission to delete messages, ban users, invite users in case of a private group. The owner has the same permissions as the Moderator role but with the addition of the feature of assigning Moderators/Owners and deleting the group.

Group messages can have comments. 

## Channels
Channel is a "set" of readonly messages. Channel messages can have comments on them. Channels should have their own privacy settings regarding membership and commenting. Channel roles are similar to group roles. The only limitation for the Member role is that user can not post channel messages - only comments, if allowed.

# Architecture elements
MVP implementations implies development of the first versions of the following applications:

* Database - MS SQL Server 2019 (compatibility level 160). Also includes database-side T-SQL logic inside the "api" schema;
* Middleware API service - C#, ASP.NET MVC WebApi 5 or higher. Provides Client2Database interaction;
* Desktop client - C#, WPF. Used by users for messaging;

# MVP Features List
* User registration;
* User authentication;
* User's contact list, consisting of contacts, groups and channels;
* User2User friend requests (FR);
* * Managing user's Ban List;
* * Sending a FR
* * Accepting or rejecting a FR
* Group creation and messaging;
* Group roles management;
* Channel creation and posting;
* Channel roles management;
* Channels posts commenting;
* Searching for contacts, groups or channels.
