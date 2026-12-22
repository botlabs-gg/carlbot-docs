## Twitch

?> **Limits**<br>Non-Premium Carl-bot servers are limited to subscribing to 1 Twitch channel notifications.<br>Premium Carl-bot servers are limited to subscribing to 5 Twitch channel notifications.

![The Twitch page of the Carl-bot dashboard with the "Add twitch stream" dialog open, showing fields for the Twitch name, the Discord channel and the announcement message.](_images/twitch.png ":size=100%")

Carl-bot checks Twitch for live streams every few minutes, so an alert can arrive a few minutes after the stream starts. When the stream ends, Carl-bot edits the alert into a summary of the stream.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                     | Example                                          | Usage                                                    |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------- |
| **twitch add** \<name> [channel=current] [format]<br><span class="user-permissions">Manage Server</span> | `/twitch add tansmh #live {name} went live`      | Binds the streamer's live alerts to the channel.         |
| **twitch list**<br><span class="user-permissions">Manage Server</span>                                   | `/twitch list`                                   | Shows all the bound streamers and their live status.    |
| **twitch online**<br><span class="user-permissions">Manage Server</span>                                 | `/twitch online`                                 | Shows all currently live streamers.                      |
| **twitch remove** \<name><br><span class="user-permissions">Manage Server</span>                         | `/twitch remove tansmh`                          | Unbinds a streamer's live alerts.                        |
| **twitch move** \<name> \<channel><br><span class="user-permissions">Manage Server</span>                | `/twitch move tansmh #notifs`                    | Rebinds a streamer's live alerts to a different channel. |
| **twitch format** \<name> \<format><br><span class="user-permissions">Manage Server</span>               | `/twitch format tansmh {name} is playing {game}` | Changes a streamer's live alert message.                 |

<!-- tab:Mention Commands -->

| Name                                                                                                      | Example                                                | Usage                                                    |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------- |
| **twitch** \<name> [channel=current] [message]<br><span class="user-permissions">Manage Server</span>     | `@Carl-bot twitch tansmh #live {name} went live`       | Binds the streamer's live alerts to the channel.         |
| **twitch add** \<name> [channel=current] [message]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot twitch add tansmh #live {name} went live`   | Binds the streamer's live alerts to the channel.         |
| **twitch list**<br><span class="user-permissions">Manage Server</span>                                    | `@Carl-bot twitch list`                                | Shows all the bound streamers and their live status.    |
| **twitch online**<br><span class="user-permissions">Manage Server</span>                                  | `@Carl-bot twitch online`                              | Shows all currently live streamers.                      |
| **twitch remove** \<name><br><span class="user-permissions">Manage Server</span>                          | `@Carl-bot twitch remove tansmh`                       | Unbinds a streamer's live alerts.                        |
| **twitch move** \<name> \<channel><br><span class="user-permissions">Manage Server</span>                 | `@Carl-bot twitch move tansmh #notifs`                 | Rebinds a streamer's live alerts to a different channel. |
| **twitch fmt** \<name> \<message><br><span class="user-permissions">Manage Server</span>                  | `@Carl-bot twitch fmt tansmh {name} is playing {game}` | Change a streamer's live alert message.                  |

<!-- tabs:end -->

### Variables

These variables can be used in the message that is sent when a streamer goes live:

- `{link}` - Stream link
- `{name}` - Streamer's username
- `{game}` - Game being played
- `{everyone}` - Tags @everyone

If you don't set a message, Carl-bot sends `{name} is live now!` with an embed showing the stream.

## YouTube

?> **Limits**<br>Non-Premium Carl-bot servers are limited to subscribing to 5 YouTube channel notifications.<br>Premium Carl-bot servers are limited to subscribing to 30 YouTube channel notifications.

!> To move the youtube alert channel or format the youtube alert message, you need to head over to the **[Dashboard](https://carl.gg)**.

<!-- tabs:start -->

<!-- tab:Slash Commands -->

| Name                                                                                                      | Example                                       | Usage                                                                                                                                                            |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **youtube add** \<name> [channel=current] [format]<br><span class="user-permissions">Manage Server</span> | `/youtube add https://youtube.com/@YouTube`    | Binds the youtuber channel's alerts to the channel. Use a full YouTube link: a video link (the most accurate), a handle link like `https://youtube.com/@name`, or a `/channel/`, `/c/` or `/user/` link. |
| **youtube list**<br><span class="user-permissions">Manage Server</span>                                   | `/youtube list`                               | Shows all the bound youtubers and the connected channels.                                                                                                       |
| **youtube remove** \<name><br><span class="user-permissions">Manage Server</span>                         | `/youtube remove https://youtube.com/@YouTube` | Unbinds a youtuber channel's alerts. Use the channel name shown in `/youtube list`, or a YouTube link. |

<!-- tab:Mention Commands -->

| Name                                                                                                             | Example                                          | Usage                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------- |
| [**youtube**\|**yt**] \<name> [channel=current] [message]<br><span class="user-permissions">Manage Server</span> | `@Carl-bot yt https://youtube.com/@YouTube`       | Binds the youtuber channel's alerts to the channel.        |
| **youtube sub** \<name> [channel=current] [message]<br><span class="user-permissions">Manage Server</span>       | `@Carl-bot yt sub https://youtube.com/@YouTube`   | Binds the youtuber channel's alerts to the channel.        |
| **youtube list**<br><span class="user-permissions">Manage Server</span>                                          | `@Carl-bot yt list`                              | Shows all the bound youtubers and the connected channels. |
| **youtube unsub** \<name><br><span class="user-permissions">Manage Server</span>                                 | `@Carl-bot yt unsub https://youtube.com/@YouTube` | Unbinds a youtuber channel's alerts.                       |

<!-- tabs:end -->

### Variables

These variables can be used in the message that is sent when a youtube alert is received:

- `{link}` - Link to the new video
- `{author}` - Channel name
- `{everyone}` - Tags @everyone

If your message doesn't include `{link}`, the video link is added at the end. If you don't set a message, Carl-bot sends `{author} just uploaded a video, go check it out! {link}`.

?> Alerts are only sent for videos published in the last 24 hours, and each video is announced once.
