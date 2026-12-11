# CLI (clicloud.app)

The clicloud tools manage the user's CLI account: projects, services (apps, workers, databases, static sites, functions), deploys, variables, domains, logs, metrics, backups and alerts. The first call opens CLI in the browser to sign in; the user picks which projects this connection can use and how much it may spend a day.

- Tools that only read are marked read-only. Tools that change something end in `_change` when the same area also has a read-only tool. Tools that delete, roll back or start costing money are marked destructive, so Gemini asks first.
- Every tool that changes something takes `why`: one sentence the user sees beside the change in CLI's flight recorder.
- Errors carry `error.code` and `remediation` steps. Follow the remediation, then retry. Stop after three failed attempts at the same fix.
- Some changes need a person's approval (the project's rules). The tool returns APPROVAL_REQUIRED; cli_wait_for_approval waits for the answer.
- Long jobs (deploys, backups, restores) answer within about 25 seconds. If the result says `stillRunning`, check again with the tool it names in `next` (usually cli_deploy_status) instead of starting the job again.
- Credit, withdrawals, domain purchases and selling APIs are done in the CLI dashboard. This connector has no tools for them.
- SPEND_CAP_EXCEEDED, or a FORBIDDEN that names the connection, means the user can change its limits under Account → Connected apps in the CLI dashboard.

A typical deploy: cli_list_projects → cli_create_service (from a GitHub repo) → cli_set_env → cli_deploy → cli_deploy_status / cli_logs until it's healthy → reply with the URL.

To check an app is ready for real traffic, use cli_go_live.
