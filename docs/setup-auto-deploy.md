# Set Up Automatic Deployment

This page describes how the maintainer's home server redeploys the MCP server whenever a commit lands on `main`. You need it only if you run your own server from a fork and want the same behavior.

The workflow [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml) runs on a self-hosted Windows runner on the serving host. On every push to `main` it:

1. fast-forwards the deploy checkout (`DEPLOY_DIR`) to `origin/main`
1. runs `docker compose --env-file .env -f docker/docker-compose.yml --profile cloudflare up -d --build --wait`
1. fails the run if a container does not become healthy within 180 seconds

The workflow only runs in `tae0y/real-estate-mcp`. In a fork, change the `if:` condition on the job.

## Prerequisites

- A deploy checkout on the serving host, on `main`, with a `.env` at its root — see [setup-reverse-proxy.md](setup-reverse-proxy.md)
- Docker Desktop running under the same Windows account as the runner service
- PowerShell 7 (`pwsh`) on the serving host

## Gate fork pull requests first

This repository is public. A self-hosted runner executes whatever workflow it is given, so a pull request from a fork could add its own workflow that targets the runner. Before you register a runner, require approval for every outside contributor:

```bash
gh api -X PUT repos/<owner>/real-estate-mcp/actions/permissions/fork-pr-contributor-approval \
  -f approval_policy=all_external_contributors
```

Review a fork's workflow changes before you approve its run.

## Register the runner

1. Create a repository variable with the deploy checkout path.

    ```bash
    gh variable set DEPLOY_DIR --body 'D:\SERVE\real-estate-mcp' -R <owner>/real-estate-mcp
    ```

1. Download the Windows x64 runner from **Settings → Actions → Runners → New self-hosted runner** and extract it into its own directory. Don't reuse a directory that is already configured for another repository.

1. In an elevated PowerShell, register it as a service that runs under your Windows account. The account needs access to Docker Desktop (member of `docker-users`).

    ```powershell
    .\config.cmd --url https://github.com/<owner>/real-estate-mcp --token <registration-token> `
      --labels real-estate-deploy --runasservice --windowslogonaccount .\<user>
    ```

    `config.cmd` prompts for the account password.

1. Check that the runner shows as **Idle** under **Settings → Actions → Runners**.

## Run and check a deployment

- Merge to `main`, or run **Deploy to home server** manually from the **Actions** tab.
- The last step prints `docker compose ps` and the deployed commit.

If the fast-forward step fails, the deploy checkout has diverged from `main` or holds local changes to tracked files. Fix the checkout by hand; the workflow never discards local changes.
