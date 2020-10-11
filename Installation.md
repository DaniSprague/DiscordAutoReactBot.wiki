## Add the Hosted Installation to Your Server

[Click here](https://discord.com/oauth2/authorize?client_id=701967721960570912&permissions=68672&scope=bot) to invite the bot (AutoReact#6384) to your server! You must have "Manage Server" permissions to do so.

## Docker Installation

Docker must already be installed.

1. Pull this repository onto a local machine.
2. Create the `.env` file with the private key info.
    * The `.env` file should be in a different directory with itself only.
    * The format of `.env` should be two lines as follows:

    ```none
    DISCORD_TOKEN=[PRIVATE_TOKEN]

    ```

    * The private token can be found on the Discord Developer Portal
3. Run ```docker build -t auto-react .``` with the working directory set where this repository was pulled.
4. Run ```docker run -dp 80:80 -v <directory where .env is>:/usr/src/autoreact/bind auto-react```.

The log file and database will be stored in the directory where the env is.

## Manual Installation (not recommended)

In order to get AutoReact running on a local machine, the following steps should work:

1. Pull this repository onto a local machine.
2. Create the `.env` file with the private key info.
    * The `.env` file should be in the same directory as `bot.py`.
    * The format of `.env` should be two lines as follows:

    ```none
    DISCORD_TOKEN=[PRIVATE_TOKEN]

    ```

    * The private token can be found on the Discord Developer Portal

3. Install [`discord.py`](https://discordpy.readthedocs.io/en/latest/index.html), [`emoji`](https://github.com/carpedm20/emoji/), and [`python-dotenv`](https://saurabh-kumar.com/python-dotenv/) using a Python package manager.
4. Run `bot.py` from a command line.

[This article](https://realpython.com/how-to-make-a-discord-bot-python/) provides additional details on handling the Discord Developer Portal to get the bot running on a local installation. It also covers how to add the bot to a Discord server.
