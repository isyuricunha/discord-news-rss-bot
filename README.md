# Discord News RSS Bot

[![CI](https://github.com/isyuricunha/discord-news-rss-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/isyuricunha/discord-news-rss-bot/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/isyuricunha/discord-news-rss-bot)](https://github.com/isyuricunha/discord-news-rss-bot/releases)
[![License](https://img.shields.io/github/license/isyuricunha/discord-news-rss-bot)](LICENSE)

Discord News RSS Bot is a small Go service that watches RSS and Atom feeds and posts new articles to a Discord channel through a webhook. It stores what it has already posted in SQLite, sends one native rich embed per article, and runs as a single static binary or a minimal non-root container. No bot token is needed: a Discord webhook is the only credential.

![A posted article as it appears in Discord](https://github.com/user-attachments/assets/92fd09d5-cb52-460a-a6a2-61617a434eac)

## Features

- RSS and Atom parsing through `github.com/mmcdole/gofeed`, with UTF-8, ISO-8859-1, and Windows-1252 legacy charset support
- Duplicate prevention by GUID, normalized link, fallback identity, and compatibility with v2 legacy hashes
- Native Discord embeds with clickable titles, category accent colors, feed-provided images, and publication timestamps
- HTTP caching with ETag and Last-Modified, bounded concurrency, and bounded retries that follow Discord 429 timing
- Mentions disabled on every payload with `allowed_mentions.parse=[]`
- Safe initial synchronization: fresh installs do not flood the channel with historical articles
- SQLite persistence with the CGO-free `modernc.org/sqlite` driver and automatic migration from v2 databases
- A `health.json` file checked by the same binary, with no external healthcheck tooling required
- Graceful SIGINT/SIGTERM shutdown and structured logging to stdout/stderr through `log/slog`

## Quick Start With Docker Compose

The container image is published to GHCR on every release, is public, and supports `linux/amd64` and `linux/arm64`:

```text
ghcr.io/isyuricunha/discord-news-rss-bot:latest
```

1. In Discord, open the target channel settings, create an **Incoming Webhook**, and copy its URL. The webhook URL is treated as a secret and is redacted from logs.

2. Create a `.env` file next to your `compose.yml`:

```env
DISCORD_WEBHOOK_URL=replace-with-your-discord-webhook-url

# Optional. Without these, the bot uses its bundled Brazilian news feeds.
# RSS_FEEDS=https://example.com/rss,https://example.org/feed
```

3. Create a `compose.yml`:

```yaml
services:
  discord-news-rss-bot:
    image: ghcr.io/isyuricunha/discord-news-rss-bot:latest
    container_name: discord-news-rss-bot
    restart: unless-stopped
    env_file: .env
    volumes:
      - discord-news-rss-bot-data:/app/data
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp

volumes:
  discord-news-rss-bot-data:
```

4. Start it and watch the first cycle:

```bash
docker compose up -d
docker compose logs -f discord-news-rss-bot
```

The startup and cycle lines look like this (counts depend on your feeds; a release image stamps its version where a local build prints `dev`):

```text
level=INFO msg="Discord RSS bot started" version=dev go=go1.27.4 feeds=25 database=/app/data/posted_hashes.db initial_sync_mode=skip
level=INFO msg="cycle complete" duration=3.568728262s feeds_attempted=25 feeds_successful=24 feeds_failed=1
```

`docker compose ps` reports the container as healthy once the built-in healthcheck passes. On the first start, the bot records current entries as already seen and posts nothing, which is expected with the default `INITIAL_SYNC_MODE=skip`. From the next poll onward, only genuinely new articles are posted. To update later:

```bash
docker compose pull && docker compose up -d
```

The image runs as user `65532:65532` from `scratch`, with its own healthcheck (`/discord-rss-bot healthcheck`) built in. The container writes only to `/app/data` and `/tmp`. If you prefer a bind mount instead of the named volume, give the host directory to that user first:

```bash
sudo chown -R 65532:65532 /path/to/discord-news-rss-bot-data
```

Do not use world-writable permissions for the data directory.

## Configuring Feeds

Feed URLs come from the environment (or the config file, see below). A universal list takes priority:

```env
RSS_FEEDS=https://example.com/rss,https://example.org/feed
```

Without `RSS_FEEDS`, category variables are used, and each category becomes part of the embed footer:

```env
RSS_FEEDS_NEWS=https://g1.globo.com/dynamo/rss2.xml,https://rss.uol.com.br/feed/noticias.xml
RSS_FEEDS_TECHNOLOGY=https://canaltech.com.br/rss/,https://rss.tecmundo.com.br/feed
RSS_FEEDS_SPORTS=https://globoesporte.globo.com/rss/ultimas/
RSS_FEEDS_BUSINESS=https://www.infomoney.com.br/rss/
RSS_FEEDS_POLITICS=https://www.gazetadopovo.com.br/feed/rss/republica.xml
```

If no feeds are configured at all, the bot uses its bundled Brazilian defaults:

- General news: G1, UOL, Band, CNN Brasil, Folha
- Politics and conservative: Gazeta do Povo, Jovem Pan, Diario do Poder, Pragmatismo Politico, Conexao Politica, Poder 360, Crusoe, Veja, Metropoles, O Antagonista
- Technology: Canaltech, Olhar Digital, Tecnoblog, Meio Bit, ShowMeTech, TecMundo, Adrenaline, Hardware.com.br, Tudo Celular, Oficina da Net

Publisher feed URLs change independently of this bot. Run `discord-rss-bot validate-feeds` after upgrades or whenever feed failures repeat; inside the Docker setup, that is `docker compose exec discord-news-rss-bot /discord-rss-bot validate-feeds`. Duplicate URLs are polled once per cycle.

## Configuration

Configuration precedence: process environment variables, then the file pointed to by `RSS_BOT_CONFIG` (default `/etc/discord-rss-bot/config.env`) when it exists, then defaults. The file is plain `KEY=VALUE` with support for comments and quoted values; shell syntax is not executed. In the suggested Docker setup, configuration happens through the environment; the config file path matters for native installs, and the compose example does not mount one.

| Variable | Default | Description |
| --- | --- | --- |
| `DISCORD_WEBHOOK_URL` | required | Discord webhook URL. |
| `RSS_BOT_CONFIG` | `/etc/discord-rss-bot/config.env` | Optional config file path. |
| `RSS_BOT_DATA` | `/var/lib/discord-rss-bot` (native), `/app/data` (container) | Data directory for the database and `health.json`. |
| `DB_FILE` | `<data>/posted_hashes.db` | Explicit SQLite database path. |
| `RSS_FEEDS` | unset | Comma-separated universal feed list. Takes priority over categories. |
| `RSS_FEEDS_*` | bundled defaults | Category lists: `NEWS`, `TECHNOLOGY`, `SPORTS`, `BUSINESS`, `POLITICS`. |
| `CHECK_INTERVAL` | `300` | Poll interval in seconds or Go duration, for example `300` or `5m`. |
| `POST_DELAY` | `3` | Delay between successful Discord posts. |
| `COOLDOWN_DELAY` | `60` | Fallback delay when Discord returns no retry time. |
| `MAX_POST_LENGTH` | `1900` | Compatibility cap for combined embed text. Discord embed limits are always enforced. |
| `MAX_CONTENT_LENGTH` | `800` | Max cleaned summary length in the embed description. |
| `FEED_TIMEOUT` | `30` | Per-feed request timeout. |
| `INITIAL_SYNC_MODE` | `skip` | First-seen behavior: `skip`, `latest`, or `backfill`. |
| `INITIAL_SYNC_MAX_POSTS` | `1` | Max backfill posts per feed on first sight. |
| `MAX_ENTRIES_PER_FEED` | `20` | Max entries inspected per feed per cycle. |
| `MAX_POSTS_PER_CYCLE` | `10` | Global post cap per cycle. |
| `MAX_CONCURRENT_FEEDS` | `5` | Feed fetch concurrency limit. |
| `POST_RETENTION_DAYS` | `365` | Article record retention; `0` disables deletion. |
| `MAX_FEED_BYTES` | `10485760` | Max accepted feed response size. |
| `DISCORD_MAX_RETRIES` | `5` | Retries after the first Discord attempt. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, or `error`. |
| `LOG_FORMAT` | `text` | `text` or `json`. |
| `HEALTH_MAX_AGE` | `0` | `0` derives a staleness limit from `CHECK_INTERVAL`; otherwise seconds or Go duration. |

The legacy variables `RSS_BOT_LOGS`, `LOG_FILE`, `RSS_BOT_PID`, and `DATA_DIR` are accepted so old environments keep validating, but v3 logs only to stdout/stderr and does not manage PID files.

## Initial Synchronization

For a feed seen for the first time, the bot records current entries as seen and, depending on `INITIAL_SYNC_MODE`:

- `skip` (default): posts nothing.
- `latest`: posts only the newest current entry.
- `backfill`: posts up to `INITIAL_SYNC_MAX_POSTS`, oldest to newest.

All modes mark the remaining first-seen entries as seen, so adding feeds never floods the channel.

## Command Line

| Command | Purpose |
| --- | --- |
| `discord-rss-bot` or `discord-rss-bot run` | Run the poller (the container entrypoint). |
| `discord-rss-bot validate-config` | Check configuration without fetching feeds or posting. |
| `discord-rss-bot validate-feeds` | Fetch configured feeds; non-zero exit if any feed fails. Does not need a webhook or the database. |
| `discord-rss-bot healthcheck` | Read `health.json` and query the SQLite database read-only. Used by the container healthcheck. |
| `discord-rss-bot version` | Print build version, commit, and date. |

Inside the suggested Docker setup there is no host binary; run commands against the running container instead, for example `docker compose exec discord-news-rss-bot /discord-rss-bot version`.

## What the Bot Does Not Do

- It posts only through a webhook. It cannot read messages, respond to commands, or join servers.
- It does not fetch or scrape article webpages, download or rehost images, or call external favicon or image proxy services. Images come only from RSS/Atom metadata.
- It exposes no HTTP management port. It talks only to configured feed URLs and the configured Discord webhook.

## Data and Health

The SQLite database lives at `<RSS_BOT_DATA>/posted_hashes.db`, and the health file at `<RSS_BOT_DATA>/health.json`, written with an atomic rename. A v2 Python database is migrated automatically inside a transaction, and legacy hashes keep working for duplicate detection.

The healthcheck fails when `health.json` is missing or malformed, the last completed cycle is stale, the SQLite database cannot be opened read-only, or three or more consecutive cycles had every attempted feed fail.

## Native Installation

### Linux

Build or download the `linux/amd64` or `linux/arm64` release archive, then run the hardened installer:

```bash
sudo scripts/install-linux.sh --binary ./discord-rss-bot --webhook-url "<webhook-url>"
sudo systemctl start discord-rss-bot
sudo systemctl status discord-rss-bot
```

The installer copies the binary to `/usr/local/bin/discord-rss-bot`, writes `/etc/discord-rss-bot/config.env` with private permissions, installs a hardened systemd service, and stores state under `/var/lib/discord-rss-bot`. To remove it:

```bash
sudo scripts/uninstall-linux.sh            # keep config and data
sudo scripts/uninstall-linux.sh --purge    # also remove config and data
```

### Windows

Download the `windows/amd64` release archive, extract it, and run:

```powershell
$env:DISCORD_WEBHOOK_URL="<webhook-url>"
.\discord-rss-bot.exe run
```

To register a scheduled task with the built-in Windows Task Scheduler, run PowerShell as Administrator:

```powershell
.\windows\install.ps1 -WebhookUrl "<webhook-url>" -ExecutablePath .\discord-rss-bot.exe
Start-ScheduledTask -TaskName DiscordRSSBot
```

## Upgrading From v2

Read [MIGRATION.md](MIGRATION.md) before upgrading. At minimum: stop the v2 service, back up `posted_hashes.db`, replace the runtime with the v3 binary or image, keep `RSS_BOT_DATA` or `DB_FILE` pointing at the existing database, then check the logs and run `discord-rss-bot healthcheck`. Python, pip, virtual environments, file logging, PID files, logrotate, and DockerSlim are no longer used.

## Build From Source

```bash
go mod tidy
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" ./cmd/discord-rss-bot
```

Cross-build examples:

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o dist/discord-rss-bot-linux-amd64 ./cmd/discord-rss-bot
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags="-s -w" -o dist/discord-rss-bot-linux-arm64 ./cmd/discord-rss-bot
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o dist/discord-rss-bot-windows-amd64.exe ./cmd/discord-rss-bot
```

Tests use temporary SQLite databases and httptest servers and do not require real Discord or RSS endpoints:

```bash
go vet ./...
go test ./...
go test -race ./...
go test -cover ./...
```

## Troubleshooting

- `DISCORD_WEBHOOK_URL is required`: set the environment variable or put it in the config file.
- Healthcheck reports stale: inspect the service logs; cycles are probably failing to complete.
- Feed failures repeat: run `discord-rss-bot validate-feeds`, then verify the feed URL, timeout, charset, and response size. Sensitive URL query values are redacted in logs.
- No posts after the first start: expected with `INITIAL_SYNC_MODE=skip`.
- Bind-mount permission errors: the container user is `65532:65532`; chown the host directory to that user.
- Logs: `docker compose logs -f discord-news-rss-bot` in Docker, `journalctl -u discord-rss-bot -f` under systemd.

## Security Notes

- Mentions are always disabled with `allowed_mentions.parse=[]`, and RSS text is cleaned so mention-like strings and disruptive Markdown cannot control the card presentation.
- Webhook secrets and sensitive feed URL query values are redacted from logs.
- Feed response size, retry loops, post loops, and concurrency are all bounded.
- The production container is non-root, built from `scratch`, and the suggested compose file drops capabilities, sets `no-new-privileges`, and mounts the root filesystem read-only.

## License

Released under the GNU Affero General Public License v3.0. The [LICENSE](LICENSE) file is the source of truth.
