## Installation on a local machine
1. Required version of python: `python 3.10.X`
2. Download the latest [release](https://github.com/EugeneAlWin/fit-telegram-bot/releases) to your local machine:
3. Create an `.env` file in the env folder and enter the data using the example from the `.env.dist` file (The project uses a PostgreSQL database)
    * `API_TOKEN` - Telegram bot token. You can get it [here](https://t.me/BotFather).
    * `DB_URI` - PostgreSQL database URI.
    * `CHAT_TO_NOTIFY` - Telegram chat ID (chat for chatting) (chat ID can be found out with the [IDBot](https://t.me/username_to_id_bot)).
    * `NEWS_CHAT` - Telegram chat ID (Channel for news) (Messages from VK are forwarded here).
    * `DEFAULT_ADMIN` - Telegram nickname of the user who owns the bot.
    * `GROUP` - Name of the group (ISIT 3-1).
    * `VK_TOKEN` - Token from the VK page. ПYou can get it [here](https://vkhost.github.io/). I recommend choosing the Kate Mobile app and using an unused page. Required permissions: Access at any time and access to read messages.
    * `VK_PEER_ID` - VK Chat ID with news. Calculated as 2000000000 + chat ID. Example: 2000000158. You can see the ID in the address bar (begins with "с". Example: vk.com/im?sel=c158. Write only numbers).
    * `TZ` - Time zone. Not required in the project, used for the server on [heroku.com](https://www.heroku.com). Example: Europe/Minsk.
4. Install all the dependencies from the requirements.txt (`pip3 install -r requrements.txt`, from the root folder)
5. Run the bot with the command `python index.py`

## Bot Deployment Guide at [heroku.com](https://www.heroku.com) (Actual as 05.10.2022)
- Create an account (new account has ~450 free hours for a month, but you can get 1000 just by adding a debit card).
- Create an application by following the instructions on the website.
- Upload the code to the platform.
- Install the `Heroku Postgres` database (extension).
- On the `Settings` tab, add all necessary environment variables.
- On the `Resources` tab, start the application.

## Available commands:
### For everyone:

- Get a list of all commands.
- Display the list of groups and subgroups.
- Display the selected subgroup's Labs Quene.
- Get a reminder list.
- Display a list of superusers.
- Sending the schedule of the dean's office.
- Sending a timetable document (pdf).

### For admins:

- Rewriting the group list.
- Generating a Lab Queue.
- Set a group reminder.
- Delete group reminder.
- Grant administrator rights to the selected user.
- Revoke the user's administrator rights.