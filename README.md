# telegram-ios-mod

Unofficial personal build of [Telegram for iOS](https://github.com/TelegramMessenger/Telegram-iOS) (GPL-2.0).
Not affiliated with Telegram.

- `.github/workflows/build.yml` builds an IPA from a pinned upstream commit.
- `patches/` holds the changes applied on top of it.

The build needs the repository secrets `TELEGRAM_API_ID` and `TELEGRAM_API_HASH`
(from <https://my.telegram.org/apps>).
