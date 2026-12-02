# Discord Live Alert Bot: plan and requirements

## What it does
- Posts in a chosen Discord channel when a watched YouTube or TikTok account goes live, with an optional role ping. Each stream is announced once.
- Mods add and remove accounts with slash commands. No code changes are needed.
- Anyone can run `/livenow` to see who's live right now.
- Costs nothing: free bot account, free code, free hosting.

## Requirements

| Item | Details | Cost |
|---|---|---|
| Discord bot account | Created in the Discord Developer Portal | Free |
| Bot code | `bot.py`, `checkers.py`, `requirements.txt` (already built) | Free |
| Python 3.10+ | Installed on the server that runs the bot | Free |
| Always-on server | Google Cloud e2-micro (recommended), Oracle Cloud Always Free, or Bot-Hosting.net | Free (Google and Oracle need a card at signup) |
| Server permissions | Someone with Manage Server to invite the bot | — |
| Bot permissions | View Channels, Send Messages, Embed Links in the alert channel | — |
| Ping role (optional) | A "Live Alerts" role with "Allow anyone to @mention" turned on | — |

## Build steps
1. **Create the bot.** In the Developer Portal: New Application → Bot → copy the token and keep it secret.
2. **Invite it to the server.** Under OAuth2 → URL Generator, choose the scopes `bot` and `applications.commands` plus the 3 permissions in the table, then open the generated link.
3. **Set up hosting.** Create the free server and install Python and the requirements.
4. **Deploy and run.** Upload the files, set `DISCORD_TOKEN`, start `bot.py`, and set it to restart on its own after a crash or reboot.
5. **Configure in Discord:**
   - `/live channel #announcements`
   - `/live role @Live Alerts` (optional)
   - `/live add` for each YouTube or TikTok account
   - `/live test` to confirm posting and the ping work
6. **Test on a real stream**, on both YouTube and TikTok, before the mods stop announcing by hand.

## Commands

| Command | Who | Purpose |
|---|---|---|
| `/live add` / `remove` / `list` | Mods (Manage Messages) | Manage watched accounts |
| `/live channel` / `role` | Mods | Choose the alert channel and ping role |
| `/live test` | Mods | Post a sample alert |
| `/livenow` | Everyone | Check who's live now (once per 30 seconds per server) |

## Limits and risks
- **Alert delay:** up to about 90 seconds after a stream starts. You can change this with `CHECK_INTERVAL`, but keep it at 60 seconds or more.
- **Capacity:** about 30 accounts with no changes, about 30–50 with a longer interval. Past 50, the code should be updated to spread the checks out.
- **TikTok is the fragile part.** There's no official API, so TikTok can break detection without warning. Fixes would only touch `checkers.py`.
- **Hosting:** if the server stops, the alerts stop. Free tiers can change their terms, as Oracle has recently.
- **Still to test:** the real Discord connection and the live YouTube and TikTok checks. Only the internal logic has been tested so far.

## Next decisions
1. Which free host to use: Google Cloud, Oracle Cloud, or Bot-Hosting.net.
2. Roughly how many accounts you'll track. If it's more than 30–40, add spread-out checks first.
