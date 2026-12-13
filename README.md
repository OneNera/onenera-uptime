# onenera-uptime

External uptime check for OneNera, run by GitHub Actions every 5 minutes.
An outage opens an issue labelled `outage` (assigned to `UPTIME_ASSIGNEES`,
which triggers the email) and closes it on recovery.

Edit targets in **Settings → Secrets and variables → Actions → Variables →
`UPTIME_TARGETS`**, one per line: `name|url|text the body must contain`.
