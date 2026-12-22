Feeds are a way for you to make announcements and ping a specific role without having to deal with the annoyances and potential abuse from having a mentionable role or manually toggling a role inbetween mentionable and not.

A feed is an association between a role and a channel. When you use the feed announce command, Carl-bot posts your message in the feed's channel and pings the feed's role. The role itself is never changed, so it can stay unmentionable for everyone else.

!> To ping a role that is not mentionable, Carl-bot needs the <span style="color: red;">Mention @everyone, @here, and All Roles</span> permission in the feed's channel. Without it, the message is sent but the role is not pinged.

## Feed Commands

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                         | Example                                       | Usage                                                                                                                 |
| -------------------------------------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **feeds list**<br><span class="user-permissions">Manage Server</span>                        | `/feeds list`                                 | Lists all the feeds that have been set up in the server.                                                              |
| **feeds create** \<name> \<role><br><span class="user-permissions">Manage Server</span>      | `/feeds create got @game of thrones`          | Creates a feed in the channel the command is used in with a specific name and a specific role that will be mentioned. |
| **feeds announce** \<name> \<content><br><span class="user-permissions">Manage Server</span> | `/feeds announce got Hey guys, everyone dies` | Makes an announcement to the specified feed.                                                                          |
| **feeds delete** \<name><br><span class="user-permissions">Manage Server</span>              | `/feeds delete got`                           | Deletes a feed.                                                                                                       |
| **feeds clear**<br><span class="user-permissions">Manage Server</span>                       | `/feeds clear`                                | Deletes all feeds from the server.                                                                                     |
| **feeds move** \<name> \<channel><br><span class="user-permissions">Manage Server</span>     | `/feeds move got #tv-shows`                   | Moves a feed to a specified channel.                                                                                  |

<!-- tab:Mention Commands -->

| Name                                                                                         | Example                                                | Usage                                                                                                                 |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| [**feed**\|**feeds**]<br><span class="user-permissions">Manage Server</span>                 | `@Carl-bot feeds`                                      | Lists all the feeds that have been set up in the server.                                                              |
| **feeds create** \<name> \<role><br><span class="user-permissions">Manage Server</span>      | `@Carl-bot feeds create got @game of thrones`          | Creates a feed in the channel the command is used in with a specific name and a specific role that will be mentioned. |
| **feeds announce** \<name> \<content><br><span class="user-permissions">Manage Server</span> | `@Carl-bot feeds announce got Hey guys, everyone dies` | Makes an announcement to the specified feed.                                                                          |
| **feeds** [delete/del/remove] \<name><br><span class="user-permissions">Manage Server</span> | `@Carl-bot feeds del got`                              | Deletes a feed.                                                                                                       |
| **announce** \<name> \<content><br><span class="user-permissions">Manage Server</span> | `@Carl-bot announce got Hey guys, everyone dies` | Shortcut for **feeds announce**. |
| **feeds clear**<br><span class="user-permissions">Manage Server</span>                       | `@Carl-bot feeds clear`                                | Deletes all feeds from the server.                                                                                     |
| **feeds move** \<name> \<channel><br><span class="user-permissions">Manage Server</span>     | `@Carl-bot feeds move got #tv-shows`                   | Moves a feed to a specified channel.                                                                                  |

<!-- tabs:end -->

## Autofeeds

Automatic feeds can be seen as group reminders, and they share a lot of functionality with reminders.

?> Timezones suck, use the [Dashboard](https://carl.gg) to create autofeeds with your local timezone.

![The Create Autofeed form on the Carl-bot dashboard, with fields for channel, message, embed builder, date in your local time zone, role to mention and a repeat interval.](_images/create_autofeed.png ":size=75%")

?> **Limits**<br>- The shortest repeat interval is 1 hour.<br>- A server can send at most 2 autofeeds per minute. Extra autofeeds due in the same minute are skipped.<br>- On non-premium servers, each autofeed may be delayed by up to 2 minutes.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                         | Example                                                        | Usage                                                                             |
| ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **feeds autofeeds list**<br><span class="user-permissions">Manage Server</span>                              | `/feeds autofeeds list`                                        | Lists all autofeeds that have been set up in the server.                          |
| **feeds autofeeds create** \<role> \<when> \<message><br><span class="user-permissions">Manage Server</span> | `/feeds autofeeds create @FF 18h The servers have been reset.` | Autofeeds that will ping the role specified each time they run.                   |
| **feeds autofeeds everyone** \<duration> \<message><br><span class="user-permissions">Manage Server</span><br><span class="user-permissions">Mention Everyone</span> | `/feeds autofeeds everyone 24h Good morning` | Creates an autofeed that pings @everyone. |
| **feeds autofeeds here** \<duration> \<message><br><span class="user-permissions">Manage Server</span><br><span class="user-permissions">Mention Everyone</span> | `/feeds autofeeds here 24h Good morning` | Creates an autofeed that pings @here. |
| **feeds autofeeds silent** \<duration> \<message><br><span class="user-permissions">Manage Server</span> | `/feeds autofeeds silent 2h Vote for Carl-bot on Top.gg` | Autofeeds that won't ping any role each time they run. |
| **feeds autofeeds silence** \<id><br><span class="user-permissions">Manage Server</span>                     | `/feeds autofeeds silence 37`                                  | Silences an already existing autofeed.                                            |
| **feeds autofeeds repeat** \<id> \<when><br><span class="user-permissions">Manage Server</span>              | `/feeds autofeeds repeat 13 24h`                               | Marks an autofeed to be repeated. This keeps going until you delete the autofeed. |
| **feeds autofeeds delete** \<id><br><span class="user-permissions">Manage Server</span>                      | `/feeds autofeeds delete 77`                                   | Removes an autofeed.                                                              |
| **feeds autofeeds clear**<br><span class="user-permissions">Manage Server</span>                             | `/feeds autofeeds clear`                                       | Removes all autofeeds.                                                            |
| **feeds autofeeds move** \<id> \<channel><br><span class="user-permissions">Manage Server</span>             | `/feeds autofeeds move 73 #general`                            | Moves an autofeed to the specified channel.                                       |

<!-- tab:Mention Commands -->

| Name                                                                                                   | Example                                                                | Usage                                                                             |
| ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [**autofeed**\|**autofeeds**\|**af**]<br><span class="user-permissions">Manage Server</span>           | `@Carl-bot af`                                                         | Lists all autofeeds that have been set up in the server.                          |
| **autofeeds create** \<role> \<time> \<message><br><span class="user-permissions">Manage Server</span> | `@Carl-bot af create "Final Fantasy" 18h The servers have been reset.` | Autofeeds that will ping the role specified each time they run.                   |
| **autofeeds silent** \<time> \<message><br><span class="user-permissions">Manage Server</span>         | `@Carl-bot af silent 2h Vote for Carl-bot on Top.gg`                   | Autofeeds that won't ping any role each time they run.                            |
| **autofeeds everyone** \<time> \<message><br><span class="user-permissions">Manage Server</span><br><span class="user-permissions">Mention Everyone</span> | `@Carl-bot af everyone 24h Good morning` | Creates an autofeed that pings @everyone. |
| **autofeeds here** \<time> \<message><br><span class="user-permissions">Manage Server</span><br><span class="user-permissions">Mention Everyone</span> | `@Carl-bot af here 24h Good morning` | Creates an autofeed that pings @here. |
| **autofeeds silence** \<id><br><span class="user-permissions">Manage Server</span>                     | `@Carl-bot af silence 37`                                              | Silences an already existing autofeed.                                            |
| **autofeeds repeat** \<id> \<time><br><span class="user-permissions">Manage Server</span>              | `@Carl-bot af repeat 13 24h`                                           | Marks an autofeed to be repeated. This keeps going until you delete the autofeed. |
| **autofeeds remove** \<id><br><span class="user-permissions">Manage Server</span>                      | `@Carl-bot af remove 77`                                               | Removes an autofeed.                                                              |
| **autofeeds clear**<br><span class="user-permissions">Manage Server</span>                             | `@Carl-bot af clear`                                                   | Removes all autofeeds.                                                            |
| **autofeeds move** \<id> \<channel><br><span class="user-permissions">Manage Server</span>             | `@Carl-bot af move 73 #general`                                        | Moves an autofeed to the specified channel.                                       |

<!-- tabs:end -->

### Variables

These variables can be used in the message that is sent through an autofeed:

- `{server}` - Server name
- `{channel}` - Channel name
- `{unix}` - Unix time
