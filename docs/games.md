## TopRoll

Start a TopRoll game where users can try to get into the daily leaderboard. Each user tries to roll the highest sum in 6 tries in 60 seconds. The game starts when the first user starts rolling and lasts for a day.

![Carl-bot's TopRoll game: the starting embed with a Start TopRoll button, then a roll in progress showing the current roll, the running total score and the time left.](_images/toproll.png)

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                  | Example              | Usage                                                 |
| --------------------- | -------------------- | ----------------------------------------------------- |
| **games toproll**     | `/games toproll`     | Starts the TopRoll game.                              |
| **games leaderboard** | `/games leaderboard` | Shows the current TopRoll leaderboard for the server. |
| **games rank** | `/games rank` | Shows your rank on the TopRoll leaderboard. |

<!-- tab:Mention Commands -->

| Name                  | Example                       | Usage                                                 |
| --------------------- | ----------------------------- | ----------------------------------------------------- |
| **games toproll**     | `@Carl-bot games toproll`     | Starts the TopRoll game.                              |
| **games leaderboard** | `@Carl-bot games leaderboard` | Shows the current TopRoll leaderboard for the server. |
| **games rank** | `@Carl-bot games rank` | Shows your rank on the TopRoll leaderboard. |

<!-- tabs:end -->

## Free Game Alerts

Get notified whenever there is a free game giveaway. Currently we only support Steam, Origin, Ubisoft, Epic Games Store, Android and GOG. Deal alerts can be turned on separately.

?> Carl-bot needs the <span style="color: red;">Manage Webhooks</span> permission to post game alerts. Run the command with no options to see the current configuration.

![Example free game alert from Carl-bot: an embed with the game name and store, its original price, the date it is free until, a banner image and a Claim button.](_images/free_game_alerts.png)

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                | Example         | Usage                                           |
| ----------------------------------- | --------------- | ----------------------------------------------- |
| **games alerts** [alert_type] [config] [channel]<br><span class="user-permissions">Manage Server</span> | `/games alerts freegame enable #free-games` | Get/Set the configuration for free game alerts. `alert_type` is `freegame` or `deal`; `config` is `enable` or `disable`. If you leave out `alert_type`, `config` applies to both. |

<!-- tab:Mention Commands -->

| Name                                         | Example                  | Usage                                           |
| -------------------------------------------- | ------------------------ | ----------------------------------------------- |
| **games alerts** [freegame\|deal] [enable\|disable] [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot games alerts freegame enable #free-games` | Get/Set the configuration for free game alerts. Use `@Carl-bot games alerts` on its own to see the current configuration. |

<!-- tabs:end -->

## Game GIFs

Sends game related GIFs. Currently we only support League of Legends.

?> Available emotions: happy, sad, angry, attack, confused, dance, excited, flirt, frustrated, hug, kiss, punch, shock, singing, smile, surprised, wink. An unknown emotion picks a random one.

![Carl-bot posting a League of Legends GIF in an embed.](_images/gif.png)

<!-- tabs:start -->

<!-- tab:Slash Commands -->

?> Not available in Slash Commands currently. Please use Mention Commands instead.

<!-- tab:Mention Commands -->

| Name                     | Example                      | Usage                                                                                    |
| ------------------------ | ---------------------------- | ---------------------------------------------------------------------------------------- |
| **league** [emotion]     | `@Carl-bot league happy`     | Sends a GIF of League of Legends with the specified emotion. Random if left empty.       |
| **leaguebomb** [emotion] | `@Carl-bot leaguebomb happy` | Sends upto 5 GIFs of League of Legends with the specified emotion. Random if left empty. |

<!-- tabs:end -->

## Fortnite

<!-- tabs:start -->

<!-- tab:Slash Commands -->

?> Not available in Slash Commands currently. Please use Mention Commands instead.

<!-- tab:Mention Commands -->

| Name                                         | Example                | Usage                                                                                                          |
| -------------------------------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| [**fortnite**\|**fn**] [platform=pc] \<name> | `@Carl-bot fn Dakotaz` | Fetches some Fortnite stats for a specified player. Platform can be `playstation` or `xbox`, defaults to `pc`. |

<!-- tabs:end -->

## World of Warcraft

<!-- tabs:start -->

<!-- tab:Slash Commands -->

?> Some commands are not available in Slash Commands currently or are in a different category altogether. Please use Mention Commands instead.

| Name | Example | Usage |
| ---- | ------- | ----- |
| **reminder incursion** \<region> | `/reminder incursion eu` | Reminds you when the next WoW incursion starts in the chosen region (`eu` or `na`). |

<!-- tab:Mention Commands -->

| Name                                       | Example                 | Usage                                      |
| ------------------------------------------ | ----------------------- | ------------------------------------------ |
| [**incursion**\|**assault**\|**assaults**] | `@Carl-bot incursion`   | Displays current incursion timers for WoW. |
| [**invasion**\|**invasions**]              | `@Carl-bot invasion`    | Displays current invasion timers for WoW.  |
| **pickmyclass**                            | `@Carl-bot pickmyclass` | Picks a random WoW class.                  |
| **reminder incursion** [eu\|na] | `@Carl-bot rm incursion eu` | Reminds you when the next WoW incursion starts in that region. Defaults to NA. |
| **pickmyspec**                             | `@Carl-bot pickmyspec`  | Picks a random WoW spec.                   |
| [**reset**\|**whenisthereset**]            | `@Carl-bot reset`       | Shows how long until WoW resets for EU/NA. |

<!-- tabs:end -->
