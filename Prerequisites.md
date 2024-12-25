# Prerequisites

Before deploying `ciraag`, we have to make sure, we met software and variable requirements. These requirements include,

## Software

As core software, we will need,

- [Git](https://git-scm.com/)
- [Python](https://www.python.org/)

> It is recommended to use the latest version of these tools to avoid unknown issues. We, on the developer side, always try to use the latest versions as much as possible.

Optionally, we may need a text editor, and other software according to the needs of you guys!

## Environment variables

The variables mentioned below are required to deploy `Ciraag`. These variables must be assigned, otherwise the bot will not function as intended. Here's an example `.env` to take as reference alongside short description.

```shell
api_id=00000000000000
api_hash=06fsgjj79
string_session=hjsdhsdhhjds=
command_handler=.
ciraag_gallery=-10098588595095
bot_token=499494:HSDHSHDsfdfdsd
assistant_bot_username=@asyourwish_bot
owner_id=7589595
```

### api_id and api_hash (string)

These are unique identifiers for your Telegram application, required to authorize the bot's interaction with Telegram servers.

> Visit [my.telegram.org](https://my.telegram.org/), log in, and create a new application to retrieve your api_id and api_hash.

### string_session (string)

A session string representing your login credentials for the bot. It allows Ciraag to authenticate without requesting a phone number or verification code each time.

> Run the Python script `string_session.py` inside our repo to generate this value.

### command_handler (character)

Defines the prefix for bot commands. For example, if set to `.`, a user can invoke commands like `.help` or `.ping`. 

> For example, `command_handler=.` will use the period (`.`).

### ciraag_gallery (integer)

A personal group link used by the bot to temporarily store protected photos shared on Telegram if you want.

> use @MissRose_bot or any group helper bot and `/id` command to figure it out.

### bot_token (string)

A unique token that authenticates and connects the bot to Telegram's Bot API. 

> Obtain this value from @BotFather on Telegram. Simply create a new bot, or use an existing bot!

### assistant_bot_username (string)

The username of your assistant bot, including the @ prefix (e.g., @your_assistant_bot). Required for Ciraag's functionalities to coordinate with the assistant bot.

> Obtain it from the @BotFather, which is also used to generate the `bot_token`.

### owner_id (integer)

The Telegram user ID of the bot owner. It Grants the owner special privileges and protects the account from unauthorized requests.

> Use a bot like @userinfobot to find your Telegram user ID. Simply send `/start/` command.

## Security Considerations

- Keep all credentials, especially api_id, api_hash, string_session, and bot_token, confidential.

- Do not share your .env file publicly or upload it to a public repository.

> For further assistance, refer to the bot's source code or reach out to the bot's developer.

