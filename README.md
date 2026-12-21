# The AI Daily — Personal AI Newspaper Agent

A small, deployable Python application that turns recent AI news into a personalised newspaper and emails it automatically every morning. Built for the Coder Army FDE and DevOps audience.

## What it does

- Collects recent news from configurable RSS/Atom feeds.
- Filters by publication date, canonical URL and duplicate headline, with a quieter-day lookback.
- Asks OpenAI to choose, group, rank and summarise stories using Structured Outputs.
- Renders a responsive, newspaper-style HTML email and a plain-text alternative.
- Saves article candidates, generated editions, linked source records and email attempts in MySQL.
- Sends via the Resend email API, with provider idempotency keys for safe retries.
- Runs an application-level scheduler at 7:00 AM India time by default.
- Supports a manual run, a live preview without email, an offline sample and a DB check.

Only two long-running containers are needed. No API endpoint, GUI, public port, reverse proxy, Redis or RAG database is required.

## Architecture

```mermaid
flowchart TD
    RSS[RSS & Atom feeds] --> AG
    subgraph VPS[Hostinger VPS — Docker Compose]
        AG[Python agent: collect / filter / edit / render / email]
        SCH[APScheduler / manual CLI] --> AG
        DB[(MySQL 8.4)] <--> AG
        VOL[(Named data volume)] --- DB
    end
    AG <--> OA[OpenAI Responses API]
    AG --> RE[Resend API]
    RE --> IN[Personal email inbox]
```

## Tech stack

Python 3.12, feedparser, httpx, OpenAI SDK, Pydantic, MySQL 8.4, MySQL Connector/Python, APScheduler 3.x, Jinja2, Resend REST API, Docker, Docker Compose. Direct SQL is used instead of an ORM.

## 1. Prerequisites

- Docker Desktop (Mac/Windows) or Docker Engine with Compose v2 (Linux).
- An OpenAI API key with API billing/access to a model supporting Structured Outputs. A ChatGPT subscription is separate from API usage.
- A Resend API key and an allowed sender/recipient.
  - For initial testing: use `onboarding@resend.dev` as the sender and the email address registered with your Resend account as the recipient.
  - To send normally to other recipients, verify a sending domain with Resend and use an address on that domain. Do this before recording. The receiving mailbox can be Gmail or another provider.
- Internet connectivity from the VPS to the configured RSS feeds, OpenAI and Resend over HTTPS.

Useful official documentation:
- OpenAI Structured Outputs: https://developers.openai.com/api/docs/guides/structured-outputs
- OpenAI models: https://developers.openai.com/api/docs/models
- Resend: https://resend.com/docs
- MySQL image: https://hub.docker.com/_/mysql
- Hostinger Docker Manager: https://www.hostinger.com/support/12040815-how-to-deploy-your-first-container-with-hostinger-docker-manager/

## 2. Configure the project

Extract the ZIP, open a terminal in the project folder, and copy the sample configuration.

```bash
cp .env.example .env
```

Edit `.env` in your editor and populate:

```dotenv
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-6.1-terra

RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=onboarding@resend.dev
EMAIL_TO=your_resend_account_email

DB_HOST=mysql
DB_NAME=ai_newspaper
DB_USER=newspaper_user
DB_PASSWORD=choose_a_strong_app_password
MYSQL_ROOT_PASSWORD=choose_a_different_strong_root_password

TIMEZONE=Asia/Kolkata
SCHEDULE_HOUR=7
SCHEDULE_MINUTE=0
NEWS_INTERESTS=AI, LLMs, agents, developer tools, AI research
MAX_ARTICLES=12
```

Use your actual values. Never commit `.env`, copy it into a Docker image or show secret values while recording. If a key is exposed, rotate it. `DB_HOST=mysql` is the **Compose service name**, not an IP address. MySQL's initial credentials are applied only when its data volume is first initialised.

The selected model is configurable. If access changes, choose another structured-output-capable Responses API model from your OpenAI account.

## 3. Run locally using Docker

Before the video, temporarily set the schedule to a future time today if you want the **first** issue to be generated only when you trigger it. Otherwise, startup can catch up an overdue morning edition automatically.

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f agent mysql
```

Press Ctrl+C to stop following logs (containers continue running).

### Generate and send today's newspaper immediately

```bash
docker compose exec agent python main.py --run-now
```

Inspect the logs and the recipient's inbox (including spam/junk). If today's issue has already been accepted by Resend, another run skips it.

### Preview today's actual news without sending

If the services are already running:

```bash
docker compose exec agent python main.py --preview
docker compose cp agent:/app/output/newspaper.html ./newspaper-preview.html
```

Open `newspaper-preview.html` in a browser. This uses the real feeds, OpenAI and MySQL; it saves the issue, so a later send reuses the same content. The command itself never sends email. If the independent scheduler is running, it can still send a due edition.

To preview with **no scheduler active**, from a fresh project where the agent is stopped:

```bash
docker compose up -d mysql
docker compose build agent
docker compose run --name ai-daily-preview agent python main.py --preview
docker cp ai-daily-preview:/app/output/newspaper.html ./newspaper-preview.html
docker rm ai-daily-preview
```

You need working OpenAI and database settings for a live preview, but no Resend credentials. If the feeds have no eligible stories, there will be no preview for that date.

### Offline preview: no API keys, MySQL or email required

The ZIP includes `examples/sample-newspaper.html`, ready to open in your browser. It is a clearly labelled fictional sample, not today's real news.

To generate it yourself outside Docker:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py --sample
```

Open `output/newspaper.html`. On Windows use `.venv\Scripts\activate` instead.

## 4. Inspect MySQL

The database is reachable only on the project's internal Docker network. There is no published port 3306.

```bash
docker compose exec mysql mysql -u newspaper_user -p ai_newspaper
```

Enter your configured app password at the interactive prompt. Adjust the database/user names if customised.

```sql
SHOW TABLES;

SELECT id, source, LEFT(title, 80) AS title, published_at
FROM articles
ORDER BY id DESC LIMIT 10;

SELECT id, issue_date, story_count, generated_at
FROM newspapers ORDER BY issue_date DESC;

SELECT newspaper_id, story_number, category, headline, importance_score
FROM newspaper_articles
ORDER BY newspaper_id DESC, story_number LIMIT 15;

SELECT newspaper_id, status, attempts, provider_message_id, accepted_at
FROM email_deliveries ORDER BY id DESC;
```

An `accepted` email means that Resend acknowledged the request; verify actual inbox delivery or check Resend's dashboard for bounce/delivery events. This simple version intentionally does not expose a webhook endpoint.

## 5. Deploy the pre-built image on Hostinger

The repository contains two Compose files:

| File | Purpose |
|---|---|
| `docker-compose.yml` | Build the local source and start the two containers. |
| `docker-compose.deploy.yml` | Pull a published agent image and the official MySQL image. No source checkout or build is needed on the server. |

### Publish your application image before recording

Use your own Docker Hub account, repository, and version tag:

```bash
docker login
docker buildx create --name newspaper-builder --use
docker buildx inspect --bootstrap
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t YOUR_DOCKERHUB_USERNAME/ai-daily-newspaper:1.0.0 \
  --push .
```

If a suitable buildx builder already exists, reuse it instead of creating another. Building both architectures is important when developing on an Apple Silicon Mac and deploying to a different CPU architecture. Confirm both builds succeed. The source ZIP does not publish an image or create an account on your behalf.

Push the source to a GitHub repository (without `.env`). The pre-built image should be accessible to the VPS, e.g. a public image with no secrets inside.

### Docker Manager workflow

1. Provision the Hostinger VPS with a Docker-capable template.
2. Open the VPS dashboard → **Docker Manager** → Compose.
3. Choose import from URL and provide the direct link to your published `docker-compose.deploy.yml`, or paste that file into the manual Compose editor.
4. Configure the **project's Compose interpolation environment** using your private environment values, including:
   - `AGENT_IMAGE=YOUR_DOCKERHUB_USERNAME/ai-daily-newspaper:1.0.0`
   - OpenAI and Resend keys, allowed sender and recipient.
   - MySQL app and root passwords.
   - `DB_HOST=mysql`
   - Time zone and daily schedule.
5. Review the agent and MySQL service configuration and deploy.
6. Check both containers' status and verify the agent logs show MySQL connected and scheduler active.
7. In the VPS terminal, use the project's directory and execute the manual trigger.

Docker Manager supports importing Compose YAML. Environment configuration UI may vary; if the interface does not resolve `${...}` project variables, use its private environment editing feature if offered, or use the CLI fallback below. Never publish a Compose file containing real API keys to GitHub.

### CLI fallback, if needed

On the VPS, put only the deployment Compose file and your private `.env` in a directory (for example `~/ai-daily-newspaper`):

```bash
cd ~/ai-daily-newspaper
chmod 600 .env
docker compose --env-file .env -f docker-compose.deploy.yml -p ai-daily-newspaper up -d
docker compose -f docker-compose.deploy.yml -p ai-daily-newspaper ps
docker compose -f docker-compose.deploy.yml -p ai-daily-newspaper logs -f agent
```

Use the actual project name if you imported through Docker Manager. Do not create a second project accidentally. To list project and service names:

```bash
docker compose ls
docker ps --format '{{.Names}}\t{{.Status}}'
```

Inside the correct project directory, manually start the workflow:

```bash
docker compose --env-file .env -f docker-compose.deploy.yml -p ai-daily-newspaper exec agent python main.py --run-now
```

If deployed through the GUI, you may also use the actual running agent container name:

```bash
docker exec ACTUAL_AGENT_CONTAINER_NAME python main.py --run-now
```

No custom domain is necessary to run the background agent (email-provider sender domain verification is a separate concern). Do not expose the MySQL port for the video.

## 6. Scheduling and personalisation

Default: every day at 07:00 Asia/Kolkata, with a recovery check every 30 minutes for up to eight hours on the same local day. The app checks for a missed run on startup, retries failed jobs during that window, and skips an already accepted edition. If there are no relevant new stories, no empty email is sent. Older missed days are intentionally not backfilled.

Change the hour/minute and timezone in the project environment, then **recreate** the agent container so it receives the new variables. For example, locally:

```bash
docker compose up -d --force-recreate agent
```

Changing schedule alone does not resend an edition that has already been accepted on that date. For a recording of **automatic** delivery, set a time a few minutes in the future **before** today's first accepted delivery or record a separate fresh demo deployment using a different Compose project/volume and recipient. Restore the morning schedule afterwards. Do not delete production data for the sake of a demo.

- `NEWS_INTERESTS`: what the editor should prioritise.
- `MAX_ARTICLES`: up to 12 curated stories by default.
- `MAX_CANDIDATES`: cap on feed items sent to the LLM (45 by default).
- `LOOKBACK_HOURS`: primarily collect the last 24 hours.
- `FALLBACK_HOURS`: extend to 72 hours if recent items are scarce.
- `sources.yaml`: customise feeds; rebuild the local container or publish an updated image after editing it.

## 7. Database schema and delivery semantics

| Table | Purpose |
|---|---|
| articles | Canonical URL, unique SHA-256 hash, title, excerpt, source and publication time. |
| newspapers | One immutable edition per local date, UUID, subject, HTML/plain text and count. |
| newspaper_articles | Associates real source articles with each selected editorial story and its summary. |
| email_deliveries | Recipient, sender, stable provider idempotency key, attempts, status, provider message ID and timestamps. |

MySQL parameters are bound rather than interpolated into SQL strings. A named MySQL advisory lock serialises manual/scheduled runs. Saving an edition and its source records is transactional. Articles are treated as previously delivered only after the email API accepts an edition.

If a send fails, the same saved edition and exact sender/recipient/idempotency key are reused. An ambiguous send after the provider idempotency window is marked `review_required` instead of blindly sending again. Check dashboards and delivery records before a manual recovery. This is not an exactly-once delivery guarantee across all provider failures, nor a mailbox receipt tracker.

The named `mysql_data` volume survives service restarts, image updates and ordinary `docker compose down`. **Do not use `docker compose down -v`** on wanted data. Take regular backups. For example:

```bash
docker compose exec -T mysql sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysqldump --no-tablespaces -u "$MYSQL_USER" "$MYSQL_DATABASE"' > ai-newspaper-backup.sql
```

Treat backups as private; they contain stored newsletter and recipient data.

## 8. Troubleshooting

| Symptom | Check |
|---|---|
| Agent restarting / MySQL error 2003 or hostname error | Verify `DB_HOST=mysql`, both services share the same Compose network; view MySQL initialization logs. |
| MySQL error 1045 | App/root passwords and app user are configured correctly; old volumes retain their original credentials. |
| OpenAI error | API access/billing/model name; API keys should not appear in screenshots. |
| Resend HTTP 403 | Testing sender restricted to account email, or sender domain/key not verified. |
| One feed unavailable | Others continue; check the feed URL and server outbound HTTPS. |
| No new qualifying stories | The app does not fabricate content or send an empty issue; check date window and feed availability. |
| Repeated manual run does nothing | Check `email_deliveries`. This intentionally prevents repeat delivery on the same date. |
| Image pull fails | Check Docker Hub tag/visibility and architecture manifest. |

For the approved troubleshooting demo, change `DB_HOST` to `localhost`. Recreate the agent only and inspect its failing logs. The MySQL container stays healthy. Ask Hostinger Agent to diagnose the issue. Restore `DB_HOST=mysql` and recreate the agent; then validate the database connection. See `RECORDING.md`.

## 9. Tests

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest -q
```

Tests use mocked external services and a repository test double, covering URL/date filtering, deduplication, Pydantic validation, original-source mapping, HTML escaping, scheduler timing, retry reuse, overlapping runs, empty news and stored delivery state. They do not require secrets.

Verification performed on 20 December 2026: all 13 automated tests passed, the offline HTML sample rendered, both Compose YAML files parsed successfully, and all seven configured RSS endpoints returned HTTP 200. The real collector successfully parsed 49 recent candidates across the seven feeds and shortlisted 45 for the editor (before checking database history). Counts naturally change with time. Real MySQL container execution, real OpenAI requests, sending actual email, the multi-architecture Docker build and deploying in Hostinger still require the target environment/account; complete the smoke test in `RECORDING.md` before filming.

## 10. Source files

```
main.py                      CLI entrypoint
config.py                    Environment settings
agent.py                     Main workflow
scheduler.py                 Daily scheduling
models.py                    Article and AI-output models
sample.py                    Offline fictional demo content
services/news_collector.py   RSS collection and date parsing
services/news_filter.py      Deduplication and lookback
services/ai_editor.py        Grounded structured LLM response
services/newspaper_generator.py  HTML and plain-text rendering
services/email_service.py    HTTP email delivery
database/connection.py       DB connection and schema startup
database/repository.py       Parameterised SQL and workflow lock
database/schema.sql          Four MySQL tables
templates/newspaper.html     Responsive HTML email template
sources.yaml                 Configurable feeds
```

### Editorial limits

Feed snippets/abstracts may be incomplete. The editor uses available excerpts, not full paywalled articles; it will not reliably verify every claim or catch every semantic duplicate. Verify important claims via source links. Feed URLs and model/provider availability can change. Only send this personal digest to users who have requested it.
