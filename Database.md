The persistent database is based on SQLite3, while the database used to store cooldown timers is a dictionary in memory.

## SQLite3

All SQL queries are run from the "Database functions" portion of the code in order to support the ability to change databases, should that ever be required. This database is meant to store user preferences.

### Tables

As of v1.0, the database has a single table: `emojis`.

`emojis` has two columns: `user` and `emoji`. `user` consists of integers that represent a user's Discord ID. `emoji` consists of strings of single character length that represent a user's emoji preference.

## Cooldown Dictionary

The cooldowns are stored in the Python Dictionary `last_message`. `last_message` keys are integers that represent a user's Discord ID. The values are Discord `timedate` objects that represent the time that the last reaction or message was performed for a user.

Note that due to being a dictionary stored in memory, this will be lost anytime the bot is restarted. This is by design to decrease performance overhead as no cooldown lasts longer than five minutes.