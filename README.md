# kali-wsl-agent

AI agent for Kali Linux WSL terminal operations, container management, and cross-platform workflows.

This repository holds the instructions that shape an AI coding agent working in a Kali Linux environment running under WSL on a Windows host. The agent instructions live in [`.github/copilot-instructions.md`](.github/copilot-instructions.md).

## What the agent is set up to do

- Run and manage terminal commands in the Kali (WSL) environment, preferring direct commands over throwaway scripts.
- Work across Windows and WSL: path translation between `/mnt/c/...` and Windows paths, and calling Windows tools through `cmd.exe` or `powershell.exe`.
- Help with network and security tasks that are legitimate and authorized.
- Support day to day workflow: information gathering, files, processes and package management.

## Ground rules from the instructions

- Check command output before moving on, and explain failures with a suggested fix.
- Warn before destructive operations and default to read-only exploration.
- Never log or expose credentials.
- Only assist with authorized security testing.

## Usage

Open this repository in an editor that reads `.github/copilot-instructions.md` and start the agent from there. Adjust the instructions file to change the agent's behavior.

## Leak guardrails

This repository blocks secrets and environment specific details (private hostnames, domains, IP addresses, home paths, employer details).

- `.gitleaks.toml` extends the default gitleaks rules with a custom denylist.
- `.githooks/` holds `pre-commit` (identity check plus gitleaks on staged changes), `commit-msg` (scans the message) and `pre-push` (checks every commit about to be pushed). Enable them once per clone with `git config core.hooksPath .githooks` and install the [gitleaks CLI](https://github.com/gitleaks/gitleaks/releases).
- `.github/workflows/leak-scan.yml` runs the same checks on every push and pull request.
