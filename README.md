# IntelliBrief --- AI-Powered Daily Newspaper

IntelliBrief is an AI-powered daily tech newspaper that collects news
from configured sources, uses Google's Gemini model to select and
summarize relevant stories, and delivers a concise newspaper to your
inbox.

## Features

-   **News collection:** Collects articles from configured news feeds
    and sources.
-   **AI-powered editing:** Uses Gemini to select relevant stories,
    group related coverage, and generate concise summaries.
-   **Structured output:** Organizes stories into categories such as AI
    headlines, model launches, research, developer tools, and industry
    updates.
-   **MySQL storage:** Stores collected article data and supports
    duplicate/repeat handling.
-   **Email delivery:** Sends the generated newspaper using Resend.
-   **HTML preview:** Generates an HTML version of the newspaper for
    local preview.
-   **Scheduled runs:** Supports scheduled daily newspaper generation.
-   **Docker support:** Runs the application and MySQL service through
    Docker Compose.

## Tech Stack

-   Python
-   Google Gemini API
-   MySQL
-   Docker & Docker Compose
-   Resend
-   Jinja2
-   Pydantic
-   APScheduler

## Prerequisites

-   Git
-   Docker Desktop with Docker Compose
-   A Google Gemini API key
-   A Resend API key and a sender address permitted by your Resend
    account

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/Vishal202-rgb/AI-Daily-NEWS.git
cd AI-Daily-NEWS
```

### 2. Configure environment variables

Create a `.env` file in the project root. Use `.env.example` as the
reference and fill in your own credentials.

The project uses the following settings for the AI editor and email
delivery:

``` env
OPENAI_API_KEY=your_api_key
OPENAI_MODEL=gpt-6-astra

RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=your_verified_sender_address
EMAIL_TO=your_email_address
```

> `OPENAI_API_KEY` is the existing configuration variable name; provide
> your Gemini API key here when using the Gemini REST integration. Never
> commit your real `.env` file or publish API keys, passwords, or other
> secrets.

Complete any database settings required by `.env.example` as well.

### 3. Start the application services

``` powershell
docker compose up -d mysql
```

### 4. Check the database connection

``` powershell
docker compose run --build --rm agent python main.py --check-db
```

### 5. Generate an HTML preview

``` powershell
docker compose run --build --rm agent python main.py --preview
```

The preview is generated locally in the `output` directory (when
configured by the application). This mode does not send an email.

### 6. Generate and send the newspaper now

After configuring valid Gemini, database, and Resend credentials:

``` powershell
docker compose run --build --rm agent python main.py --run-now
```

Check the terminal output and your inbox. Resend account restrictions
may require the recipient address to be verified or the sender domain to
be verified.

## Scheduled Delivery

The application includes a scheduler for recurring newspaper generation.
Review the scheduler settings in the project configuration before
running the long-lived service:

``` powershell
docker compose up -d --build
```

Check the container logs to monitor scheduled runs:

``` powershell
docker compose logs -f agent
```

## Useful Commands

  -------------------------------------------------------------------------------------------------------
  Task                                Command
  ----------------------------------- -------------------------------------------------------------------
  Start MySQL                         `docker compose up -d mysql`

  Check database                      `docker compose run --build --rm agent python main.py --check-db`

  Generate preview                    `docker compose run --build --rm agent python main.py --preview`

  Send newspaper now                  `docker compose run --build --rm agent python main.py --run-now`

  View services                       `docker compose ps`

  View agent logs                     `docker compose logs -f agent`

  Stop services                       `docker compose down`
  -------------------------------------------------------------------------------------------------------

## Security

-   Keep `.env` out of version control.
-   Use `.env.example` with placeholder values only.
-   Do not expose Gemini, Resend, or database credentials in issues,
    screenshots, logs, or commits.
-   Use a sender address and recipient configuration allowed by your
    Resend account.

## Project Structure

``` text
.
├── database/       # Database access and persistence
├── services/       # News collection and AI editing services
├── templates/      # Newspaper HTML templates
├── tests/          # Tests
├── examples/       # Example configuration or data
├── config.py       # Application settings
├── agent.py        # Agent orchestration
├── main.py         # Application entry point
├── models.py       # Data models
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── .env.example
```

## Contributing

Contributions and suggestions are welcome. Please open an issue to
discuss substantial changes before submitting a pull request.

## License

No license has been specified yet. Add a `LICENSE` file before treating
this project as open source.

------------------------------------------------------------------------

Built to make staying updated with AI and technology easier.
