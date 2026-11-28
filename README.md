# DK Music Bot

A Telegram voice-chat music bot using yt-dlp with your own YouTube cookies for media extraction. No third-party music extractor API is used.

**Developer:** [@massom_bacha](https://t.me/massom_bacha)  
**Support:** [Support group](https://t.me/+sEv0qBVqxjc0NDhl)  
**Updates:** [Updates channel](https://t.me/+PJFhQTIsbdY3YjU1)

## Features

- Audio playback: `/play`, `/cplay`
- Video playback: `/vplay`
- Force playback: `/playforce`, `/cplayforce`, `/vplayforce`
- Playback controls: `/pause`, `/resume`, `/skip`, `/stop`, `/queue`
- Group authorization, sudo controls, broadcasts and linked-channel playback

## Required environment variables

Set these in Railway/Render Variables or your local `.env`:

| Variable | Description |
|---|---|
| `API_ID` | Telegram API ID from [my.telegram.org](https://my.telegram.org) |
| `API_HASH` | Telegram API hash |
| `BOT_TOKEN` | Bot token from [@BotFather](https://t.me/BotFather) |
| `OWNER_ID` | Your Telegram numeric user ID |
| `LOGGER_ID` | Telegram log group ID; add the bot there as admin |
| `MONGO_DB_URI` | MongoDB Atlas connection URI |
| `STRING_SESSION` | Pyrogram string session for the assistant user account |
| `YOUTUBE_COOKIES` | Complete Netscape-format YouTube cookies.txt contents |

Only `YOUTUBE_COOKIES` or `COOKIE_URL` is needed for YouTube authentication. `COOKIE_URL` is an alternative to pasting the cookie contents directly. Other assistant sessions are optional.

## YouTube cookies setup

1. Export your own YouTube cookies in Netscape `cookies.txt` format using a trusted browser export method.
2. In Railway, open **Variables** and add `YOUTUBE_COOKIES`.
3. Paste the complete contents of your `cookies.txt`, including the header and cookie rows.
4. Keep the value private and redeploy.

Alternatively, set `COOKIE_URL` to a privately hosted raw text URL containing your Netscape cookies file. The bot downloads it at startup.

**Cookies are required.** Startup will stop if neither cookie variable is configured. The downloader uses yt-dlp with the configured cookie file; the external extractor API path is disabled. YouTube cookies can expire and may need to be exported again. YouTube may still block extraction. Use only an account you control and follow YouTube's terms.

Never send cookies in Telegram, chat, screenshots, public paste sites, or GitHub. Treat them like passwords: anyone with them may access your signed-in YouTube account.

## Deploy on Railway

1. Create a Railway project from this repository.
2. Add all required Telegram/MongoDB variables and `YOUTUBE_COOKIES`.
3. Deploy using the included Dockerfile.
4. Add the bot to your Telegram log group and make it an administrator.
5. Add the bot and assistant account to your target group; grant voice-chat permissions.
6. Start a voice chat and use `/play song name`.

## Local / Termux

Install Python dependencies and FFmpeg, copy `.env.example` to `.env`, fill in the required values, then run:

```bash
pip install -r requirements.txt
python3 -m ArtistMusic
```

## License

See [LICENSE](LICENSE) for the upstream license and copyright notices.
