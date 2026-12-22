?> All commands here require `suggestion channel` to have been used and set in order to work.

![Carl-bot dashboard suggestion settings with a vote color intensity field, toggles for DM on decision, edit instead of reposting and anonymous mode, and pickers for the suggestion, decision and restricted submission channels.](_images/suggestions.png ":size=75%")

## Settings

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                | Example                           | Usage                                                                                            |
| --------------------------------------------------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------ |
| **suggestion server**<br><span class="user-permissions">Manage Server</span>                        | `/suggestion server`              | Displays the server's current suggestion config.                                                 |
| **suggestion channel** [channel=suggestions]<br><span class="user-permissions">Manage Server</span> | `/suggestion channel`             | Sets a channel as the suggestions channel or creates a new one named `suggestions`.              |
| **suggestion dm**<br><span class="user-permissions">Manage Server</span> | `/suggestion dm` | Toggles DMing the member who made a suggestion when a moderator decides on it. |
| **suggestion limit** \<limit><br><span class="user-permissions">Manage Server</span> | `/suggestion limit 5` | Sets how many net votes (upvotes minus downvotes) a suggestion needs for its decision embed to be fully green (approved) or red (denied); fewer votes give a lighter shade. 1 - 100. |
| **suggestion move** [channel=suggestion-log]<br><span class="user-permissions">Manage Server</span> | `/suggestion move` | Sets a secondary channel to announce decisions (approved, denied, considered, implemented) in. Without a channel, creates `#suggestion-log` after you confirm, or removes the channel if one is already set. |
| **suggestion edit**<br><span class="user-permissions">Manage Server</span> | `/suggestion edit` | Toggles whether the original suggestion is edited to show the decision made, instead of reposting it. |
| **suggestion submit** [channel]<br><span class="user-permissions">Manage Server</span> | `/suggestion submit #submissions` | Sets a single channel where members are allowed to make suggestions. Use without a channel to allow suggestions anywhere again. |
| **suggestion anonymous**<br><span class="user-permissions">Manage Server</span>                     | `/suggestion anonymous`           | Toggles member's name and avatar to show/not show in their suggestions. This is not retroactive. |
| **suggestion who** \<suggestion_id><br><span class="user-permissions">Manage Server</span>          | `/suggestion who 6`               | Shows who suggested a suggestion.                                                                |
| **suggestion approvechannel** [channel]<br><span class="user-permissions">Manage Server</span> | `/suggestion approvechannel #approve-log` | Sets a separate channel for approved suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |
| **suggestion denychannel** [channel]<br><span class="user-permissions">Manage Server</span> | `/suggestion denychannel #deny-log` | Sets a separate channel for denied suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |
| **suggestion considerchannel** [channel]<br><span class="user-permissions">Manage Server</span> | `/suggestion considerchannel #consider-log` | Sets a separate channel for considered suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |
| **suggestion implementedchannel** [channel]<br><span class="user-permissions">Manage Server</span> | `/suggestion implementedchannel #implemented-log` | Sets a separate channel for implemented suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |

<!-- tab:Mention Commands -->

| Name                                                                                                | Example                                    | Usage                                                                                            |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| [**suggestion**\|**suggestions**]<br><span class="user-permissions">Manage Server</span>            | `@Carl-bot suggestion`                     | Displays the server's current suggestion config.                                                 |
| **suggestion channel** [channel=suggestions]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion channel`             | Sets a channel as the suggestions channel or creates a new one named `suggestions`.              |
| **suggestion** [dm\|message\|pm]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion dm` | Toggles DMing the member who made a suggestion when a moderator decides on it. |
| **suggestion** [limit\|threshold] \<number><br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion limit 5` | Sets how many net votes (upvotes minus downvotes) a suggestion needs for its decision embed to be fully green (approved) or red (denied); fewer votes give a lighter shade. 1 - 100. |
| **suggestion move** [channel=suggestion-log]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion move` | Sets a secondary channel to announce decisions (approved, denied, considered, implemented) in. Without a channel, creates `#suggestion-log` after you confirm, or removes the channel if one is already set. |
| **suggestion edit**<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion edit` | Toggles whether the original suggestion is edited to show the decision made, instead of reposting it. |
| **suggestion submit** [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion submit #submissions` | Sets a single channel where members are allowed to make suggestions. Use without a channel to allow suggestions anywhere again. |
| **suggestion anon**<br><span class="user-permissions">Manage Server</span>                          | `@Carl-bot suggestion anon`                | Toggles member's name and avatar to show/not show in their suggestions. This is not retroactive. |
| **suggestion who** \<suggestion_id><br><span class="user-permissions">Manage Server</span>          | `@Carl-bot suggestion who 6`               | Shows who suggested a suggestion.                                                                |
| **suggestion** [approvechannel\|approvedchannel] [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion approvechannel #approve-log` | Sets a separate channel for approved suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |
| **suggestion** [denychannel\|deniedchannel] [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion denychannel #deny-log` | Sets a separate channel for denied suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |
| **suggestion** [considerchannel\|consideredchannel] [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion considerchannel #consider-log` | Sets a separate channel for considered suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |
| **suggestion implementedchannel** [channel]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot suggestion implementedchannel #implemented-log` | Sets a separate channel for implemented suggestions. Use without a channel to go back to the decision (move) channel. This is a [Premium](https://carl.gg/get-premium) command. |

<!-- tabs:end -->

## Making Suggestions

<!-- tabs:start -->
<!-- tab:Slash Commands -->

Anyone can use the `suggestion suggest` command to make suggestions.

| Name                              | Example                       | Usage                 |
| --------------------------------- | ----------------------------- | --------------------- |
| **suggestion suggest** \<content> | `/suggestion suggest make vc` | Creates a suggestion. |

<!-- tab:Mention Commands -->

Anyone can use the `suggest` command to make suggestions.

| Name                   | Example                     | Usage                 |
| ---------------------- | --------------------------- | --------------------- |
| **suggest** \<message> | `@Carl-bot suggest make vc` | Creates a suggestion. |

<!-- tabs:end -->

## Suggestion Decisions

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                       | Example                           | Usage                                   |
| ---------------------------------------------------------------------------------------------------------- | --------------------------------- | --------------------------------------- |
| **suggestion approve** \<suggestionid> [reason]<br><span class="user-permissions">Manage Server</span>     | `/suggestion approve 3`           | Approves a suggestion.                  |
| **suggestion deny** \<suggestionid> [reason]<br><span class="user-permissions">Manage Server</span>        | `/suggestion deny 4 spam`         | Denies a suggestion.                    |
| **suggestion consider** \<suggestionid> [reason]<br><span class="user-permissions">Manage Server</span>    | `/suggestion consider 5`          | Marks a suggestion as being considered. |
| **suggestion implemented** \<suggestionid> [reason]<br><span class="user-permissions">Manage Server</span> | `/suggestion implemented 1 Added` | Marks a suggestion as implemented.      |

<!-- tab:Mention Commands -->

| Name                                                                                             | Example                         | Usage                                   |
| ------------------------------------------------------------------------------------------------ | ------------------------------- | --------------------------------------- |
| **approve** \<suggestion_id> [reason]<br><span class="user-permissions">Manage Server</span>     | `@Carl-bot approve 3`           | Approves a suggestion.                  |
| **deny** \<suggestion_id> [reason]<br><span class="user-permissions">Manage Server</span>        | `@Carl-bot deny 4 spam`         | Denies a suggestion.                    |
| **consider** \<suggestion_id> [reason]<br><span class="user-permissions">Manage Server</span>    | `@Carl-bot consider 5`          | Marks a suggestion as being considered. |
| **implemented** \<suggestion_id> [reason]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot implemented 1 Added` | Marks a suggestion as implemented.      |

<!-- tabs:end -->
