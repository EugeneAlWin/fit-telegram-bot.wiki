## Installation on a local machine
1. Required version of python: `python 3.11.X`
2. Download the latest [release](https://github.com/EugeneAlWin/fit-telegram-bot/releases) to your local machine:
3. Create an `.env` file in the env folder and enter the data using the example from the `.env.dist` file (The project uses a PostgreSQL database)
* Token from the VK page? You can get it [here](https://vkhost.github.io/). I recommend choosing the Kate Mobile app and using an unused page. Required permissions: Access at any time and access to read messages.
4. Install all the dependencies from the requirements.txt (`pip3 install -r requirements.txt`, from the root folder)
5. Run the bot with the command `python index.py`

## Bot Deployment Guide at [heroku.com](https://www.heroku.com) (Actual as 14.06.2023)
- Create an account
- Link the card
- Create an application by following the instructions on the website.
- Upload the code to the platform.
- Install the `Heroku Postgres` database (extension).
- On the `Settings` tab, add all necessary environment variables.
- On the `Resources` tab, start the application.

## Bot Deployment Guide at [heroku.com](https://www.heroku.com) (Actual as 05.10.2022)
- Create an account (new account has ~450 free hours for a month, but you can get 1000 just by adding a debit card).
- Create an application by following the instructions on the website.
- Upload the code to the platform.
- Install the `Heroku Postgres` database (extension).
- On the `Settings` tab, add all necessary environment variables.
- On the `Resources` tab, start the application.

## Available commands:
All commands with parameters are displayed in tooltips.