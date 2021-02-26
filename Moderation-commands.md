| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| warn | \<user\> \<reason\> | Will never be recorded as a strike |
| mute |  \<user\> \<duration\> \<reason\> | Duration follows combined syntax: 1d, 1month, 1d7h<br/>Gets recorded as strike |
| unmute | \<user\> \<reason\> | This does not revoke the strike |
| kick | \<user> \<reason\> | Will always be recorded as strike |
| ban | \<user\> \<reason\> | Will always be recorded as strike |
| strike | \<user\> \<reason\> | This will automatically apply the next strike tier to the user |
| tosviolation | \<user\> \<reason\> | This will use the TOS Violation severity system, so 2 strikes per violation. Will automatically ban if a person has one or more strikes. |
| filterkick | \<query\> | Kicks the first 25 members it finds with an username fully/partly matching the query |
| massban | "\<reason\>" \<ids\> | Does as it says, massbans users. Reason must be in quotes |
| reason | \<case id\> \<reason\> | Update moderation reason, does not send out DM |
| revoke | \<case id\> \<reason\> | Revoke a strike, will not undo the moderation action |
| modlog | \<user\> | This will also show the total and active strikes |
| note | \<user\> \[add/edit/remove/list\] \[note/note id\] \[note\] | If no action is in the message, it will default to list |

Command arguments:
- **<>**: required
- **[]**: optional