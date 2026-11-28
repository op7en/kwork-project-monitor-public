# Kwork Project Monitor

[Русский](README.ru.md)

A personal Telegram bot that monitors Kwork project digest emails in Gmail. It
extracts project listings, applies configurable rules in code, and sends
matching projects and listings that need review to the owner's private chat.

## Features

- Opt-in monitoring of new Gmail messages with a manual check from Telegram.
- Read-only Gmail API access through OAuth 2.0, with scope and account validation.
- Parsing of the supported Kwork HTML digest and rule-based classification.
- Persistent project deduplication and monitoring status across restarts.

## Tech stack

Node.js, TypeScript, grammY, Google APIs Client Library, SQLite via
`node:sqlite`, and Docker. HTML parsing uses `node-html-parser` and `css-tree`.
Tests use Vitest.

## Architecture and integrations

1. The Gmail client exchanges a refresh token for an access token, requires
   the `gmail.readonly` scope, rejects broader or unknown Gmail scopes, and
   verifies the mailbox against the configured account. The monitor uses the
   Gmail History API to find messages added after a saved cursor. Before
   fetching a message body, it checks the exact subject and the allowed
   sender in the message headers.
   [Gmail client](src/gmail/client.ts) · [Monitoring pass](src/monitor/pass.ts)
2. The parser extracts projects from the supported Kwork digest table. The
   filter classifies each project as `match`, `review`, or `exclude` using rules
   defined in code. [Parser](src/kwork/parser.ts) · [Rules](src/filters/rules.ts)
3. The bot uses Telegram Bot API long polling and handles commands only in the
   configured owner's private chat. It sends project
   cards for `match` and `review` and skips `exclude`. [Bot](src/bot/bot.ts)
4. The SQLite ledger records the Gmail cursor, monitoring opt-in, and delivery
   outcomes in `.local-state/`. It reserves a project ID before sending.
   Failed or ambiguous sends are recorded as
   `delivery_unknown` without automatic retries. [SQLite store](src/monitor/store.ts)

## Deployment and verification

The bot was successfully deployed as a Docker container on a Linux VPS. One
new Kwork digest produced five Telegram notifications. Later passes sent no
duplicates. After a container restart, monitoring resumed with the saved Gmail
cursor and all five delivery records.

A consistent SQLite backup and its guard files were restored from an encrypted
Restic repository into a separate directory. The restored files matched their SHA-256 hashes, and
SQLite `integrity_check` passed.

## Configuration and startup

Use Node.js 24.x or 26+ and npm. From the repository root, install the
dependencies and create a local `.env` if you don't already have one.
[Configuration template](.env.example)

```sh
npm ci
test -e .env || cp .env.example .env
```

| Variable | Purpose |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | Bot token issued by BotFather. |
| `TELEGRAM_OWNER_ID` | Numeric Telegram user ID of the owner. |
| `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET` | Google OAuth 2.0 client credentials. |
| `GMAIL_REFRESH_TOKEN` | Refresh token issued for that client with `gmail.readonly`. |
| `GMAIL_EXPECTED_ACCOUNT_EMAIL` | Email address of the authorized Gmail account. |
| `MONITOR_INTERVAL_MINUTES` | Polling interval. Defaults to 5 minutes. |
| `MONITOR_MAX_MESSAGES`, `MONITOR_MAX_SENDS` | Default limits are 100 messages per history window and 10 send attempts per pass. The send budget is checked between digests. |

Keep `.env` and the local state directory out of Git.

### Gmail OAuth 2.0

1. Enable the Gmail API in a Google Cloud project and configure its OAuth
   consent screen. If the app is in External Testing, add the Gmail account as
   a test user.
2. To use Google's OAuth Playground, create a Web application client with
   `https://developers.google.com/oauthplayground` as an authorized redirect
   URI. In the Playground, select **Use your own OAuth credentials** and
   request offline access for `https://www.googleapis.com/auth/gmail.readonly`.
   Authorize the expected mailbox and exchange the code for a refresh token.
   [Google OAuth Playground](https://developers.google.com/oauthplayground/)
3. Set the four Gmail variables in `.env`. Run `npm run gmail:check` to verify
   the account and search a bounded sample of message metadata. This live Gmail
   check uses no Telegram credentials.

Google expires Gmail refresh tokens after seven days for External apps in
Testing. [Google OAuth 2.0 token expiration](https://developers.google.com/identity/protocols/oauth2#expiration)

### Run the bot

Use `npm run dev` for watch mode, or run `npm run build` followed by
`npm run start` for the compiled app. Run one instance per bot token and
SQLite ledger.

In the owner's private chat, send `/monitor on` to enable monitoring. The
first activation saves the current Gmail history cursor and starts with
subsequent messages. Use `/monitor status` to inspect state, `/projects` to
trigger a pass while monitoring is on, and `/monitor off` to stop it. If the
Gmail cursor expires, monitoring pauses. While it is off, `/monitor baseline confirm`
sets a new cursor and skips the backlog.

## Testing

The test suite uses synthetic email fixtures, mocked Gmail and Telegram calls,
and temporary SQLite state. It covers OAuth scope and account checks, MIME and
HTML parsing, private-chat authorization, deduplication, and restart recovery.
No live credentials are required.

```sh
npm test
npm run typecheck
npm run lint
npm run build
npm run parser:check
node deploy/offline-smoke.mjs
```

On Linux, the deployment configuration test requires a root-owned fixture.
To run the suite as a non-root user, use a disposable Docker container.
Run the following from the repository root on Linux after installing dependencies.

```sh
image=$(sed -n 's/^ARG NODE_IMAGE=//p' Dockerfile)
docker run --rm --network none --user 0:0 \
  --mount "type=bind,src=$PWD,dst=/checkout,readonly" "$image" \
  sh -ec 'mkdir /tmp/test
    cp -R /checkout/src /checkout/tests /checkout/node_modules /checkout/package.json /checkout/tsconfig.json /checkout/vitest.config.ts /tmp/test/
    cd /tmp/test
    npm test'
```
