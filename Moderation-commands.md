| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| warn | \<user\> \<reason\> | Will never be recorded as a strike |
| mute |  \<user\> \<duration\> \<reason\> | Duration follows combined syntax: 1d, 1month, 1d7h<br/>Gets recorded as strike |
| unmute | \<user\> \<reason\> | This will also revoke the strike |
| kick | \<user> \<reason\> | Will always be recorded as strike |
| ban | \<user\> \<reason\> | Will always be recorded as strike |
| strike | \<user\> \<reason\> | This will automatically apply the next strike tier to the user |
| revoke | \<case id\> \<reason\> | Revoke a strike, will not undo the moderation action |
| modlog | \<user\> | This will also show the total and active strikes |
| note | \<user\> \[add/remove/list\] \[note/note id\] | If no action is in the message, it will default to list |

Command arguments:
- **<>**: required
- **[]**: optional