# Cogs
Cogs are very useful in bot making, and are easily included in `discordbot.py`.
## Setting it up
The easiest way to set a cog up is through JSON.
1. Create a "cogs" folder where your `bot.py` is.
2. Open your `settings.json`, and after closing `credentials`, add a comma and `cogs` like so.

```json
"credentials": {
    "some": "code"
  },
  "cogs": ["cogs.cog_name"]
}
```

3. Go to the cogs folder and create another python file. It can be any name you want.
4. Replace `cog_name` with your cog's name in the `settings.json`.
5. In the new cog, add an `import discord` and `import asyncio` to keep commands working.
6. Add a `Class Cog:`, only with "Cog" being your cog name.