# Wiki Page

## Contents

- [Generating a UUID](https://github.com/Zzz9194/disro/wiki/_new#generating-a-uuid)
- [Creating & Inviting a Discord Bot](https://github.com/Zzz9194/disro/wiki/_new#creating--inviting-a-discord-bot)

***

## Generating a UUID

You can go to [uuidgenerator.net](https://www.uuidgenerator.net/version4) and you will be greeted by a page like below

<img width="750px" src="https://cdn.discordapp.com/attachments/690619490559328306/839893656394792990/unknown.png" />

You can then simply copy the UUID and use it as a `serverApiKey`!

***

## Creating & Inviting a Discord Bot

* Go to the [discord applications page](https://discord.com/developers/applications) (assuming you're logged in)

* Press the `New Application` button highlighted below

<img width="750px" src="https://cdn.discordapp.com/attachments/690619490559328306/839894495260311572/unknown.png" />

* Give your app a name (this will not reflect your bots' user name)

* You should now be on your app page, head over to the `Bot` section highlighted below

<img width="750px" src="https://cdn.discordapp.com/attachments/690619490559328306/839895637004386364/unknown.png" />

* Press the `Add Bot` button to create the bot user, highlighted below

<img width="800px" src="https://cdn.discordapp.com/attachments/690619490559328306/839896501483470918/unknown.png" />

* _**!**_ If at this point Discord says `Too many users have this username`, you must go back to the `General Information` page and change the name of your app to something more unique

* Once you've created your bot, it will be created given the same username as your app (this can be changed).
You must: 
    * Copy the bot token (Save it for later) _**!**_ Make sure no one else knows it or they could take over your bot :|
    * Enable both gateway intents (This is just to tell discord that we do need all of the guild members & presence related data)

Navigating the page is highlighted below

<img width="750px" src="https://cdn.discordapp.com/attachments/690619490559328306/839897379289563176/unknown.png" />

* Now you need to invite your bot into your server, head over to the `OAuth2` section you must've seen by now

<img width="400px" src="https://cdn.discordapp.com/attachments/690619490559328306/839898374404309052/unknown.png" />

* Once on the `OAuth2` section, scroll down to the `OAuth2 URL Generator`, and select the `Bot` param

<img width="750px" src="https://cdn.discordapp.com/attachments/690619490559328306/839898773551185950/unknown.png" />

* Once you select the `Bot` param, you will notice a new selection menu appear below called `Bot Permissions`, go to that

You can give it any permissions you wish, but the params you **must** select for the Bot to function basically are highlighted

<img width="750px" src="https://cdn.discordapp.com/attachments/690619490559328306/839899536738222090/unknown.png" />

* You will then notice the URL above look something like this

```
https://discord.com/api/oauth2/authorize?client_id=482893045645384927&permissions=84992&scope=bot
```

* Copy the URL, open it in a new tab on your browser, and invite it to your server like you would with a normal bot.

***