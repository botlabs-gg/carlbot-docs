Premium commands will help you manage your Discord/Patreon premium subscription to Carl-bot.

[![Get Premium button linking to the Carl-bot premium page.](_images/premium_button.png)](https://carl.gg/get-premium)

## Linking Patreon

?> Make sure you are logged into the correct [Discord](https://discord.com) account in your browser.

1. Go to the [settings page in Patreon for connected apps](https://www.patreon.com/settings/apps) and click **Connect** for Discord.
2. Click on [this link](https://carl.gg/api/v1/oauth/gotopatreon) to force the update.
3. If the connection is still not showing on the settings page in Patreon, edit something on your profile\* and/or wait at least 10 minutes.
4. If the bot has still not sent a DM to you by now, ask for help in **#vip-support** or **#other-support** channel on the [Carl-bot Help](https://discord.com/invite/carlbot) support server.
5. If none of the above works, please send an email to `support@botlabs.gg` with the subject `Carl-bot premium support` and add the following details:
   - Your Discord ID
   - Your Email that is linked to Patreon
   - Screenshot of receipt from Patreon

?> Editing your Patreon profile forces Patreon to update and send your new membership info to Carl-bot.

## Premium Commands

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                         | Example                  | Usage                                                                           |
| -------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------- |
| **premium addpremium** [source] | `/premium addpremium source:Patreon` | Mark a server as premium to avail increased limits and enable premium features. Use `source` (Discord or Patreon) to choose which premium slot to use if you have both. |
| **premium removepremium** [guild_id=current] | `/premium removepremium` | Removes a server as premium. Only the person who marked the server as premium can remove it. |
| **premium listpremium**                      | `/premium listpremium`   | Shows a list of all premium activated servers by you.                           |
| **premium perks** | `/premium perks` | Lists everything unlocked with Carl-bot premium. |

<!-- tab:Mention Commands -->

| Name                                 | Example                   | Usage                                                                           |
| ------------------------------------ | ------------------------- | ------------------------------------------------------------------------------- |
| **addpremium** [patreon\|discord] | `@Carl-bot addpremium patreon` | Mark a server as premium to avail increased limits and enable premium features. |
| **removepremium** [guild_id=current] | `@Carl-bot removepremium` | Removes a server as premium. Only the person who marked the server as premium can remove it. |
| **listpremium**                      | `@Carl-bot listpremium`   | Shows a list of all premium activated servers by you.                           |
| **premiumperks** | `@Carl-bot premiumperks` | Lists everything unlocked with Carl-bot premium. |

<!-- tabs:end -->

!> Removing premium from a server also removes its custom bot avatar and banner (see [Personalization](/personalization)) and turns its temporary reaction roles into normal reaction roles.

## Premium Perks

These are the main limits and features that premium unlocks for a server. Run `/premium perks` to see the current list in Discord.

| Feature | Free | Premium |
| ------- | ---- | ------- |
| Reaction roles | 250 | 1,000, plus temporary reaction roles |
| Autoresponder triggers | 50 | 75 |
| Active giveaways | 1, up to 60 days long | 10, up to 180 days long |
| Twitch stream alerts | 1 | 5 |
| YouTube channel alerts | 5 | 30 |
| Edited/deleted message logging window | 1 hour | 12 hours |
| Separate farewell channel | No | Yes |
| Levels and rank rewards | No | Yes |
| Sticky messages, drama channel, voice-link roles | No | Yes |
| Custom bot avatar and banner | No | Yes (see [Personalization](/personalization)) |
