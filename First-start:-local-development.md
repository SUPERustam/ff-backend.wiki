0. `cp .env.example .env`
1. `docker network create ffmemes_network`
2. Fill out these keys:
```sh
PREFECT_API_KEY # from your team
PREFECT_API_URL # from your team

TELEGRAM_BOT_USERNAME # get bot from https://t.me/BotFather
TELEGRAM_BOT_TOKEN # get token from https://t.me/BotFather 
MEME_STORAGE_TELEGRAM_CHAT_ID # you can use any chat even your personal account: use https://t.me/ShowJsonBot to learn your chat_id
MYSTIC_TOKEN # from your account in mystic or from your team
```
3. `docker-compose up -d --build` – Do it every time, when change any code in repo
4. Address of your local Postgres db:
```sh
postgresql://app:app@localhost:65432/app
```


## Start parsing
