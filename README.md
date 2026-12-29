# Discord Community Operations Bot

Use this bot to track booked playtime, settle completed hours, and run VALORANT scrims for up to ten players in Discord.

[Quick start](#quick-start) · [Ledger commands](#ledger-commands) · [Run a scrim](#run-a-scrim)

## From booking to settlement

**Illustrative example:** A player books three hours with a gaming companion named Nova. After a 90-minute session, a member reports the time. The bot replies privately with two balances:

| Action | Hours left to play | Hours awaiting settlement |
| --- | ---: | ---: |
| Staff credits 3 hours with `/添加陪玩` | 3 | 0 |
| A member reports 1.5 hours with `/报单` | 1.5 | 1.5 |
| Staff settles 1.5 hours with `/结算` | 1.5 | 0 |

Settlement clears completed hours without deducting them from the booking twice. The bot tracks hours, not payments. If a report exceeds the available balance, the bot counts only the remaining hours and tells the reporter. It rejects settlements above the pending balance.

> **Before using real records:** Use Discord command permissions to restrict `/添加陪玩` to staff and `/报单` to trusted reporters. Verify both with a non-staff test account. Do not rely on the [ledger](cogs/ledger.py) alone to enforce these boundaries.

## Quick start

Use a private test server and Python 3.10 or newer. The commands and bot replies are in Chinese. The English descriptions below explain the actions; type the Chinese command names in Discord.

1. Create a Discord bot, enable **Server Members Intent** in the Developer Portal, and install it on the test server with the `bot` and `applications.commands` scopes. Grant **View Channel** and **Send Messages** in the channels it will use.
2. Clone the repository and install the dependencies (macOS or Linux):

   ```bash
   git clone https://github.com/prprtracy/discord-bot-tracyused.git
   cd discord-bot-tracyused
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install 'discord.py>=2.4,<3' aiohttp Pillow
   ```

3. Create `config.py` next to [main.py](main.py). This example reads the token from the shell so it stays out of the file:

   ```python
   import os

   DISCORD_TOKEN = os.environ["DISCORD_TOKEN"]
   BOT_OWNER_ID = os.getenv("BOT_OWNER_ID", "")
   ```

   Keep `config.py` and credentials out of version control. Optionally set `BOT_OWNER_ID` to a trusted user's Discord ID. The bot does not load `.env` automatically. Configure log channels in Discord rather than through `LOG_CHANNEL_ID`.

4. From the repository root, start the bot in the same activated environment. In Bash, you can enter the token without displaying it or saving it in shell history:

   ```bash
   read -rsp 'Discord bot token: ' DISCORD_TOKEN
   echo
   export DISCORD_TOKEN
   python main.py
   ```

   Look for a successful `[同步]` line for your server and then `Bot 已上线` (bot online). If only the online message appears, check the server sync output before trying commands.
5. As a server administrator or the configured bot owner, run `/设置管理身份组` (set staff role) and select a role. Give yourself that role if needed. Run `/查询` (list balances) to check access.

The configured owner passes the [staff checks](utils.py) across servers. Server administrators can set the role, but administrator status alone does not pass those checks. Scrim configuration uses **Manage Server** separately.

## Ledger commands

| Command | Who can use it | What it does |
| --- | --- | --- |
| `/添加陪玩` | Restrict to staff in Discord | Create or top up a nickname. Enter `昵称` (nickname), `礼物` (gift), `类型` (casual `娱乐` or skill-based `技术`), and `时长` (hours). |
| `/报单` | Members | Report completed hours by nickname. Enter 90 minutes as `1.5`. |
| `/绑定账号` | Staff or owner | Link a nickname to a Discord account. |
| `/查询我的剩余时长` | Members | Privately check balances for nicknames linked to your account. |
| `/查询` · `/查询结算` | Staff or owner | List remaining hours or hours awaiting settlement, respectively. |
| `/结算` | Staff or owner | Mark a specified number of pending hours as settled. |
| `/历史记录` | Staff or owner | Review actions for one nickname. |
| `/修改记录` · `/删除记录` | Staff or owner | Correct fields or delete a record. |
| `/导出` | Staff or owner | Download an Excel workbook with account identifiers, nicknames, gifts, and balances. |

## Run a scrim

A member with **Manage Server** first runs `/设置内战频道` (set scrim channel). Give the bot **Embed Links** and **Attach Files** there. For team voice rooms it also needs **Manage Channels**, **Move Members**, and **Connect** in the relevant channels.

1. **Open signups.** Join the voice channel where everyone should regroup, then run `/趣味内战` (host a scrim). The host takes the first slot. Players join through the numbered announcement. Signups close at ten, but the host can start with fewer.
2. **Pick teams.** Confirm the roster in the private host panel and select Team A. Everyone else joins Team B. Team A gets the extra player if the count is odd. Reopen the panel with `/内战管理` (manage your scrim) and the round number.
3. **Draw challenges.** Players privately draw a unique rule, such as using only shotguns. If a prompt expires, click `查看我的分队` (view my team) on the announcement. Once everyone draws, the bot posts the assignments. The host can reroll a player before locking the results.
4. **Play and regroup.** Pick a map or draw one at random from 13 maps. Starting the match posts the lineups and moves connected players into team voice rooms. At the end, the host selects the winner. The bot returns participants still in those rooms to the original channel, removes the rooms, and posts a victory card.

Use `/查看被动列表` (list challenges) to inspect the server’s pool. Members with **Manage Server** can replace the [46 defaults](scrim_passives.py) with `/添加内战被动` (edit challenges), one rule per line. For ten players, provide at least eleven distinct rules to leave one spare for rerolls.

For matchup cards, install a Chinese font supported by [scrim_card.py](scrim_card.py), such as `fonts-noto-cjk` on Debian or Ubuntu. If matchup rendering raises an `OSError`, the bot sends the map image with text rosters instead.

## Server settings and privacy

Staff or the configured owner can run each channel setup command in its destination channel. Use the corresponding view command to check the selection.

| Destination | Set | View |
| --- | --- | --- |
| Ledger activity | `/设置日志频道` | `/查看日志频道` |
| Server joins and voice joins, moves, and exits | `/设置监听频道` | `/查看监听频道` |
| Welcome cards with member avatars | `/设置欢迎频道` | `/查看欢迎频道` |
| Member departures | `/设置离开频道` | `/查看离开频道` |

Use `/设置服务器显示` and `/查看服务器显示` to configure and inspect nickname, webhook, and avatar settings. Before enabling welcome cards, grant **Attach Files** and review the community-specific greeting in [cogs/events.py](cogs/events.py) and the artwork in [welcome_card.py](welcome_card.py).

[database.py](database.py) creates and migrates `ledger.db` in the working directory. Servers share one SQLite file. It contains balances, account bindings, operator history, server settings, and scrim state. Keep it on persistent storage and protect backups, webhook URLs, exports, and console logs. A private command reply does not prevent an activity entry from appearing in a configured log channel.

Use [main.py](main.py) for startup. The bundled `restart.py` targets a specific host and can stop unrelated Python processes.

## License and artwork

The original README states “MIT License © prprtracy.” The repository does not include a standalone license file. The [scrim module](cogs/scrims.py) credits Riot Games for VALORANT map artwork. Check third-party asset rights separately before redistributing images.
