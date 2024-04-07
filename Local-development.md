# First start

0. `cp .env.example .env`
1. `docker network create ffmemes_network`
2. Fill out these keys:
```bash
PREFECT_API_KEY # from your team
PREFECT_API_URL # from your team

TELEGRAM_BOT_USERNAME # get bot from https://t.me/BotFather
TELEGRAM_BOT_TOKEN # get token from https://t.me/BotFather 
MEME_STORAGE_TELEGRAM_CHAT_ID # you can use any chat, even your personal account: use https://t.me/raw_data_bot to learn your chat_id. In this chat_id bot will send memes to upload to tg

ADMIN_LOGS_CHAT_ID=-1234  # tg chat id for admin logs, recommended to do
MYSTIC_TOKEN # from your account in mystic or from your team
```
3. `docker-compose up -d --build` – Do it every time, when change any code in repo
4. Address of your local Postgres db:
```bash
postgresql://app:app@localhost:65432/app
```

# Start parsing tg
0. Add sources to `meme_source` with `parsing_enabled`.

*Alternative:* Make yourself admin via db: `user.type = “admin”`, then you can send links to sources in your tgbot to uploud memes from VK/Telegram
1. Run this code via `docker compose exec app ipython`
```python
from src.flows.parsers.tg import parse_telegram_sources
a = await parse_telegram_sources()
```
2. View tables `raw*` and `memes` to check results


# Start bot
1. Setup bot using instruction

*For turn on inline mode in bot, you need to turn on inline mode in [BotFather](https://t.me/BotFather)*

2. Comment this line in `src/tgbot/handlers/language.py`
```python
await clear_meme_queue_for_user(update.effective_user.id)
```
3. Run bot using docker
4. Parse some memes. You need to have at least a few memes with status "ok" and type "image"