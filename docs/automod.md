?> It is highly recommended to use the **[Dashboard](https://carl.gg)** for setting up automod.

![The Automod General Settings page on the Carl-bot dashboard, with fields for the log channel, drama channel, muterole, whitelisted channels and roles, media-only channels, and a "Delete scary files" toggle.](_images/automod.png ":size=75%")

## General Settings

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                      | Example                                   | Usage                                                                                                                                          |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **automod server**<br><span class="user-permissions">Manage Server</span>                                 | `/automod server`                         | Shows an overview of the current automod settings.                                                                                             |
| **automod drama** [channel]<br><span class="user-permissions">Manage Server</span> | `/automod drama #drama` | This is a [Premium](https://carl.gg/get-premium) command.<br>Set the channel where mods can act on rule breakers using the buttons on each drama alert. Messages are sent here by the `defer` punishment. Leave the channel empty to remove it. Threads are not supported. |
| **automod log** [channel]<br><span class="user-permissions">Manage Server</span> | `/automod log #automod` | Set the channel where the logs for automatic moderation actions go. Leave the channel empty to remove it (logs then go to your modlog channel). |
| **automod media** <channels...><br><span class="user-permissions">Manage Server</span>                    | `/automod media #show-off` | Set the channel(s) where only posting images/links is allowed.                                                                                 |
| **automod unmedia** <channels...><br><span class="user-permissions">Manage Server</span>                  | `/automod unmedia #show-off` | Removes the media-only restriction from one or more channels.                                                                                  |
| **automod whitelist channels** <choice> <channels><br><span class="user-permissions">Manage Server</span> | `/automod whitelist channels add #admins` | Add or remove channels or categories from the automod whitelist. Automod ignores messages posted in them. |
| **automod whitelist roles** <choice> <roles><br><span class="user-permissions">Manage Server</span>       | `/automod whitelist roles add mods`       | Add or remove roles from the automod whitelist. Automod ignores messages from members with these roles. |
| **automod deletefiles**<br><span class="user-permissions">Manage Server</span>                            | `/automod deletefiles`                    | Toggles deleting unsafe files. Safe formats include png, jpg, jpeg, gif, svg, bmp, tif, webp, webm, mp4, mov, pdf, txt, mp3, flac, wav and ogg.     |

<!-- tab:Mention Commands -->

| Name                                                                                                    | Example                              | Usage                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [**am**\|**automod**]<br><span class="user-permissions">Manage Server</span>                            | `@Carl-bot am`                       | Shows an overview of the current automod settings.                                                                                             |
| **automod** [drama\|dc\|dramaalert] [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot am drama #drama` | This is a [Premium](https://carl.gg/get-premium) command.<br>Set the channel where mods can act on rule breakers using the buttons on each drama alert. Messages are sent here by the `defer` punishment. Leave the channel empty to remove it. Threads are not supported. |
| **automod log** [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot am log #automod` | Set the channel where the logs for automatic moderation actions go. Leave the channel empty to remove it (logs then go to your modlog channel). |
| **automod** [media\|mo] <channels...><br><span class="user-permissions">Manage Server</span>            | `@Carl-bot am mo #show-off`          | Set the channel(s) where only posting images/links is allowed.                                                                                 |
| **automod** [unmedia\|umo\|unmo] <channels...><br><span class="user-permissions">Manage Server</span>   | `@Carl-bot am umo #show-off`         | Removes the media-only restriction from one or more channels.                                                                                  |
| **automod** [whitelist\|wl\|ignore] <roles/channels><br><span class="user-permissions">Manage Server</span> | `@Carl-bot am wl mods #admin-chat` | Whitelists roles, channels and/or categories so that the automod ignores messages posted in/by them. |
| **automod** [unwhitelist\|unwl\|uwl\|unignore] <roles/channels><br><span class="user-permissions">Manage Server</span> | `@Carl-bot am unwl mods #admin-chat` | Removes roles, channels and/or categories from the automod whitelist. |
| **deletefiles**<br><span class="user-permissions">Manage Server</span>                                  | `@Carl-bot deletefiles`              | Toggles deleting unsafe files. Safe formats include png, jpg, jpeg, gif, svg, bmp, tif, webp, webm, mp4, mov, pdf, txt, mp3, flac, wav and ogg.     |

<!-- tabs:end -->

!> Members with **Manage Server** (or Administrator) are always immune to automod, as are whitelisted roles and channels. Use an account without these permissions when testing your settings. Carl-bot also can't punish a member whose highest role is equal to or above its own.

### Punishments

The punishments available are:

- **delete** - Deletes the message.
- **warn** - Warns the offender.
- **tempmute <duration>** - Temporarily mutes for the duration specified.
- **mute** - Mute for indefinite duration.
- **timeout <duration>** - Times out the offender for the duration specified. A duration is required. Without one the timeout has no effect.
- **kick** - Kicks the offender.
- **tempban <duration>** - Temporarily bans the offender for the duration specified.
- **ban** - Bans the offender.
- **defer** - Sends the message to the [drama channel](#general-settings) so mods can decide what to do. This is a [Premium](https://carl.gg/get-premium) punishment. It can't be used for message spam (slowmode) or the warn threshold.
- **message** - Sends a message to the channel warning the member.
- **dm/pm** - Sends a private message to the offender.

?> Input the duration in this format `3h42m`. A number without a unit is read as minutes.

?> You can add more than one punishment by separating them with commas, for example `delete, warn, tempmute 20m`. Only **one** of `mute`, `tempmute`, `timeout`, `kick`, `tempban` and `ban` can be used in the same punishment, and one duration applies to all of them.

?> Running a punishment command with no punishments clears it, and that rule then takes no action. There is no default punishment.

## Warn Threshold

Warns do not automatically expire. Managing warns is detailed on the [Moderation](moderation) page. The warn threshold determines how Carl-bot reacts when a user receives a new warning and their total number of warnings reaches a limit. Unless a user's warnings are reset or reduced manually, this punishment will trigger each time a user receives a new warning while their total number of warnings is at or above your server's set limit. The limit must be between 2 and 32767. Run the command without a limit to turn it off.

?> Only `mute`, `tempmute`, `timeout`, `kick`, `tempban` and `ban` take effect for the warn threshold. `delete`, `warn`, `message` and `dm` are ignored, and `defer` is not allowed.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                           | Example                    | Usage                                                |
| ---------------------------------------------------------------------------------------------- | -------------------------- | ---------------------------------------------------- |
| **automod threshold** [limit]<br><span class="user-permissions">Manage Server</span> | `/automod threshold 5` | Sets the warn threshold for a punishment to be made. Leave the limit empty to turn it off. |
| **automod warnpunishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod warnpunishment kick` | Sets the punishment for hitting the threshold. |

<!-- tab:Mention Commands -->

| Name                                                                                                 | Example                | Usage                                                |
| ---------------------------------------------------------------------------------------------------- | ---------------------- | ---------------------------------------------------- |
| **automod** [warn\|threshold] [limit]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot am warn 5` | Sets the warn threshold for a punishment to be made. Leave the limit empty to turn it off. |
| **automod** [warnpunishment\|warnpunish\|wp] <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot am wp kick` | Sets the punishment for hitting the threshold.       |

<!-- tabs:end -->

## Spam Settings

?> All spam settings apply to the whole server. Rates are entered as `<amount> <seconds>`: the amount is capped at 100, and amount × seconds can't be more than 100000. A rule triggers as soon as a member reaches the amount within the time.

<!-- tabs:start -->

<!-- tab:Message -->

Message spam will not be active without setting a rate limit of at least 1+ messages in 1+ seconds first.

!> If the `message` punishment is included (for any automod rule), the bot also deletes the message that triggered automod, even if the punishment doesn't include `delete`. The warning message is deleted after 5 seconds.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                    | Example                                             | Usage                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **automod slowmode set** \<rate><br><span class="user-permissions">Manage Server</span>                 | `/automod slowmode set 5 25`                        | Sets the server-wide message rate limit. If you want the rate to be X messages in Y time then input `x y`. If only one value is supplied then it sets it as 1 message every supplied value. |
| **automod slowmode disable**<br><span class="user-permissions">Manage Server</span>                     | `/automod slowmode disable`                         | Disables the message rate limit. |
| **automod slowmode punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod slowmode punishment delete, tempmute 20m` | Sets the punishment(s) for hitting the rate limit.                                                                                                                                       |

<!-- tab:Mention Commands -->

| Name                                                                                                         | Example                                     | Usage                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [**slowmode**\|**sm**] [rate] [per]<br><span class="user-permissions">Manage Server</span>                   | `@Carl-bot slowmode 5 25`                   | Rate is the number of messages you can send per timeframe. Per is the timeframe. If you only supply one value, it sets that value as the per. (1/x) Leave both empty to disable. |
| **slowmode** [punishment\|punish\|p] <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot slowmode p delete, tempmute 20m` | Sets the punishment(s) for hitting the rate limit.                                                                                                  |

<!-- tabs:end -->

<!-- tab:Attachments -->

Attachmentspam will not be active without setting a rate limit of at least 1+ files in 1+ seconds first.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                          | Example                                          | Usage                                                                            |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------- |
| **automod attachmentspam set** \<rate><br><span class="user-permissions">Manage Server</span>                 | `/automod attachmentspam set 3 5`                | Rate limits the number of attachments a member can post in a specific timeframe. |
| **automod attachmentspam disable**<br><span class="user-permissions">Manage Server</span>                     | `/automod attachmentspam disable`                | Disables attachmentspam. |
| **automod attachmentspam punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod attachmentspam punishment delete, mute` | Sets the punishment(s) for hitting the rate limit.                               |

<!-- tab:Mention Commands -->

| Name                                                                                                  | Example                                  | Usage                                                                                                    |
| ----------------------------------------------------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **attachmentspam** [rate] [per=1]<br><span class="user-permissions">Manage Server</span>              | `@Carl-bot attachmentspam 3 5`           | Rate limits the number of attachments a member can post in a specific timeframe. Leave blank to disable. |
| **attachmentspam punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot attachmentspam p delete, mute` | Sets the punishment(s) for hitting the rate limit.                                                       |

<!-- tabs:end -->

<!-- tab:Mentions -->

Mentionspam will not be active without setting a rate limit of at least 1+ mentions in 1+ seconds first.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                            | Example                                       | Usage                                                        |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------ |
| **automod mentionspam set** \<rate><br><span class="user-permissions">Manage Server</span>                      | `/automod mentionspam set 25 5`               | Enables the bot to automatically punish the mentionspammers. |
| **automod mentionspam disable**<br><span class="user-permissions">Manage Server</span>                          | `/automod mentionspam disable`                | Disables mentionspam. |
| **automod mentionspam punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod mentionspam punishment tempban 24h` | Sets the punishment(s) for hitting the rate limit.           |

<!-- tab:Mention Commands -->

| Name                                                                                                    | Example                               | Usage                                                        |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| **mentionspam** [rate] [per=1]<br><span class="user-permissions">Manage Server</span>                   | `@Carl-bot mentionspam 25 5`          | Enables the bot to automatically punish the mentionspammers. |
| **mentionspam punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot mentionspam p tempban 24h` | Sets the punishment(s) for hitting the rate limit.           |

<!-- tabs:end -->

<!-- tab:Links -->

Linkspam will not be active without setting a rate limit of at least 1+ links in 1+ seconds first.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                           | Example                                                     | Usage                                                                 |
| -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------- |
| **automod linkspam server**<br><span class="user-permissions">Manage Server</span>                             | `/automod linkspam server`                                  | Shows the linkspam settings.                                          |
| **automod linkspam rate** \<rate><br><span class="user-permissions">Manage Server</span>                       | `/automod linkspam rate 1 1`                                | Sets the link rate limit. Use the example command to block all links. |
| **automod linkspam punishment** <punishments...><br><span class="user-permissions">Manage Server</span>        | `/automod linkspam punishment delete, mute`          | Sets the punishment(s) for hitting the rate limit.                    |
| **automod linkspam blacklist** [add\|remove] <links...><br><span class="user-permissions">Manage Server</span> | `/automod linkspam blacklist add reddit.com twitter.com`    | Adds or removes link(s) to/from the linkspam blacklist.               |
| **automod linkspam whitelist** [add\|remove] <links...><br><span class="user-permissions">Manage Server</span> | `/automod linkspam whitelist remove reddit.com twitter.com` | Adds or removes link(s) to/from the linkspam whitelist.               |
| **automod linkspam clear** [blacklist\|whitelist]<br><span class="user-permissions">Manage Server</span>       | `/automod linkspam clear blacklist`                         | Clears the blacklist or the whitelist.                                |
| **automod linkspam block**<br><span class="user-permissions">Manage Server</span>                              | `/automod linkspam block`                                   | Punish all non-whitelisted links.                                     |
| **automod linkspam off**<br><span class="user-permissions">Manage Server</span>                                | `/automod linkspam off`                                     | Punish only blacklisted links.                                        |
| **automod linkspam norole**<br><span class="user-permissions">Manage Server</span>                             | `/automod linkspam norole`                                  | Punish only those without roles.                                      |

<!-- tab:Mention Commands -->

| Name                                                                                            | Example                                          | Usage                                                                 |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------------------------------------- |
| **linkspam**<br><span class="user-permissions">Manage Server</span>                             | `@Carl-bot linkspam`                             | Shows the current settings.                                           |
| **linkspam** \<rate> [per=1]<br><span class="user-permissions">Manage Server</span>             | `@Carl-bot linkspam 1 1`                         | Sets the link rate limit. Use the example command to block all links. |
| **linkspam punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot linkspam p delete, mute` | Sets the punishment(s) for hitting the rate limit.                    |
| **linkspam bl** <links...><br><span class="user-permissions">Manage Server</span>               | `@Carl-bot linkspam bl reddit.com twitter.com`   | Blacklists one or more links.                                         |
| **linkspam wl** <links...><br><span class="user-permissions">Manage Server</span>               | `@Carl-bot linkspam wl reddit.com twitter.com`   | Whitelists one or more links.                                         |
| **linkspam unbl** <links...><br><span class="user-permissions">Manage Server</span>             | `@Carl-bot linkspam unbl reddit.com twitter.com` | Removes one or more links from the blacklist.                         |
| **linkspam unwl** <links...><br><span class="user-permissions">Manage Server</span>             | `@Carl-bot linkspam unwl reddit.com twitter.com` | Removes one or more links from the whitelist.                         |
| **linkspam clearbl**<br><span class="user-permissions">Manage Server</span>                     | `@Carl-bot linkspam clearbl`                     | Clears the blacklist.                                                 |
| **linkspam clearwl**<br><span class="user-permissions">Manage Server</span>                     | `@Carl-bot linkspam clearwl`                     | Clears the whitelist.                                                 |
| **linkspam** [block\|on]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot linkspam block`                       | Punish all non-whitelisted links.                                     |
| **linkspam off**<br><span class="user-permissions">Manage Server</span>                         | `@Carl-bot linkspam off`                         | Punish only blacklisted links.                                        |
| **linkspam norole**<br><span class="user-permissions">Manage Server</span>                      | `@Carl-bot linkspam norole`                      | Punish only those without roles.                                      |

<!-- tabs:end -->

<!-- tab:Invites -->

You can enable and disable this feature through the dashboard. Any invite to another server is punished. In norole mode, any invite posted by a member without roles is punished instead.

!> Carl-bot needs the **Manage Server** permission to check which invites belong to your server. Without it, invitespam does nothing.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                      | Example                                                       | Usage                                              |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| **automod invitespam server**<br><span class="user-permissions">Manage Server</span>                      | `/automod invitespam server`                                  | Shows the invitespam settings.                     |
| **automod invitespam punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod invitespam punishment delete, warn, message` | Sets the punishment(s) for posting invites. |
| **automod invitespam norole**<br><span class="user-permissions">Manage Server</span>                      | `/automod invitespam norole` | Toggles norole mode: when on, only members without roles are punished for posting invites. |

<!-- tab:Mention Commands -->

| Name                                                                                              | Example                                                        | Usage                                              |
| ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------- |
| **invitespam**<br><span class="user-permissions">Manage Server</span>                             | `@Carl-bot invitespam`                                         | Shows the invitespam settings.                     |
| **invitespam punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot invitespam punishment delete, warn, message` | Sets the punishment(s) for posting invites. |
| **invitespam norole**<br><span class="user-permissions">Manage Server</span>                      | `@Carl-bot invitespam norole` | Toggles norole mode: when on, only members without roles are punished for posting invites. |

<!-- tabs:end -->

<!-- tab:Bad Words -->

Bad words detection is case insensitive, looks for substrings and ignores the characters `'`, `` ` ``, `´`, `"`, `*`, `_`, `-` and `~`. Use "double quotes" to censor a phrase with spaces. Censoring `boat` would cause Carl-bot to punish any user that said `fredboat`.

?> **Limit**<br>200 Entries

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                                | Example                                          | Usage                                                                    |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------ |
| **automod censor server**<br><span class="user-permissions">Manage Server</span>                                    | `/automod censor server`                         | View censor settings for server.                                         |
| **automod censor words** [add\|remove] <words...><br><span class="user-permissions">Manage Server</span>            | `/automod censor words add boat`                 | Adds or removes one or more words to/from the list of blacklisted words. |
| **automod censor display**<br><span class="user-permissions">Manage Server</span>                                   | `/automod censor display`                        | Lists all censored words.                                                |
| **automod censor clear**<br><span class="user-permissions">Manage Server</span>                                     | `/automod censor clear`                          | Clears all censored words.                                               |
| **automod censor punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod censor punishment delete, mute` | Sets the punishment(s) for bad words.                                    |

<!-- tab:Mention Commands -->

| Name                                                                                                        | Example                                           | Usage                                                    |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------- |
| **censor** <words...><br><span class="user-permissions">Manage Server</span>                                | `@Carl-bot censor boat`                           | Adds one or more words to the list of blacklisted words. |
| **censor add** <words...><br><span class="user-permissions">Manage Server</span>                            | `@Carl-bot censor add boat`                       | Same as above.                                           |
| **censor remove** <words...><br><span class="user-permissions">Manage Server</span>                         | `@Carl-bot censor remove boat`                    | Removes a word from the blacklist.                       |
| **censor** [list\|show\|display]<br><span class="user-permissions">Manage Server</span>                                      | `@Carl-bot censor list`                           | Lists all censored words.                                |
| **censor clear**<br><span class="user-permissions">Manage Server</span>                                     | `@Carl-bot censor clear`                          | Clears all censored words.                               |
| **censor punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot censor punishment delete, mute` | Sets the punishment(s) for bad words.                    |

<!-- tabs:end -->

<!-- tab:Caps Limit -->

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                | Example                                 | Usage                                                                                                             |
| --------------------------------------------------------------------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **automod caps limit** [percentage]<br><span class="user-permissions">Manage Server</span>         | `/automod caps limit 70` | Punishes messages with more than this % of their characters in uppercase. The message has to be at least 6 characters long. Allowed values are 30 to 100. Leave empty to disable. |
| **automod caps punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod caps punishment delete, warn` | Sets the punishment(s) for sending a message which hits the threshold.                                            |

<!-- tab:Mention Commands -->

| Name                                                                                                                    | Example                        | Usage                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **capslimit** [percentage]<br><span class="user-permissions">Manage Server</span>                                      | `@Carl-bot capslimit 70` | Punishes messages with more than this % of their characters in uppercase. The message has to be at least 6 characters long. Allowed values are 30 to 100. Leave empty to disable. |
| [**capspunish**\|**capsp**\|**capspunishment**] <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot capsp delete, warn` | Sets the punishment(s) for sending a message which hits the threshold.                                            |

<!-- tabs:end -->

<!-- tab:Honeypot -->

Honeypot sets existing channel in your server as a trap for spammers. Whoever sends a message in this channel will be punished.

?> **Limit**<br>1 Honeypot channel per server. Adding a new one replaces the existing channel. [Premium](https://carl.gg/get-premium) servers can have 5 honeypot channels.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                                  | Example                              | Usage                                         |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | --------------------------------------------- |
| **automod honeypot add** <channels...><br><span class="user-permissions">Manage Server</span>                         | `/automod honeypot add #honeypot`    | Adds existing channel(s) as honeypot.         |
| **automod honeypot remove** \<channel><br><span class="user-permissions">Manage Server</span> | `/automod honeypot remove #honeypot` | Removes a honeypot channel (one at a time). |
| **automod honeypot server** <br><span class="user-permissions">Manage Server</span>                                   | `/automod honeypot server`           | View honeypot settings for server.            |
| **automod honeypot clear**<br><span class="user-permissions">Manage Server</span>                                     | `/automod honeypot clear`            | Clears all honeypot settings.                 |
| **automod honeypot punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `/automod honeypot punishment ban`   | Sets the punishment(s) for honeypot triggers. |

<!-- tab:Mention Commands -->

| Name                                                                                                          | Example                               | Usage                                         |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------- |
| **honeypot** [**add**\|**+**] <channels...><br><span class="user-permissions">Manage Server</span>            | `@Carl-bot honeypot add #honeypot`    | Adds existing channel(s) as honeypot.         |
| **honeypot** [**remove**\|**-**\|**delete**] \<channel><br><span class="user-permissions">Manage Server</span> | `@Carl-bot honeypot remove #honeypot` | Removes a honeypot channel (one at a time). |
| [**honeypot**\|**hp**]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot honeypot` | View honeypot settings for server.            |
| **honeypot clear**<br><span class="user-permissions">Manage Server</span>                                     | `@Carl-bot honeypot clear`            | Clears all honeypot settings.                 |
| **honeypot punishment** <punishments...><br><span class="user-permissions">Manage Server</span> | `@Carl-bot honeypot punishment ban`   | Sets the punishment(s) for honeypot triggers. |

<!-- tabs:end -->

<!-- tabs:end -->

## Auto Purge

Auto Purge is a [Premium](https://carl.gg/get-premium) feature that automatically deletes messages in a channel after a set amount of time. You can configure the channel, interval, and message type to be purged. Up to 15 channels can be configured for Auto Purge. The interval is written with a single unit, `h` (hours) or `d` (days), such as `12h` or `7d`. The minimum is 1 hour and the maximum is 14 days. Messages older than 14 days are never purged.

[![A purple "Get Premium" button with a crown icon.](_images/premium_button.png)](https://carl.gg/get-premium)

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                               | Example                       | Usage                                                                     |
| ------------------------------------------------------------------------------------------------------------------ | ----------------------------- | ------------------------------------------------------------------------- |
| **autopurge config**<br><span class="user-permissions">Manage Server</span>                                        | `/autopurge config`           | Shows Auto Purge configuration.                                           |
| **autopurge set** \<channel> \<interval> [message_type=all]<br><span class="user-permissions">Manage Server</span> | `/autopurge set #channel 12h all` | Sets the channel and interval for Auto Purge.                             |
| **autopurge remove** [channel]<br><span class="user-permissions">Manage Server</span>                              | `/autopurge remove #channel`  | Removes the specified channel from Auto Purge, or disable it completely. |

<!-- tab:Mention Commands -->

| Name                                                                                                               | Example                                | Usage                                                                     |
| ------------------------------------------------------------------------------------------------------------------ | -------------------------------------- | ------------------------------------------------------------------------- |
| **autopurge**<br><span class="user-permissions">Manage Server</span>                                               | `@Carl-bot autopurge`                  | Shows Auto Purge configuration.                                           |
| **autopurge set** \<channel> \<interval> [message_type=all]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot autopurge set #channel 12h all` | Sets the channel and interval for Auto Purge.                             |
| **autopurge remove** [channel]<br><span class="user-permissions">Manage Server</span>                              | `@Carl-bot autopurge remove #channel`  | Removes the specified channel from Auto Purge, or disable it completely. |

<!-- tabs:end -->

### Message Types

| Type        | Definition                              |
| ----------- | --------------------------------------- |
| all         | All messages.                           |
| humans      | Only messages sent by humans.           |
| bots        | Only messages sent by bots.             |
| links       | Only messages that contain links.       |
| invites     | Only messages that contain invites.     |
| attachments | Only messages that contain attachments. |
