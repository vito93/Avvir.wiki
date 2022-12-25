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

