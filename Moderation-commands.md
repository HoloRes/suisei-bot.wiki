# THESE COMMANDS ARE NOT ADDED YET

| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| warn | \<user\> \<reason\> | Will never be recorded as a strike |
| mute |  \<user\> \[duration\] \<reason\> | Duration follows combined syntax: 1d, 1month, 1d7h |
| hardmute |  \<user\> \<duration\> \<reason\> | A hardmute will remove **ALL** roles from the user to ensure the mute works correctly. It will re-add the roles when the mute expires. | 
| unmute | \<user\> \[reason\] | This will also revoke the strike |
| kick | \<user> <reason> | Will always be recorded as strike |
| ban | \<user\> \<reason\> | Will always be recorded as strike |
| unban | \<user\> \[reason\] | This will also revoke the strike |
| strike | \<user\> \<reason\> | This will automatically apply the next strike tier to the user |
| revoke | \<case id\> \[reason\] | Revoke a strike, will not undo the moderation action |
| modlogs | \<user\> | - |
| setnote | \<user\> \<note\> | - |
| notes | \<user\> | - |
| delnote | \<user\> \<note id\> | - |

Command arguments:
- **<>**: required
- **[]**: optional