## General
| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| settings | \<setting\> \[new value\] | If no new value is specified it will show the current value |

## Twitter
| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| follow | \<Twitter \@name (without \@)\> \<Discord channel id\> | Creates a feed of a Twitter user and will post all new Tweets and retweets in a channel. |
| unfollow | \<Twitter \@name (without \@)\> \<Discord channel id\> | Removes a Twitter user from a channel feed. |

## YouTube
| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| subscribe | \<YouTube channel id\> \<Discord channel id\> \<message\> | Creates a feed of a YouTube channel when it goes live(including premieres), only checks the live status and sends a message in a half hour window from the planned start time |
| unsubscribe | \<YouTube channel id\> \<Discord channel id\> | Removes a YouTube channel from a channel feed |

## Ping lists
| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| createpinglist | \<Discord channel id\> \<reaction emote\> \<list name\> | As a replacement for roles that don't have any permissions attached but only get pinged |
| removepinglist | \<list name\> | Removes an existing list |
| ping | \<Discord channel id\> \<list name\> | Ping all users in a list in the selected channel |

## Misc
| Command | Arguments | Description/notes |
| ------- | --------- | ----------------- |
| autopublish | \<Discord channel id\> | Toggle auto publishing for a announcement/news channel |

## Notes

Command arguments:
- **<>**: required
- **[]**: optional