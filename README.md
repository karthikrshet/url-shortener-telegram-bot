# URL Shortener Telegram Bot

A Telegram bot that shortens the links in your messages with a shortener that runs on AdLinkFly, and posts them to your channels. Python, Pyrogram and MongoDB.

**Based on [URL-Shortener-V2](https://github.com/kevinnadar22/URL-Shortener-V2) by [Kevin Nadar](https://github.com/kevinnadar22)**, which is licensed under the GNU AGPL v3. This copy has the settings of moneycase, and reads all credentials from the environment. Please give your star to the original.

## Start

You need Python 3.10 or newer, a MongoDB database, and an API ID and hash from <https://my.telegram.org>.

```bash
git clone https://github.com/karthikrshet/url-shortener-telegram-bot.git
cd url-shortener-telegram-bot
pip install -r requirements.txt
cp .env.example .env      # and fill it in
python main.py
```

`config.py` lists every setting. More ways to run it are in [guides](guides).

## Commands

| | |
| --- | --- |
| Everybody | `/start` `/help` `/about` `/method` `/api` `/base_site` `/header` `/footer` `/username` `/banner_image` `/include_domain` `/exclude_domain` `/settings` `/account` `/status` |
| Administrators | `/stats` `/logs` `/ban` `/unban` `/info` `/restart` |

## License

[GNU AGPL v3.0](LICENSE), like the original. If you run a changed version as a service, you have to offer its source code to the people who use it.
