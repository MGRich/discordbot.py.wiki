# How to Setup
`discordbot.py` is very easy to setup, and requires little effort at all.
## Preperations
1. Create a new folder. (optional)
2. Go to the folder you want your bot to be in, and create a `settings.json` and a `requirements.txt`.
3. In the `requirements.txt`, add "discordbot.py" inside it and you should be good.
4. Create your `settings.json` like this: 

```json
{
  "meta": {
    "owner": "YOUR_ID",
    "prefix": "this can also be in lists",
    "description": "Optional description of the bot."
  },
  "credentials": {
    "token": "BOT_TOKEN",
    "client_id": "BOT_CLIENT_ID"
  }
}
```
Remember, **never leak your token or your bot token.**

## The Bot

Now that you have rprpared the bot, you can now create the bot.
1. Create a `bot.py` or whatever you wanna call it, it can be anything you like.
2. Edit that `bot.py` to match this at the start:

```python
import discordbot
import asyncio

bot = discordbot.DiscordBot()
```
..and like this at the end:

```python
bot.start()
```
These are the things that will get your bot up and running.

