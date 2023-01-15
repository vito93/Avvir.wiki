This page contains description of stored procedures divided by schema and feature

| Name | Schema | Feature | Comment |
| -------------- | -------------- | -------------- | -------------- |
| `SaveMessage` | api | Messaging (p2p) | Send messages |
| `SaveContactListRequest` | api | Contact list |  Send friend request |
| `UpdateContactListRequest` | api | Contact list |  Reject or approve friend request |
| `SaveComment` | api | Messaging (channels) | Comment a message |
| `GetChatMessages` | api | Messaging (p2p) | Get p2p chat messages |
| `GetGroupMessages` | api | Messaging (groups) | Get group chat messages |
| `SaveFile` | api | Messaging (common) | Upload a file |
| CreateGroupOrChannel | api | Messaging (groups and channels) | Create or delete group or channel |
| AssignUserRole | api | Messaging (groups and channels) | Assign or revoke user role on a group or a channel |
| CreateUser | api | Users | Creates a user |
| UserConfirm | api | Users | Contains user confirmation logic |
| GetUserToken | api | Users | Used to authenticate users |