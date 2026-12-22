Levels is a premium feature offered to our Patrons as a way to show our gratitude for helping keep the bot alive.

[![Purple "Get Premium" button with a crown icon that links to the Carl-bot premium page.](_images/premium_button.png)](https://carl.gg/get-premium)

## Level Settings

?> The <b>default rate is 15 - 25 XP</b> per message (the amount cycles through that range; set a fixed amount with `level set_message_xp`). By default a member earns XP from at most <b>one message every 60 seconds</b> (change this with `level rate`). As users level up, the amount of XP required to reach the next level increases significantly.<br>The <b>XP needed to go from level `n` to level `n + 1`</b> is `5 * (n^2) + 50 * n + 100`, where n is the member's current level.<br>The <b>total XP required</b> to reach level `n` is `(5/3)*n^3 + (45/2)*n^2 + (455/6)*n`. <br>To get you started, here are the total XP requirements for the first 10 levels:<br>`Level 1: 100XP (+100)`<br>`Level 2: 255XP (+155)`<br>`Level 3: 475XP (+220)`<br>`Level 4: 770XP (+295)`<br>`Level 5: 1150XP (+380)`<br>`Level 6: 1625XP (+475)`<br>`Level 7: 2205XP (+580)`<br>`Level 8: 2900XP (+695)`<br>`Level 9: 3720XP (+820)`<br>`Level 10: 4675XP (+955)`

![Carl-bot dashboard level configuration page with a level-up message box, an announcement destination dropdown, "Only announce rewards" and "Replace rewards" toggles, and rate limit fields.](_images/level_config.png ":size=75%")

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                 | Example                            | Usage                                                                                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **level config** [choice] [value]<br><span class="user-permissions">Manage Server</span>             | `/level config`                    | Shows the current configuration. Selecting a choice and value lets you edit the color, opacity and accent of your own level card. Color is the color of the XP bar, accent changes the color of the text (both take hex codes such as `FF0000`) and opacity changes the transparency of the overlay (0 is transparent, 1.0 or 100 is opaque). |
| **level set_message_xp** \<choice> [xp]<br><span class="user-permissions">Manage Server</span>       | `/level set_message_xp set 15`     | Sets the amount of XP gained from messages. Value can be from 15 to 100.                                                                                                                                                                                                                         |
| **level add_xp** \<xp> \<member><br><span class="user-permissions">Manage Server</span>              | `/level add_xp 10 @user`           | Adds the specified amount of XP to a user/user ID. Value can be from 1 to 1000.                                                                                                                                                                                                                  |
| **level set_level** \<member> \<level><br><span class="user-permissions">Manage Server</span>        | `/level set_level @user 5`         | Sets the level of a user/user ID. Value can be from 1 to 100.                                                                                                                                                                                                                                    |
| **level blacklist add** [channels] [roles]<br><span class="user-permissions">Manage Server</span>    | `/level blacklist add #welcome`    | Adds roles and/or channels to the blacklist.                                                                                                                                                                                                                                                     |
| **level blacklist remove** [channels] [roles]<br><span class="user-permissions">Manage Server</span> | `/level blacklist remove #welcome` | Removes roles and/or channels from the blacklist.                                                                                                                                                                                                                                                |
| **level mee6import**<br><span class="user-permissions">Manage Server</span>                          | `/level mee6import`                | Import existing Mee6 config. Carl-bot uses the same XP curve as Mee6. This will replace your current XP.                                                                                                                                                                                         |
| **level rate** [rate]<br><span class="user-permissions">Manage Server</span> | `/level rate 5 60` | Changes how often members can gain XP. Type `<messages> <seconds>` into the `rate` option: `5 60` allows XP from 5 messages every 60 seconds. A single number sets only the seconds (1 message per that many seconds). Messages can be 1 - 25 and seconds 5 - 600. Leave it empty to reset to the default of 1 message per 60 seconds. |
| **level reset** \<choice> [user_id]<br><span class="user-permissions">Manage Server</span> | `/level reset all` | `single_user` (with a `user_id`) resets one member's level and XP and can't be undone. `all` resets the entire server and creates a backup you can bring back with `level restore`. |
| **level restore**<br><span class="user-permissions">Manage Server</span>                             | `/level restore`                   | Restores the level and XP of the entire server from the last backup made.                                                                                                                                                                                                                        |
| **level voice_xp** <br><span class="user-permissions">Manage Server</span> | `/level voice_xp` | Toggles voice channel XP on or off. Members in a voice channel with at least one other non-bot member earn 15 XP per minute (or the custom message XP, if set). |

<!-- tab:Mention Commands -->

| Name                                                                                               | Example                             | Usage                                                                                                    |
| -------------------------------------------------------------------------------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **level config**<br><span class="user-permissions">Manage Server</span>                            | `@Carl-bot lvl config`              | Shows the current configuration.                                                                         |
| **level messagexp** [xp]<br><span class="user-permissions">Manage Server</span>                    | `@Carl-bot lvl msgxp 15`            | Sets the amount of XP gained from messages. Resets without a value. Value can be from 15 to 100.         |
| **level addxp** \<xp> \<member><br><span class="user-permissions">Manage Server</span>             | `@Carl-bot lvl addxp 10 @user`      | Adds the specified amount of XP to a user/user ID. Value can be from 1 to 1000.                          |
| **level setlevel** \<level> \<member><br><span class="user-permissions">Manage Server</span>       | `@Carl-bot lvl setlevel 5 @user`    | Sets the level of a user/user ID. Value can be from 1 to 100.                                            |
| **level** [blacklist\|bl] <entities...><br><span class="user-permissions">Manage Server</span>     | `@Carl-bot lvl bl #welcome Muted`   | Blacklists one or more roles and/or channels from gaining xp.                                            |
| **level** [unblacklist\|unbl] <entities...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl unbl #welcome Muted` | Removes one or more roles and/or channels from the blacklist.                                            |
| **level mee6import**<br><span class="user-permissions">Manage Server</span>                        | `@Carl-bot lvl mee6import`          | Import existing Mee6 config. Carl-bot uses the same XP curve as Mee6. This will replace your current XP. |
| **level rate** [rate] [time]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl rate 5 60` | Changes how often members can gain XP: `rate` messages every `time` seconds (1 - 25 messages, 5 - 600 seconds). A single number sets only the seconds. Without values, resets to the default of 1 message per 60 seconds. |
| **level reset** \<member><br><span class="user-permissions">Manage Server</span>                   | `@Carl-bot lvl reset @user`         | Resets the level and XP of the member. This can't be undone.                                             |
| **level resetall**<br><span class="user-permissions">Manage Server</span>                          | `@Carl-bot lvl resetall`            | Resets the level and XP of the entire server but also creates a backup that you can restore.             |
| **level restore**<br><span class="user-permissions">Manage Server</span>                           | `@Carl-bot lvl restore`             | Restores the level and XP of the entire server from the last backup made.                                |
| **level voicexp** <br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl voicexp` | Toggles voice channel XP on or off. Members in a voice channel with at least one other non-bot member earn 15 XP per minute (or the custom message XP, if set). |

<!-- tabs:end -->

## Level Notifications

?> Level ups are only announced once you have set a level up message <b>and</b> a destination (`level channel`, or `level toggle dm` / `level dm` for DMs). The message supports these variables and most of [TagScript](tagstriggers.md): `{user}` (the member's name), `{mention}` (pings the member), `{lvl}` or `{level}` (the new level), `{server}` (server name) and `{channel}` (channel where they leveled up).

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                         | Example                        | Usage                                                                                                           |
| -------------------------------------------------------------------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| **level message** \<choice> [message]<br><span class="user-permissions">Manage Server</span> | `/level message set GG {mention}, you reached level {lvl}!` | `set` sets the level up message. `clear` stops all level up announcements (same as the mention command `level shh`); use `level channel` or `level toggle dm` to turn them back on. |
| **level toggle** \<choice><br><span class="user-permissions">Manage Server</span> | `/level toggle dm` | `dm` sends level up messages to the member's DMs instead of a channel (this does not toggle back; use `level channel` to switch to a channel again). `replace` toggles between rewards stacking and newer rewards replacing earlier ones. |
| **level channel** [destination=current]<br><span class="user-permissions">Manage Server</span> | `/level channel #level-up` | Sets a channel or thread to send level up messages to. Without a channel, level ups are announced in the channel where the member leveled up. |
| **level limit** [limit=1]<br><span class="user-permissions">Manage Server</span> | `/level limit 15` | Only announce level ups at or above this level (1 - 100). |
| **level mod** [mod=1]<br><span class="user-permissions">Manage Server</span> | `/level mod 5` | Only announce level ups if they are evenly divisible by the number (1 - 100). |
| **level rewardonly**<br><span class="user-permissions">Manage Server</span>                  | `/level rewardonly`            | Only announce level ups with associated rank rewards.                                                           |
| **level leaderboard** [page] | `/level leaderboard` | Lists the members based on their XP. |
| **level log** | `/level log` | Shows the last 25 level ups in the server. |

<!-- tab:Mention Commands -->

| Name                                                                                       | Example                           | Usage                                                              |
| ------------------------------------------------------------------------------------------ | --------------------------------- | ------------------------------------------------------------------ |
| **level shh**<br><span class="user-permissions">Manage Server</span>                       | `@Carl-bot lvl shh`               | Bot stops announcing level up messages.                            |
| **level** [message\|fmt] [message]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl message GG {mention}, you reached level {lvl}!` | Sets the level up message. Use without a message to clear it, which stops announcements. |
| **level dm**<br><span class="user-permissions">Manage Server</span>                        | `@Carl-bot lvl dm`                | Makes the bot DM the level up message to the user.                 |
| **level channel** [channel=current]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl channel #level-up` | Sets a channel to send level up messages to.                       |
| **level limit** [number=1]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl limit 15` | Only announce level ups at or above this level (1 - 100). |
| **level mod** [number=1]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl mod 5` | Only announce level ups if they are evenly divisible by the number (1 - 100). |
| **level rewardonly**<br><span class="user-permissions">Manage Server</span>                | `@Carl-bot lvl rewardonly`        | Only announce level ups with associated rank rewards.              |
| **leaderboard** [page]                                                                     | `@Carl-bot leaderboard`           | Lists the members based on their XP.                               |
| **level log** | `@Carl-bot lvl log` | Shows the last 25 level ups in the server. |

<!-- tabs:end -->

## Level Rewards

![Carl-bot dashboard level rewards panel with a role dropdown, a level number field, an Add button, and an empty table of role rewards.](_images/level_rewards.png ":size=75%")

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                    | Example                   | Usage                                                                                                    |
| --------------------------------------------------------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------- |
| **level reward** \<level> [role]<br><span class="user-permissions">Manage Server</span> | `/level reward 10 Member` | Adds a role reward for the specified level (1 - 100). Use without specifying a role to remove the reward at that level. The role must be below both your highest role and the bot's highest role. |

<!-- tab:Mention Commands -->

| Name                                                                                  | Example                          | Usage                                                                                                    |
| ------------------------------------------------------------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **level replace**<br><span class="user-permissions">Manage Server</span>              | `@Carl-bot lvl replace`          | Toggles between rewards being additive or replacing earlier rewards.                                     |
| **level reward** \<lvl> [role]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl reward 10 Member` | Adds a role reward for the specified level (1 - 100). Use without specifying a role to remove the reward at that level. The role must be below both your highest role and the bot's highest role. |

<!-- tabs:end -->

## Level Card

!> In order for the bot to start tracking messages you need to change <i>any</i> setting. As long as `level config` command works, the level system works.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                  | Example                             | Usage                                                                                                                         |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **level member** [member]                                                                             | `/level member @user`               | Displays the rank card for a member.                                                                                          |
| **level background** [attachment] [link] | `/level background attachment:image.png` | Sets the [background](#background) of your level card. Provide either an uploaded image or a link, not both. |
| **level serverbackground** [attachment] [link]<br><span class="user-permissions">Manage Server</span> | `/level serverbackground attachment:image.png` | Sets the default [background](#background) for level cards in your server. Provide either an uploaded image or a link, not both. This won't overwrite individually set backgrounds. |

<!-- tab:Mention Commands -->

| Name                                                                                                  | Example                                          | Usage                                                                                                                         |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| [**levels**\|**lvl**\|**level**\|**lvls**] [member]                                                   | `@Carl-bot level @user`                          | Displays the rank card for a member.                                                                                          |
| **level** [background\|bg] \<link\|attachment> | `@Carl-bot lvl bg https://i.ibb.co/L1n\|<` | Sets the [background](#background) of your level card. |
| **level** [color\|colour] \<color>                                                                    | `@Carl-bot lvl color FF0000`                     | Sets the fill color of the XP bar and the border surrounding your profile picture.                                            |
| **level accent** \<color>                                                                             | `@Carl-bot lvl accent FFFFFF`                    | Sets the color for text, the horizontal bar, and the border surrounding the XP bar.                                           |
| **level** [opacity\|alpha] \<value>                                                                   | `@Carl-bot lvl alpha 0`                          | Sets the opacity of the overlay.<br>0 - Transparent<br>1.0 or 100 - Opaque.                                                   |
| **level** [serverbackground\|serverbg] \<link\|attachment><br><span class="user-permissions">Manage Server</span> | `@Carl-bot lvl serverbg https://i.ibb.co/L1n\|<` | Sets the default [background](#background) for level cards in your server. This won't overwrite individually set backgrounds. |

<!-- tabs:end -->

### Background

Ideal background resolution is `934x282` pixels but if a different resolution is supplied it will be scaled to the ideal width and cropped to fit the height.

Links must point directly to a `.png`, `.jpg` or `.jpeg` file. Some image hosts, including Imgur, block the bot, so upload the image directly or use a host such as postimages.org or ibb.co.

> **Example Level Card:** > ![Example level card showing a circular avatar, the username "Kintark", Rank #1, Level 55, and a teal XP bar at 33% (6.0k/18.0k) over a red-moon background image.](_images/level_card.png)
