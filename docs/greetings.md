?> We recommend using the [Dashboard](https://carl.gg) as it allows for easier setup and embeds.

![Carl-bot dashboard greetings page with four message boxes, each with an embed builder: Ban message, Welcome message, Leave message and DM on join.](_images/welcome_settings.png ":size=75%")

### Variables

Supports the following variables:

- `{mention}` - Pings the user
- `{user}` - Display name of the user (their server nickname if they have one)
- `{server}` - Name of the server
- `{user(id)}` - ID of the user
- `{user(name)}` - Username of the user
- `{user(avatar)}` or `{avatar}` - Link to the user's avatar
- `{user(proper)}` - Username of the user. Bots and accounts that still have a discriminator show it too (Carl-bot#1536)
- `{server(members)}` or `{members}` - Number of members in the server (after the event has happened). Use `{ord:{server(members)}}` to turn 8102 into 8,102nd etc
- `{server(id)}`, `{server(icon)}`, `{server(owner)}` - ID, icon link and owner of the server
- `{random: separated ~ by ~ tilde}` - Random string from list. It first checks for `~` as separator and if it's not present, it checks for `,`.
- `{math: 1 + 1}` - Calculate stuff

### Welcome Messages

Carl-bot can send welcome messages to a channel when a user joins the server. You can also DM the user upon joining.

![Carl-bot dashboard welcome channel picker with a list of useful variables such as {mention}, {server}, {user(proper)} and {server(members)}.](_images/welcome_channel.png ":size=75%")

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                            | Example                               | Usage                                                              |
| ----------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------ |
| **greetings welcome_channel** \<channel><br><span class="user-permissions">Manage Server</span> | `/greetings welcome_channel #welcome` | Sets the text channel where welcome messages will be sent. Threads are not supported. |
| **greetings welcome** \<message><br><span class="user-permissions">Manage Server</span>         | `/greetings welcome Welcome`          | Sets up a welcome message that will be sent when a new user joins. |
| **greetings joindm** [message]<br><span class="user-permissions">Manage Server</span>           | `/greetings joindm Welcome`           | DMs the user upon joining your server.                             |

<!-- tab:Mention Commands -->

| Name                                                                                                            | Example                          | Usage                                                                |
| --------------------------------------------------------------------------------------------------------------- | -------------------------------- | -------------------------------------------------------------------- |
| **set welcome** [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot set welcome #welcome` | Sets the text channel where welcome notification messages will be posted. Use without a channel to remove it. |
| [**welcome**\|**greet**] [text]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot welcome Welcome` | Sets up a welcome message that will be sent when a new user joins. Use without text to remove it. |
| [**dmjoin**\|**pmjoin**\|**joindm**\|**joinpm**] [text]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot joindm Welcome` | DMs the user upon joining your server. Use without text to remove it. |

<!-- tabs:end -->

### Leave Messages

Carl-bot can send leave messages to a channel when a user leaves the server.

?> Leave and ban messages are posted in the farewell channel. Setting a separate farewell channel is a [Premium](https://carl.gg/get-premium) feature; without Premium, or if no farewell channel is set, leave and ban messages are posted in the welcome channel.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                             | Example                                 | Usage                                                                                                            |
| ------------------------------------------------------------------------------------------------ | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **greetings farewell_channel** \<channel><br><span class="user-permissions">Manage Server</span> | `/greetings farewell_channel #farewell` | Sets the text channel where farewell and ban messages will be sent. Threads are not supported. This is a [Premium](https://carl.gg/get-premium) command. |
| **greetings farewell** [message]<br><span class="user-permissions">Manage Server</span> | `/greetings farewell Goodbye` | Sets up a leave message that will be sent when a user leaves the server. Use without a message to remove it. |

<!-- tab:Mention Commands -->

| Name                                                                                     | Example                            | Usage                                                                                                                                   |
| ---------------------------------------------------------------------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **set farewell** [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot set farewell #farewell` | Sets the text channel where leave and banmsg notification messages will be posted. Use without a channel to remove it. This is a [Premium](https://carl.gg/get-premium) command. |
| [**leave**\|**farewell**] [text]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot leave Goodbye` | Sets up a leave message that will be sent when a user leaves the server. Use without text to remove it. |

<!-- tabs:end -->

### Ban Messages

Ban messages are sent when a user is banned from the server. They are posted in the same channel as leave messages.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                      | Example                                   | Usage                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------- |
| **greetings banmessage** [message]<br><span class="user-permissions">Manage Server</span> | `/greetings banmessage {user} got banned` | Sets up a ban message that will be sent when a user gets banned. Use without a message to remove it. |

<!-- tab:Mention Commands -->

| Name                                                                      | Example                              | Usage                                                               |
| ------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------- |
| [**banmsg**\|**banmessage**] [text]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot banmsg {user} got banned` | Sets up a ban message that will be sent when a user gets banned. Use without text to remove it. |

<!-- tabs:end -->

### Birthday Messages

Birthday messages are sent when a user has their birthday. Members can set their birthdays and you can set a channel for the birthday messages to be sent in. Birthday messages are sent at 12:00 AM UTC on the user's birthday. [Premium](https://carl.gg/get-premium)
servers can customize the birthday message, delivery time, and assign a birthday role.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                        | Example                        | Usage                                                                                                                                                             |
| ------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **birthday view** [member] | `/birthday view @user` | View a user's birthday. Shows your own if no member is given. |
| **birthday set** \<birthday=DD/MM> [member] | `/birthday set 01/01` | Set your birthday. A birthday channel must be set first. Member option can be specified to set another user's birthday (Requires <span class="user-permissions">Manage Server</span> permission). |
| **birthday remove** \<member><br><span class="user-permissions">Manage Server</span> | `/birthday remove @user` | Remove a member's birthday. Members can remove their own birthday with the mention command. |
| **birthday channel** \<channel><br><span class="user-permissions">Manage Server</span> | `/birthday channel #birthdays` | Set the channel where birthday announcements will be posted. To disable announcements, use the mention command without a channel. |
| **birthday config**<br><span class="user-permissions">Manage Server</span> | `/birthday config` | Display the current birthday configuration for the server. |
| **birthday list**                           | `/birthday list`               | Shows every birthday currently set on the server.                                                                                                                 |

<!-- tab:Mention Commands -->

| Name                                        | Example                                 | Usage                                                                                                                                                             |
| ------------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **birthday** [member]                       | `@Carl-bot birthday @user`              | View a user's birthday.                                                                                                                                           |
| **birthday set** \<birthday=DD/MM> [member] | `@Carl-bot birthday set 01/01` | Set your birthday. Member option can be specified to set another user's birthday (Requires <span class="user-permissions">Manage Server</span> permission). |
| **birthday remove** [member]                | `@Carl-bot birthday remove`             | Remove your birthday. Member option can be specified to remove another user's birthday (Requires <span class="user-permissions">Manage Server</span> permission). |
| **birthday channel** [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot birthday channel #birthdays` | Set the channel where birthday announcements will be posted. If no channel is provided, birthday announcements will be disabled. |
| **birthday config**<br><span class="user-permissions">Manage Server</span> | `@Carl-bot birthday config` | Display the current birthday configuration for the server. |
| **birthday list**                           | `@Carl-bot birthday list`               | Shows every birthday currently set on the server.                                                                                                                 |

<!-- tabs:end -->

### Testing Messages

To test your welcome, leave, ban and join DM messages, you can use the following commands. This shows a status summary of your setup, then sends the welcome, farewell, ban and join DM messages to the channel you use this command in. The bot needs the Embed Links permission in that channel.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                           | Example                | Usage                                             |
| ------------------------------------------------------------------------------ | ---------------------- | ------------------------------------------------- |
| **greetings testgreet**<br><span class="user-permissions">Manage Server</span> | `/greetings testgreet` | Shows a setup summary and sends a welcome, farewell, banmsg and join DM message for testing. |

<!-- tab:Mention Commands -->

| Name                                                                 | Example               | Usage                                             |
| -------------------------------------------------------------------- | --------------------- | ------------------------------------------------- |
| **testgreet**<br><span class="user-permissions">Manage Server</span> | `@Carl-bot testgreet` | Shows a setup summary and sends a welcome, farewell, banmsg and join DM message for testing. |

<!-- tabs:end -->
