# Task 1 — Users and Groups

This task creates five sample employee accounts and five software-team groups on Ubuntu, then assigns each account to its team and prepares a shared directory with restricted permissions.

| Sample name | Linux username | Team group | Shared directory |
|---|---|---|---|
| Sara | `sara` | `frontend` | `/srv/technova/frontend` |
| Ahmed | `ahmed` | `backend` | `/srv/technova/backend` |
| Nour | `nour` | `ai` | `/srv/technova/ai` |
| Omar | `omar` | `devops` | `/srv/technova/devops` |
| Mariam | `mariam` | `design` | `/srv/technova/design` |

The names are fictional training examples. Each account has the common primary group `employees` and its team group as a supplementary group.

## Run

Review the script first, then run it on a disposable Ubuntu VM or lab machine:

```bash
bash -n task1-users/task1.sh
sudo ./task1-users/task1.sh
```

The script does not set passwords. Set each password interactively only if required by the lab, for example `sudo passwd sara`. Do not store passwords in the script or GitHub.

## Commands demonstrated

- `groupadd` — creates `employees` and the team groups (`frontend`, `backend`, `ai`, `devops`, `design`).
- `useradd` — creates each account with a home directory, Bash login shell, and `employees` primary group.
- `usermod --append --groups` — adds each account to its team group without replacing existing supplementary groups.
- `id` — displays each account's UID and group memberships for verification.
- `install -d -o -g -m` — creates the shared team directories with owner `root`, the team group, and mode `2770`.

The `#` lines in the script are comments for people reading it; Bash does not execute them. The comments immediately before `useradd` explain what the command creates and note that it does not set a password.

## Permissions

Each team directory uses mode `2770`: owner and team members have read/write/enter permissions; other users have none. The setgid bit causes new entries to inherit the directory's team group in normal use. The account assignments and directory access should be tested on the lab VM, not assumed from the script alone.

## Verification

```bash
getent group employees frontend backend ai devops design
id sara
id ahmed
id nour
id omar
id mariam
stat -c '%A %a %U:%G %n' /srv/technova/*
```
