# Recording checklist — Hostinger collaboration

The approved proposal originally said PostgreSQL. This implementation intentionally uses MySQL. Update the spoken database references, on-screen text, troubleshooting prompt and description to match.

## Before recording

1. Open examples/sample-newspaper.html and check the design.
2. Obtain working OpenAI and Resend keys; verify the intended from address/recipient.
3. Run docker compose up -d --build on the Mac and confirm both services.
4. Choose a schedule in the future before the first run, to stop the scheduler sending before the manual demo.
5. Trigger --run-now. Verify a real email arrives, click the original source links, inspect its mobile layout and check the four database tables.
6. Run --run-now a second time. Confirm the logs skip the already-sent edition.
7. Restart the agent, confirm the same database records remain.
8. Publish your multi-architecture image and GitHub repository; test deploying the deployment Compose file to the VPS. Do not show actual keys or passwords.
9. Keep the real received email ready for the hook, not the fictional sample.

## Demonstration

- Show a real inbox edition and the two services in the existing repository.
- In Docker Manager, import docker-compose.deploy.yml, configure the project environment and deploy.
- Show agent/MySQL status and the startup logs. Trigger the agent via docker exec using the actual agent container name.
- Follow the logs through collection, MySQL persistence, AI editing and email acceptance; then reveal the delivered email in the actual inbox.
- Inspect MySQL with the README’s SELECT queries. Demonstrate persistent storage.
- Explain that Docker's internal DNS resolves the service name mysql.

## Real troubleshooting scenario

1. Change DB_HOST from mysql to localhost in the private deployment configuration.
2. Recreate the agent (not a simple restart, which may retain the old environment). Watch its MySQL connection failures.
3. Open the Hostinger AI Web Console and ask:
   "My AI Daily Newspaper application's container cannot connect to the MySQL database. Please inspect its Docker logs and network/service configuration and explain the issue."
4. Review the actual response. Restore DB_HOST=mysql and recreate the agent.
5. Confirm the original named MySQL volume and healthy database remain intact. Check the agent logs.
6. Verify with docker exec ACTUAL_AGENT_CONTAINER_NAME python main.py --check-db.

## Show scheduled delivery

Use a fresh VPS demo project or a day/recipient that has not already received an issue, and configure a scheduled time a few minutes ahead. Start the container before that time, stop the local project and shut down the laptop. Check the actual delivered edition on the phone. If performing this on the same issue that was manually sent, it will intentionally skip the duplicate. Restore the original morning schedule after the demonstration.

Do not fabricate delivery or troubleshooting results. Use actual dashboard status, provider responses and inbox arrival. Avoid revealing credentials, personal email addresses, IPs, billing details or unrelated server data while recording.
