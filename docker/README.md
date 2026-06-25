# Running TLG_JoinCaptchaBot with Docker

This builds and runs the bot **from the local source tree** (your current
branch), not from a GitHub clone. The image bundles `ffmpeg` and the
cairo/pango libraries required by the animated `video` captcha mode.

## Pre-requisites

- [Docker](https://docs.docker.com/get-docker/).
- A Telegram bot token from [@BotFather](https://t.me/BotFather). The bot must
  be allowed into groups and have **group privacy disabled**, otherwise it
  cannot read group messages.

## Build

The build context must be the **repository root** so the local source is
copied into the image. From the repo root:

```bash
docker build -f docker/Dockerfile -t captcha-bot .
```

Or, from this `docker/` directory:

```bash
make build
```

## Run

```bash
docker run -d --name captcha-bot --restart unless-stopped \
    --env CAPTCHABOT_TOKEN="XXXXXXXXX:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX" \
    --env CAPTCHABOT_OWNER="@YourUsername" \
    -v captcha-bot-data:/srv/app/src/data \
    captcha-bot
```

Instead of inline `--env` flags, you can keep your settings in a file: copy
[`.env.example`](../.env.example) to `.env`, fill it in, and run with
`--env-file .env` (the `.env` file is git-ignored, so your token stays local):

```bash
cp .env.example .env   # then edit .env
docker run -d --name captcha-bot --restart unless-stopped \
    --env-file .env \
    -v captcha-bot-data:/srv/app/src/data \
    captcha-bot
```

The `-v` volume persists chat configuration and allowed-user/group lists
across rebuilds. Check status and logs:

```bash
docker ps
docker logs -f captcha-bot
```

Stop and remove:

```bash
docker stop captcha-bot && docker rm captcha-bot
```

## Configuration

Every `CAPTCHABOT_*` setting in [`src/settings.py`](../src/settings.py) can be
overridden with an environment variable of the same name (env vars take
priority over the file). Pass them with `--env` as shown above. The bot uses
long-polling by default, so no inbound ports are required.

## Token security

Anyone with your bot token can control the bot. After running, clear shell
history lines containing the token (`history -d <line>`).
