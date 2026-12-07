# subgigs-noti

# Railway Variables

Set these four variables in your Railway service under **Variables**. All four are needed.

| Variable | What to put | What it means |
| --- | --- | --- |
| `Sheisfave` | Your SubsGigs username (a leading `@` is ignored) | The account the bot signs in to and watches campaigns as. Spot availability and whether you have already entered a campaign are checked against this account. |
| `FavouR6#` | Your SubsGigs password | Used to sign in again automatically whenever your session expires. If it is wrong or missing, the bot cannot run. |
| `9137601774:AAH8vTFEmPh9iyh202Tmn1hNX5nBFF986rg` | The token for your own Telegram bot (from @BotFather) | Identifies the bot that sends you alerts. Without it, no alerts are delivered. |
| `5333941311` | The chat ID of the Telegram chat that should receive alerts | Decides where alerts go. The bot also only answers commands (such as `/status`) from this chat. |

If `SG_USERNAME` or `SG_PASSWORD` is missing, the bot stops at startup. If `TELEGRAM_BOT_TOKEN` or `TELEGRAM_CHAT_ID` is missing, the bot still runs but sends nothing.
