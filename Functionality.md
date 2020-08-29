## Core Functionality

Once the user sets their preferred emoji using `!AutoReact set`, then AutoReact will react to that user's messages with the set emoji in servers where AutoReact is enabled.

### Commands

AutoReact supports several commands. To use any of these commands, users should direct message the bot on Discord with any of the following:

| __Prefix__ | __Command__ | __Arguments__ | __Functionality__ | __Example__ |
| --- | --- | --- | --- | --- |
| !AutoReact | .disable | *none* | Removes the user's settings | `!AutoReact.disable` |
| !AutoReact | .help | *none* | Messages the user with help info | `!AutoReact.help` |
| !AutoReact | .set | emoji | Sets the user's reaction emoji | `!AutoReact.set 🤔` |

## Cooldowns

Anytime a message to a user is sent or a reaction is made, the cooldown timer is reset. While a cooldown is active, reactions and messages will not be sent to the user. The following table shows the cooldown times:

| Action | Cooldown (seconds) |
| --- | --- |
| Reaction to emoji | 300 |
| Help message sent | 120 |
| Error setting reaction emoji | 30 |

The reasoning behind these cooldowns are two-fold:
1. Reacting to every single message can make the chat cluttered.
2. The Discord API has a rate limit (i.e. a limit on how many actions AutoReact can perform in an amount of time). With these cooldowns, there is a decreased risk of hitting the limit.

All listed actions reset the same timer and measure against that. For example, receiving a message about an error setting the reaction emoji will make one unable to receive a reaction from AutoReact for five minutes. Note that the user can still opt to disable AutoReact or properly set their reaction emoji in that time.