## Core Functionality

Once the user sets their preferred emoji using `!AutoReact set`, then AutoReact will react to that user's messages with the set emoji in servers where AutoReact is enabled.

### Cooldowns

Anytime a message to a user is sent or a reaction is made, the cooldown timer is reset. While a cooldown is active, reactions and messages will not be sent to the user. The following table shows the cooldown times:

| Action | Cooldown (seconds) |
| --- | --- |
| Reaction to emoji | 300 |
| Help message sent | 120 |
| Error setting reaction emoji | 30 |