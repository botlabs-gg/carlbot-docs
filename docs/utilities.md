## Member Dump

?> **Flags**<br>
`--format/-f` Formatting rules for each member<br>
`--desc/-d` Sort descending<br>
`--has-roles/-r <roles...>` Show members with any of these roles<br>
`--order/-o <by>` Order by name, id, created_at (or created), joined_at (or joined) or nick. Defaults to name<br>
`--limit/-l <number>` Only outputs that number of members<br>
`--has-all-roles <roles...>` Show members with all these roles<br>
`--no-roles` Show members without roles<br>
`--enumerate/-e` Enumerate entries<br>
`--separator/-s <sep>` Changes what the separator is (newline by default, no idea why anyone would want this)<br>
`--dateformat/--isoformat <fmt>` Changes the way dates are represented. See [strftime.org](https://strftime.org) for these flags.<br>
`--name-contains <text...>` Show members whose name contains this text<br>

?> **Variables**<br>
Variables follow `--format` or `-f`<br><br>
`%u` is the member's username, example: carlbot
`%n` is the member's display name (nick if it exists otherwise username)
`%i` is their id
`%c` is the account creation date
`%j` is when they joined the server

<!-- tabs:start -->

<!-- tab:Mention Commands -->

**dump** Is a special command that deserves its own page.

The syntax is `@Carl-bot dump [role] [args]`<br><span class="user-permissions">Manage Roles</span>

If you're not used to using flags this might be confusing, so here are some examples and what they do:

> **@Carl-bot dump Patrons \--enumerate \--order id -f %n %c \--dateformat %c \--limit 10**<br>
> Dumps the 10 oldest accounts with the patreon role. Output:<br> > `1. evlsmurf Mon Aug 31 22:23:33 2015`<br> > `2. Hammy:hamster: Thu Sep 24 23:04:31 2015`<br> > `3. iscottnoidea Tue Sep 29 14:35:10 2015`<br> > `4. Ahmad Fri Oct  2 14:22:21 2015`<br> > `5. Zerxion :coffee: Mon Oct  5 07:36:54 2015`<br> > `6. ! Whoozard Tue Oct 20 16:48:57 2015`<br> > `7. Iris Tue Oct 27 01:53:04 2015`<br> > `8. orangespire Thu Oct 29 06:51:14 2015`<br> > `9. aphoenix Mon Nov  9 02:09:03 2015`<br> > `10. Terra Fri Dec  4 02:49:17 2015`

> **@Carl-bot dump -o id \--limit 10 \--no-roles**<br>
> Dumps the 10 oldest accounts without roles. Output:<br> > `Andy (23572087872421888)`<br> > `macki (48287434319855616)`<br> > `Xaric123 (49188871384072192)`<br> > `Blackstar (49212295229739008)`<br> > `Nyte (49253701973442560)`<br> > `Xin (49548576702861312)`<br> > `Fondue (49663303806357504)`<br> > `Ryando (53163621441605632)`<br> > `ZeroMastery (53695818749706240)`<br> > `Tristin (54374655984668672)`

> **@Carl-bot dump -o joined_at -d \--limit 1 -r Moderator**<br>
> Dumps the moderator who joined most recently

The order of the flags does not matter, below is a more in-depth explanation of how it works.
!["Annotated example of !dump --enumerate -f %u (%i) -o id -d --limit 50, explaining that --enumerate numbers each line, -f sets the format, -o id orders by ID and -d sorts descending."](_images/dump.png ":size=65%")

<!-- tab:Slash Commands -->

**stats dump** Is a special command that deserves its own page.

The syntax is `/stats dump [role] [query]`<br><span class="user-permissions">Manage Roles</span>

Pick the role in the `role` option and type all the flags into the `query` option.

If you're not used to using flags this might be confusing, so here are some examples and what they do:

> **/stats dump role:@Patrons query:\--enumerate \--order id -f %n %c \--dateformat %c \--limit 10**<br>
> Dumps the 10 oldest accounts with the patreon role. Output:<br> > `1. evlsmurf Mon Aug 31 22:23:33 2015`<br> > `2. Hammy:hamster: Thu Sep 24 23:04:31 2015`<br> > `3. iscottnoidea Tue Sep 29 14:35:10 2015`<br> > `4. Ahmad Fri Oct  2 14:22:21 2015`<br> > `5. Zerxion :coffee: Mon Oct  5 07:36:54 2015`<br> > `6. ! Whoozard Tue Oct 20 16:48:57 2015`<br> > `7. Iris Tue Oct 27 01:53:04 2015`<br> > `8. orangespire Thu Oct 29 06:51:14 2015`<br> > `9. aphoenix Mon Nov  9 02:09:03 2015`<br> > `10. Terra Fri Dec  4 02:49:17 2015`

> **/stats dump query:-o id \--limit 10 \--no-roles**<br>
> Dumps the 10 oldest accounts without roles. Output:<br> > `Andy (23572087872421888)`<br> > `macki (48287434319855616)`<br> > `Xaric123 (49188871384072192)`<br> > `Blackstar (49212295229739008)`<br> > `Nyte (49253701973442560)`<br> > `Xin (49548576702861312)`<br> > `Fondue (49663303806357504)`<br> > `Ryando (53163621441605632)`<br> > `ZeroMastery (53695818749706240)`<br> > `Tristin (54374655984668672)`

> **/stats dump query:-o joined_at -d \--limit 1 -r Moderator**<br>
> Dumps the moderator who joined most recently

The order of the flags does not matter, below is a more in-depth explanation of how it works.
!["Annotated example of /dump --enumerate -f %u (%i) -o id -d --limit 50, explaining that --enumerate numbers each line, -f sets the format, -o id orders by ID and -d sorts descending."](_images/dump_slash.png ":size=65%")

<!-- tabs:end -->

## Highlights

Highlighting means you will receive a message when your keyword is said in chat. The matching is approximate and works really similarly to discord search (basically, if you search your keyword in discord search, you will find messages that would trigger the highlight, roughly speaking). This may also be called Pager/Paging.

?> You will only be highlighted if you have <span style="color: red;">Manage Messages</span> permission in the channel and if you haven't posted in the past 5 minutes.<br>
For multi-word highlights, it will look for a sequence of words, not a substring.<br>
Each highlight must be 2-50 characters long, and you can have up to 20 highlights per server.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                      | Example                               | Usage                                                          |
| ----------------------------------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------- |
| **highlight add** \<word><br><span class="user-permissions">Manage Messages</span>        | `/highlight add carl-bot`             | Adds a word that will notify you.                              |
| **highlight matches** \<words><br><span class="user-permissions">Manage Messages</span>   | `/highlight matches carl-bot is cute` | Tests a sentence and sees which if any words would notify you. |
| **highlight block** \<blocks><br><span class="user-permissions">Manage Messages</span>    | `/highlight block @user #general`     | Messages sent in this channel/from this user won't notify you. |
| **highlight unblock** \<unblock><br><span class="user-permissions">Manage Messages</span> | `/highlight unblock #general`         | Unblocks the user/channel.                                     |
| **highlight show**               | `/highlight show`                     | Shows which words you have set to highlight you.               |
| **highlight clear**              | `/highlight clear`                    | Removes all of your highlighted words.                         |
| **highlight remove** \<word>     | `/highlight remove carl-bot`          | Removes a word from your highlighted word.                     |

<!-- tab:Mention Commands -->

| Name                                                                                                  | Example                               | Usage                                                          |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------- |
| [**highlight**\|**hl**] [+\|add] \<words...><br><span class="user-permissions">Manage Messages</span> | `@Carl-bot hl add carl-bot`           | Adds a word that will notify you.                              |
| **highlight** [m\|match] \<sentence><br><span class="user-permissions">Manage Messages</span>         | `@Carl-bot hl match carl-bot is cute` | Tests a sentence and sees which if any words would notify you. |
| **highlight block** \<members/channels><br><span class="user-permissions">Manage Messages</span>      | `@Carl-bot hl block @user #general`   | Messages sent in this channel/from this user won't notify you. |
| **highlight unblock** \<members/channels><br><span class="user-permissions">Manage Messages</span>    | `@Carl-bot hl unblock #general`       | Unblocks the user/channel.                                     |
| **highlight show**                           | `@Carl-bot hl show`                   | Shows which words you have set to highlight you.               |
| **highlight clear**                          | `@Carl-bot hl clear`                  | Removes all of your highlighted words.                         |
| **highlight [-\|del]** \<word>               | `@Carl-bot hl del carl-bot`           | Removes a word from your highlighted words.                    |

<!-- tabs:end -->

## Information

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                  | Example                | Usage                                                                                                                                                                         |
| ------------------------------------------------------------------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **members info** [member]                                                             | `/members info @user`  | Returns the specified user's name, avatar link, roles, ID, creation date, server join date and some cool related information.                                                 |
| **avatars** [user] [global]                                                           | `/avatars @user true`  | Shows the avatar of a mentioned user or yourself if you don't. If global is set true then it will show the global avatar otherwise it defaults to server avatar if available. |
| **stats serverinfo**                                                                  | `/stats serverinfo`    | Displays server information.                                                                                                                                                  |
| **members youngest** [count=5]<br><span class="user-permissions">Manage Server</span> | `/members youngest 10` | Ranks up to 25 members by account creation.                                                                                                                                   |
| **members oldest** [count=5]<br><span class="user-permissions">Manage Server</span>   | `/members oldest 15`   | Ranks up to 25 members by account creation.                                                                                                                                   |
| **members newusers** [count=5]<br><span class="user-permissions">Manage Server</span> | `/members newusers 10` | Ranks up to 25 members by server join date.                                                                                                                                   |
| **members oldusers** [count=5]<br><span class="user-permissions">Manage Server</span> | `/members oldusers 15` | Ranks up to 25 members by server join date.                                                                                                                                   |

<!-- tab:Mention Commands -->

| Name                                                                                            | Example                         | Usage                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [**i**\|**info**] [member]                                                                      | `@Carl-bot i @user`             | Returns the specified user's name, avatar link, roles, ID, creation date, server join date and some cool related information.                                                    |
| **avatar** [member] [avatar_type=server]                                                        | `@Carl-bot avatar @user global` | Shows the avatar of a mentioned user or yourself if you don't. If avatar_type is global then it will show the global avatar otherwise it defaults to server avatar if available. |
| **serverinfo**                                                                                  | `@Carl-bot serverinfo`          | Displays server information.                                                                                                                                                     |
| **youngest** [count=5]<br><span class="user-permissions">Manage Server</span>                   | `@Carl-bot youngest 10`         | Ranks up to 25 members by account creation.                                                                                                                                      |
| **oldest** [count=5]<br><span class="user-permissions">Manage Server</span>                     | `@Carl-bot oldest 15`           | Ranks up to 25 members by account creation.                                                                                                                                      |
| [**newmembers**\|**newusers**] [count=5]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot newusers 10`         | Ranks up to 25 members by server join date.                                                                                                                                      |
| [**oldmembers**\|**oldusers**] [count=5]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot oldusers 15`         | Ranks up to 25 members by server join date.                                                                                                                                      |

<!-- tabs:end -->

## Polls

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                  | Example               | Usage                                                                                                   |
| ------------------------------------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------- |
| **poll** \<question> [choices]<br><span class="user-permissions">Manage Server</span> | `/poll Is this nice?` | Creates a poll where users vote with reactions. Without choices it is a thumbs up/down poll. With 2-10 choices (separated by `\|` or `,`), members vote with number reactions. The question can't contain `\|` or `,` and can be up to 256 characters. |

<!-- tab:Mention Commands -->

| Name                                                                                    | Example                               | Usage                                                                                                                |
| --------------------------------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **poll** \<question_and_choices><br><span class="user-permissions">Manage Server</span> | `@Carl-bot poll Is this nice?,Yes,No` | Creates a poll where users vote with reactions. Without choices it is a thumbs up/down poll. Use `\|` or `,` to separate the question and 2-10 choices; members vote with number reactions. |

<!-- tabs:end -->

## Reminders

?> These reminders require you to have DMs open from at least one server you share with the bot.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                    | Example                          | Usage                                                                                                                   |
| --------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **reminder remindme** \<about> \<when>  | `/reminder remindme birthday 1d` | Sets up a reminder to send a message reminding you about the thing. If you use a human time like `at noon` it uses UTC. |
| **reminder mine**                       | `/reminder mine`                 | Shows your reminders.                                                                                                   |
| **reminder cancel** \<id>               | `/reminder cancel 42`            | Removes the reminder with that ID.                                                                                      |
| **reminder subscribe** \<id>            | `/reminder subscribe 97`         | Copies a reminder someone else made.                                                                                    |
| **reminder clear**                      | `/reminder clear`                | Removes all your reminders from the server or all reminders if used in DMs.                                             |
| **reminder repeat** \<rm_id> [duration] | `/reminder repeat 247 20d` | Sets a reminder to be repeated every `duration` (minimum 1 hour). Leave `duration` empty to stop it repeating. |
| **reminder when** \<reminder_id>        | `/reminder when 247`             | Shows some information about a timer created in the server or from you if used in DMs.                                  |

<!-- tab:Mention Commands -->

| Name                                                            | Example                       | Usage                                                                                                                   |
| --------------------------------------------------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [**rm**\|**reminder**\|**remindme**\|**timer**] \<when> [about] | `@Carl-bot rm birthday 1d`    | Sets up a reminder to send a message reminding you about the thing. If you use a human time like `at noon` it uses UTC. |
| [**reminder mine**\|**reminders**] | `@Carl-bot rm mine` | Shows your reminders. |
| **reminder** [-\|remove\|del] \<id>                             | `@Carl-bot rm - 42`           | Removes the reminder with that ID.                                                                                      |
| **subscribe** \<id>                                             | `@Carl-bot rm subscribe 97`   | Copies a reminder someone else made.                                                                                    |
| **reminder clear**                                              | `@Carl-bot rm clear`          | Removes all your reminders from the server or all reminders if used in DMs.                                             |
| **reminder repeat** \<id> [interval] | `@Carl-bot rm repeat 247 20d` | Sets a reminder to be repeated every `interval` (minimum 1 hour). Leave `interval` out to stop it repeating. |
| **reminder when** \<id>                                         | `@Carl-bot rm when 247`       | Shows some information about a timer created in the server or from you if used in DMs.                                  |

<!-- tabs:end -->

## Giveaways

Create and manage giveaways in your server easily!

?> - Up to 1 active giveaway per server (10 with Premium)<br>- 1 to 50 winners<br>- Maximum duration: 60 days (180 days with Premium)<br>- Prize must be under 256 characters

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                                         | Example                        | Usage                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **giveaway create** \<duration> \<winners> \<prize> [channel=current]<br><span class="user-permissions">Manage Server</span> | `/giveaway create 10m 1 Nitro` | Creates a giveaway for the specified duration, number of winners, prize and optional channel which defaults to the channel that the command is used in.                      |
| **giveaway reroll** \<giveaway_id> [replace] [exclude]<br><span class="user-permissions">Manage Server</span>                | `/giveaway reroll 23 @user`    | Rerolls the giveaway with the specified giveaway id. Optionally, you can mention the winners that should be replaced and/or members that should be excluded from the reroll. |
| **giveaway end** \<giveaway_id><br><span class="user-permissions">Manage Server</span>                                       | `/giveaway end 42`             | Ends an ongoing giveaway prematurely. You will be asked if you want to announce winners or not.                                                                              |
| **giveaway list** [choice=active]                                     | `/giveaway list inactive`      | Shows the list of active/inactive giveaways.                                                                                                                                 |
| **giveaway participants** \<giveaway_id>                              | `/giveaway participants 4`     | Check the users that have participated in a particular giveaway.                                                                                                             |

<!-- tab:Mention Commands -->

| Name                                                                                                                  | Example                                       | Usage                                                                                                                                                                                                                            |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **giveaway** \<duration> \<winners> \<prize> [channel=current]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot giveaway 1h10m 2 Nitro #giveaways` | Creates a giveaway for the specified duration, number of winners, prize and optional channel which defaults to the channel that the command is used in.                                                                          |
| **giveaway reroll** \<giveaway_id> [flags]<br><span class="user-permissions">Manage Server</span>                     | `@Carl-bot giveaway reroll 23 -exclude @user` | Rerolls the giveaway with the specified giveaway id. Optionally, you can use the following flags: <br>`-replace` Only replaces the mentioned winners in the reroll<br>`-exclude` Excludes the mentioned participants from the reroll |
| **giveaway end** \<giveaway_id><br><span class="user-permissions">Manage Server</span>                                    | `@Carl-bot giveaway end 42`                   | Ends an ongoing giveaway prematurely. You will be asked if you want to announce winners or not.                                                                                                                                  |
| **giveaway list** [choice=active]                              | `@Carl-bot giveaway list active`              | Shows the list of active/inactive giveaways.                                                                                                                                                                                     |
| **giveaway participants** \<giveaway_id>                           | `@Carl-bot giveaway participants 4`           | Check the users that have participated in a particular giveaway.                                                                                                                                                                 |

<!-- tabs:end -->

## Sticky Messages

Ever wanted to stick a message to the bottom of a channel since no one ever opens the pins? Now you can! You can manage sticky messages and create new templates directly from the **[Dashboard](https://carl.gg)**.

?> - 1 sticky message per channel<br>- Up to 15 sticky messages per server<br>- Up to 25 saved templates<br>- Minimum duration: 1 minute<br>- Maximum duration: 365 days

This feature is available for Premium users only.

[![Purple Get Premium button with a crown icon that links to the Carl-bot Premium page.](_images/premium_button.png)](https://carl.gg/get-premium)

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                                          | Example                  | Usage                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------- |
| **sticky add** \<message> [duration=1day] [channel=current]<br><span class="user-permissions">Manage Server</span>            | `/sticky add No Spam`    | Create a sticky message in the current or a specified channel.                                      |
| **sticky list** <br><span class="user-permissions">Manage Server</span>                                                       | `/sticky list`           | View all active sticky messages across your server, including their duration and next refresh time. |
| **sticky remove** [channel=current]<br><span class="user-permissions">Manage Server</span>                                    | `/sticky remove`         | Remove an active sticky message in the current or a specified channel.                              |
| **sticky template** \<template_name> [duration=1day] [channel=current]<br><span class="user-permissions">Manage Server</span> | `/sticky template Stick` | Apply a pre-set sticky message format for quick setup.                                             |

<!-- tab:Mention Commands -->

| Name                                                                                                                         | Example                          | Usage                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------- |
| **sticky** [channel=current] [duration=1day] \<message><br><span class="user-permissions">Manage Server</span>               | `@Carl-bot sticky No Spam`       | Create a sticky message in the current or a specified channel.                                      |
| **sticky list**<br><span class="user-permissions">Manage Server</span> | `@Carl-bot sticky list` | View all active sticky messages across your server, including their duration and next refresh time. |
| **sticky remove** [channel=current]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot sticky remove` | Remove an active sticky message in the current or a specified channel. |
| **sticky template** [channel=current] [duration=1day] \<template_name><br><span class="user-permissions">Manage Server</span> | `@Carl-bot sticky template Stick` | Apply a pre-set sticky message format for quick setup. |

<!-- tabs:end -->

## Temporary Channels

?> **Premium only.** Creates a text channel that Carl-bot deletes automatically after the duration you give. The duration must be at least 5 minutes. The channel copies the permissions of its category (or of the current channel's category if you don't pick one). Carl-bot needs the **Manage Channels** permission, and the command can be used up to 12 times per hour per server.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name | Example | Usage |
| --- | --- | --- |
| **tempchannel** \<duration> \<channel_name> [category]<br><span class="user-permissions">Manage Server</span> | `/tempchannel 2h giveaway-winners` | Creates a temporary text channel that is deleted after the duration. |

<!-- tab:Mention Commands -->

| Name | Example | Usage |
| --- | --- | --- |
| [**tempchannel**\|**tmpchn**] \<duration> \<channel_name><br><span class="user-permissions">Manage Server</span> | `@Carl-bot tempchannel 2h giveaway-winners` | Creates a temporary text channel that is deleted after the duration. |

<!-- tabs:end -->
