# Writing Guidelines

Conventions for writing and updating documentation on [docs.borgbase.com](https://docs.borgbase.com). Aligned with the BorgBase application copy guidelines (`../borgbase/docs/writing.md`).

## Brand, Products & Domains

- Write **BorgBase** in plain text — never italicize it (`*BorgBase*` or `_BorgBase_`) and never write `Borgbase`.
- Use standard product casing: **GitHub** (not `Github`), **GNOME** (not `Gnome`), **macOS**, **MacBook** (not `Macbook`), **Borg** / **BorgBackup**, **Borgmatic**, **Restic**, **Vykar**, **Vorta**, **Pika Backup**, **Borg UI**.
- Write **cron** / **cron job** in lowercase (not `CRON` or `Cron`), and **two-factor authentication** or **2FA** (not `2-factor authentication`).
- Repository hosts use `*.repo.borgbase.com`. Show the `ssh://` URL format for Borg (`ssh://xxxxx@xxxxx.repo.borgbase.com/./repo`) and `rest:https://` for Restic (`rest:https://xxxxx:yyyyy@xxxxx.repo.borgbase.com`).
- When referring users to sign up, link directly to [borgbase.com/register](https://www.borgbase.com/register).
- **Don't assume Borg-only**: BorgBase supports **Borg**, **Restic**, and **Vykar** (plus SFTP). Only mention SSH keys or Borg-specific commands where they apply.

## Voice & Grammar

- Use **we / us / our** for BorgBase (never first-person singular `I` in BorgBase's voice).
- **Verb vs. noun**: `back up` (verb) vs. `backup` (noun/adjective); `set up` (verb) vs. `setup` (noun); `log in to` (verb, not `log into`) vs. `login` (noun/adjective).
- **Articles**: `an SSH key` (not `a SSH key`), `an RSA key` (not `a RSA key`).
- Prefer `repository` / `repositories` in prose rather than mixing `repo` and `repository` in the same paragraph.
- Avoid German-style suspended hyphens (`security- and maintenance updates` → `security and maintenance updates`; `Import- and Export` → `Import and Export`).
- Use US English spelling (`utilized` / `used`, not `utilised`) and end every sentence with a period.

## UI Labels & Navigation Paths

Always match the exact labels in the BorgBase web interface, formatted in **bold**, using `>` as the path separator:

- **Top-level navigation**: **Repositories** (`/repositories`), **SSH Keys** (`/ssh` — top-level, not under Account), **Setup Wizard** (`/setup`), **Account** (`/account`).
- **Account tabs** (use named `?tab=` query parameters, never numbers):
  - **Account > Subscription** (`/account?tab=subscription`)
  - **Account > Alerts** (`/account?tab=alerts`)
  - **Account > API** (`/account?tab=api`)
  - **Account > Billing** (`/account?tab=billing`, contains **Flexible Quota Usage**)
  - **Account > Settings** (`/account?tab=settings`, contains **Enable 2FA** / **Manage 2FA** and **Remove Account**)
- **Repositories page**: **New Repository** button (not *New Repo* or *Add Repo*), **Edit repository** icon, **More > Compact repository** (not *Compact repo*), **More > Delete repository**.
- **Repository dialog (`Add Repository` / `Edit Repository`)**:
  - Tabs: **Basics**, **Access**, **Monitoring**, **Compaction**, **Advanced** (not *Advanced Options*).
  - Controls: **Enable SFTP access** (under **Advanced**), **Add Repository** (create), **Apply Changes** (edit, not *Save Changes*).
- Refer to the web app as the **BorgBase control panel** (lowercase `control panel`).

## Headings & Structure

- Use **Title Case** for all headings (`## Set Up a Backup`, `### Available Permission Levels`), with no trailing colons.
- Use an en-dash (`–`) consistently in numbered step headings (`## Step 1 – Install Borg`).
- Do not leave empty headings (e.g. a `##` immediately followed by another `##`).
- **Anchor stability**: The BorgBase frontend and email templates link directly to several doc anchors (such as `#all-connections-to-a-borgbase-repo-fail-with-an-error-immediately`, `#how-often-should-i-run-borg-check`, `#how-to-create-ssh-keys`, and `#step-5--set-up-borgmatic-for-regular-backups`). Preserve existing heading slugs or update `../borgbase` in lockstep.

## Formatting & Components

- **Callouts**: Use Starlight admonitions (`:::note`, `:::tip`, `:::caution`) instead of plain Markdown `>` blockquotes for notes, tips, and warnings.
- **Code blocks**: Use fenced code blocks (```` ``` ````) with an explicit language tag (`bash`, `yaml`, `python`, `ini`, `http`, `text`, etc.). Omit leading `$ ` prompts on shell commands so Starlight's copy button produces directly runnable commands (keep explicit interactive prompts like `sftp>` only when showing an interactive session).
- **Images**: Always include descriptive `alt` text, including on raw `<img>` tags. Reference assets with absolute paths (e.g. `/img/setup/screenshot-repo-url.jpg`).
- **Paths & files**: When showing a config snippet, specify the exact file path where it belongs (e.g. `~/.config/borgmatic/config.yaml`).

## Verification

Before committing changes, run `pnpm build` to verify the site builds cleanly and all internal links and anchors pass `starlight-links-validator`.
