---
name: hermes-container-headless-gmail-api
description: Use for headless Gmail API setup in Hermes containers.
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [hermes, gmail, gmail-api, oauth, container, headless, ortie, himalaya]
    related_skills: [email-account-setup, email-account-connection]
---

# Hermes Gmail API (headless container)

## Overview

This skill installs and verifies Gmail API access for Hermes running as a non-root user inside a Linux container without a browser or GUI. It uses Ortie as the OAuth broker, GPG-backed `pass` for encrypted token storage, and Himalaya's Gmail backend for mailbox access.

This skill is **not for Hermes Desktop**. Desktop has a browser and may use a different OAuth and credential-storage workflow.

The installation target is Gmail API access. It must not create, rename, label, move, send, or delete Gmail data automatically.

## When to Use

- Use when connecting Gmail API to Hermes in a headless/container runtime.
- Use when Gmail API is needed for native Gmail Labels or Gmail-specific operations.
- Do not use for Hermes Desktop.
- Do not replace an existing IMAP/SMTP configuration until Gmail API has been verified.

## Beginner mode (default)

Assume the user may know nothing about containers, OAuth, GPG, `pass`, Ortie, or Himalaya. Do not begin by asking the user to run shell commands or enter a container. The assistant should perform all safe discovery and configuration from the active Hermes runtime, explain each step in plain language, and ask only for decisions or browser actions that cannot be performed by the assistant.

Use this short user-facing flow:

1. Ask which Gmail address to connect, if it was not provided.
2. Check the actual Hermes runtime, installed commands, existing Gmail/Ortie/Himalaya accounts, and token store without exposing secrets.
3. Preserve any existing IMAP/SMTP account if discovery finds one. Do not mention IMAP/SMTP preservation when no existing IMAP/SMTP account is configured. Never silently overwrite a discovered account.
4. If token storage is not initialized, ask exactly: **“โปรดเลือก mode ในการเชื่อมต่อ:”** followed by these numbered choices, and wait for the user's number:
   - **1. Protected interactive mode** — ใช้ GPG key ที่มี passphrase; ปลอดภัยกว่า แต่ต้องใช้ TTY เมื่อจำเป็นต้องปลดล็อก key
   - **2. Unattended container mode** — ใช้ GPG key เฉพาะของ container โดยไม่มี passphrase; เหมาะกับ WebUI/งานเบื้องหลัง แต่ผู้ที่เข้าถึง GPG home ของ container อาจถอด token ได้
   Do not infer a choice from silence or from the user's earlier technical wording. If the user selects **2**, ask for one explicit confirmation before creating the no-passphrase key.
5. Configure or reuse the safest existing OAuth account that has a valid client ID and only `https://mail.google.com/`. Do not make the user understand account names such as `gmail-3`.
6. Start OAuth and show one compact clickable link labeled, for example, `[เปิด Google เพื่อเชื่อม Gmail](<full-url>)`. Never show OAuth parameters as normal prose.
7. Tell the user exactly what to do in three short steps: click the link, approve access, and copy the full address-bar URL after the browser returns to `localhost`. Explain that a localhost error is normal.
8. When the user returns the redirected URL, resume OAuth without repeating it, verify the token silently, configure a separate Gmail API mailbox account, and run one read-only envelope query.
9. Report success in plain language: “เชื่อม Gmail สำเร็จและอ่านอีเมลได้แล้ว” only after real mailbox data is returned.

Never make the user choose between Ortie account names, Gmail backends, raw access-token commands, scopes, redirect URIs, GPG commands, or configuration files unless the assistant encounters a real ambiguity that cannot be resolved safely. Ask one question at a time and wait for the answer before the next user decision.

When the user explicitly requests **Unattended container mode**, treat that as the selected mode for the entire run. Ask for the one required confirmation before creating the dedicated no-passphrase GPG key, then execute the remaining setup in the active Hermes runtime without asking the user to open a terminal or run commands. Do not silently fall back to Protected interactive mode. The run is incomplete unless the pass round trip, OAuth resume, token check, separate Himalaya Gmail API account, and read-only mailbox query all succeed.

## Safety and invariants

1. Work in the actual Hermes container and runtime user. Do not assume the NAS host, a root shell, or another container shares credentials.
2. Never ask the user to paste a password, GPG passphrase, OAuth code, token, client secret, or authorization URL into chat. The complete browser redirect URL may be returned only for the active, matching OAuth flow; process it immediately, do not log it, and do not repeat it.
3. Never put OAuth tokens, client secrets, passphrases, or user-specific email addresses in a shared skill, repository, log, or `.env` file.
4. If an existing IMAP/SMTP configuration is discovered, keep it unchanged as a fallback. If none is discovered, do not create or mention an IMAP/SMTP fallback.
5. Request only Gmail scope unless the user explicitly requests broader access:
   ```text
   https://mail.google.com/
   ```
6. Do not claim success until a real read-only Gmail API query returns mailbox data.
7. Perform setup linearly. Give interactive users one command or one decision at a time.

## Prerequisites

The following must be available in the same container and user environment that will run Hermes:

- `gpg`
- `pass`
- Himalaya v2 with Gmail backend support
- Ortie OAuth broker
- A browser outside the container for Google authorization

A visible TTY is required only for protected passphrase-based GPG operations. WebUI can perform unattended setup and OAuth resume non-interactively after the user completes Google authorization in an external browser.

Discover the runtime first:

```bash
id
printf 'HOME=%s\n' "$HOME"
command -v gpg pass python3
```

If binaries are installed outside `PATH`, use absolute paths. Do not reinstall before checking the active Hermes home and cache.

## Procedure

### 1. Establish the Hermes shell

The assistant must discover and use the actual active Hermes runtime automatically. Do not ask a beginner to guess a container name, user name, or HOME path. Before any write, verify the runtime with:

```bash
id
printf 'HOME=%s\n' "$HOME"
printf 'TTY=%s\n' "$(tty 2>/dev/null || true)"
command -v gpg pass python3 ortie himalaya
```

If a required command is missing, explain which prerequisite is missing and stop before changing the system. If a protected key needs a TTY, say so plainly and offer the unattended mode only after explicit confirmation.

For WebUI, the assistant may execute non-interactive discovery and configuration itself. The user should not be given `docker exec`, `export HOME`, or path-specific commands unless the assistant cannot access the correct runtime.

### 2. Choose the token-storage mode

The user must choose the mode; the skill must never choose, generate, replace, or delete a key without that decision. Explain the trade-off before continuing:

| Mode | Key policy | Runtime behavior | Trade-off |
|---|---|---|---|
| **Protected interactive mode** | Use a user-selected GPG key with a passphrase | Initial setup and sessions that need an unlocked GPG agent require the user's visible TTY | Stronger protection; less suitable for unattended WebUI/background jobs |
| **Unattended container mode** | With explicit user approval, create or use a dedicated GPG key without a passphrase for this container's `pass` store | Non-interactive Hermes processes can read the encrypted token bundle | Easier automation, but anyone who can read the container's GPG home may decrypt the token |

Never request a passphrase in chat. Never place any key ID, private key, token, or user-specific address in the shared skill. Record the selected mode and the verified key ID only in the user's local runtime, not in the repository.

#### Protected interactive mode

The user selects an existing local key, then run:

```bash
pass init <USER_SELECTED_KEY_ID>
```

Test an encrypted round trip in the visible TTY:

```bash
printf 'hermes-gmail-api-test\n' | pass insert -m hermes-gmail-api-test
pass show hermes-gmail-api-test
pass rm -f hermes-gmail-api-test
```

The test is complete only when `pass show` prints the test value. Remove the test entry immediately. If GPG reports `Inappropriate ioctl for device`, restore `GPG_TTY` in the interactive shell; do not silently switch modes.

#### Unattended container mode

Only after explicit confirmation, generate a dedicated key without a passphrase in the actual Hermes runtime, show its key ID/fingerprint for the user to review, initialize `pass` with that confirmed key, and perform a non-interactive encrypt/decrypt round trip. Do not reuse, overwrite, or delete an existing password store without showing the user the scope and backup/rollback plan first. The key remains local to the user's container and is never copied into the skill or chat.

### 3. Verify Ortie and configure a Gmail account

First inspect the actual installed command and help output:

```bash
ortie --version
ortie --help
```

The assistant must then inspect the help for the documented account-configuration route and execute it in the active Hermes runtime. A command such as `ortie configure --account gmail-api` is only an example of an internal route; it is never a command for the user to copy or run. In WebUI, do not ask the user to open a terminal, enter the container, provide a TTY, or approve opening a wizard before checking the installed help and available non-interactive route. If a documented non-interactive route exists, the assistant must use it. If no such route exists, do not guess menu positions: inspect the actual interface through an available PTY/automation mechanism, or report the concrete runtime limitation and ask only for the minimum user action that cannot be performed.

In the wizard:

- Enter the user's Gmail address.
- Choose Ortie's built-in **Thunderbird OAuth application preset** when it is offered. Ortie supplies that preset's Client ID internally; Thunderbird does not need to be installed, and the user does not need to find or enter a Client ID.
- Do not choose `Custom application` unless the user intentionally provides their own OAuth client configuration.
- Remove Calendar, Contacts, and CardDAV scopes.
- Leave only `https://mail.google.com/`.
- Choose `pass` as token storage.
- Use a stable token entry name, conventionally `gmail`.
- Save the configuration.

Never write instructions such as “press Down five times,” “choose the sixth option,” “send Ctrl-C and rerun,” or any other position-dependent keyboard navigation unless the exact installed wizard output has been captured and verified in the current runtime. If the prompt is unclear, stop and ask what labels are visibly shown, or use the documented non-interactive configuration path. Do not narrate internal tool-selection uncertainty to the user.
The account name in Ortie (for example `gmail-3`) is not necessarily the pass entry name. Verify the actual `storage.write.command` in the Ortie config without displaying secrets.

Before saving Ortie, inspect all configured OAuth applications and their client-ID presence without displaying secrets. Also inspect the active workspace and known runtime locations for an existing Google OAuth client JSON file; do not ask the user to guess or supply a path before this discovery. Prefer a discovered existing application/file with a valid client ID and Gmail-only scope.

If no valid client ID or client JSON exists, do not assume the user knows Google Cloud, OAuth, projects, APIs, consent screens, credentials, or JSON files. Do not stop with “upload the JSON” as if that were self-explanatory. Explain briefly that Google requires a one-time OAuth app setup before Rosé can generate the sign-in link, then guide the beginner one visible step at a time: open Google Cloud Console, select or create a project, enable Gmail API, configure the OAuth consent screen and add the intended Gmail address as a test user when applicable, create an OAuth Client ID of type Desktop app, and download the JSON file. Ask the user to upload that downloaded file to the workspace using the WebUI file upload; never ask them to open a terminal, enter the container, set environment variables, or paste JSON. If the user cannot complete a step, ask which screen they see and continue from there.

After the file is uploaded, the assistant must discover it, read and validate it in the active Hermes runtime without printing its contents, configure Ortie using the documented route, preserve any existing secret reference without exposing it, verify that the client ID is non-empty, and immediately generate the OAuth link in the same run. Never request or accept the client secret in chat, and never invent or fabricate a client ID.

### 4. Complete OAuth outside the container

Start authorization:

```bash
ortie auth get --account <ortie-account>
```

The command prints an authorization URL plus the state and PKCE values required by the matching resume command. In WebUI, do not expose the long URL as raw text when presenting it to the user. Render it as a descriptive Markdown link whose visible label contains no OAuth parameters, for example:

```markdown
[เปิด Google เพื่ออนุญาต Gmail API](<authorization-url>)
```

The assistant must preserve the complete URL inside the link target, including `state`, `code_challenge`, `code_challenge_method`, `redirect_uri`, and `scope`. Do not modify, shorten, decode, or regenerate it. Tell the user to:

1. Click the descriptive link to open Google in their browser.
2. Sign in as the intended Gmail account and approve the requested Gmail scope.
3. After Google redirects to `http://localhost`, copy the complete URL from the browser address bar. The localhost page may show a connection error; that is expected because the headless container has no browser listener.
4. Return to WebUI and provide the complete redirected URL so the assistant can run the exact resume command using the original state and PKCE values.

If the platform strips or refuses Markdown links, show the URL only in a clearly labeled code block and explain that it must be opened manually. Never invent a replacement URL.

Never ask the user to paste the authorization code or token. A redirected URL contains sensitive, short-lived OAuth parameters, so process it only for the matching flow, do not log it, and do not repeat it in the response. After receiving it, run the exact command shown by Ortie, for example:

```bash
ortie auth resume --state='<state-from-ortie>' --pkce='<pkce-from-ortie>' '<complete-redirected-uri>'
```

Verify token storage without printing the token:

```bash
ortie token get --account <ortie-account> >/dev/null 2>&1 && echo ORTIE_TOKEN_OK
```

### 5. Configure Himalaya's Gmail backend

Before configuring, inspect existing Himalaya accounts. If an IMAP/SMTP account exists, explicitly say it will be preserved and create a separate Gmail API account. If no such account exists, omit the preservation sentence and simply create the Gmail API account.

Run:

```bash
himalaya configure --account gmail-api
```

Choose:

- The target Gmail address.
- `Gmail API` rather than `IMAP + SMTP`.
- Gmail user ID `me`.
- `Custom shell command` if the `pass` strategy returns Ortie's JSON token bundle.

For Ortie's JSON token bundle, configure Himalaya's custom shell command to emit only the raw `access_token`:

```bash
pass show <verified-pass-entry> | python3 -c 'import sys,json; data=json.load(sys.stdin); token=data.get("access_token"); assert isinstance(token,str) and token; print(token, end="")'
```

Replace `<verified-pass-entry>` only with the pass entry name discovered from Ortie's actual `storage.write.command`; do not assume it equals the Ortie account name. The command must write nothing except the access token to stdout. Do not use `pass show <verified-pass-entry>` directly when it returns Ortie's JSON bundle containing `access_token`, `refresh_token`, `expires_in`, `issued_at`, `scope`, and `token_type`; Gmail expects the raw access token. Validate the extractor locally without displaying the token, for example by checking that it exits successfully and that its output is non-empty, then run the read-only Gmail query.

If the wizard accepts the configuration test, save it as a separate account. Do not overwrite any discovered existing account. If the wizard's prompts differ from this description, follow the actual displayed labels; never infer a choice from its menu index.

### 6. Read-only verification

Run a small Gmail API query:

```bash
himalaya envelope list --account <himalaya-account> --backend gmail --page-size 5
```

Completion requires actual envelopes/messages returned from Gmail API. A successful configuration test alone is insufficient.

## Optional write verification

Do not run automatically. If the user explicitly requests an end-to-end write test, first explain the side effect and obtain confirmation. A safe test may create a uniquely named temporary Gmail Label, verify it through the Gmail backend, then remove it. Never use a real production label name for a test, and report each mutation clearly.

## Common pitfalls

0. **Interactive wizard uncertainty:** Never guess which tool, menu item, or backend to select. Do not use fixed keypress counts, menu indexes, Ctrl-C recovery plans, or imagined prompts. Inspect the current command's help/output and follow visible labels. If the installed interface differs, stop and adapt from real output rather than narrating speculation.
1. **Desktop/container confusion:** `xdg-open` fails in a headless container. Use an external browser and `auth resume`.
2. **Wrong runtime:** A host root shell may not share the Hermes user's HOME, GPG home, pass store, or Ortie config.
3. **Passphrase prompt failure:** `GPG_TTY` and an interactive TTY are required for passphrase-protected keys.
4. **Wrong pass entry:** Ortie account `gmail-3` may still store its token under `pass gmail`. Use the configured storage command, not the account name.
5. **401 from Gmail:** First inspect the configured token command without printing its secret. If `pass` returns an Ortie JSON bundle, Himalaya must receive only its non-empty string `access_token`, not the full JSON. Extract it with the validated JSON command in step 5, using the actual pass entry from Ortie's `storage.write.command`. Do not create or refresh credentials merely to fix this formatting error; after correcting the command, rerun the read-only envelope query.
6. **Missing client ID:** Prefer Ortie's built-in **Thunderbird OAuth application preset** when offered; Ortie supplies its Client ID internally, and Thunderbird does not need to be installed. Do not choose `Custom application` unless the user intentionally provides their own OAuth client configuration. If no built-in preset with a non-empty Client ID is available, follow the user-owned OAuth client JSON path; never invent or request a Client ID in chat.
7. **Scope creep:** Thunderbird defaults may include Calendar, Contacts, or CardDAV. Remove them before authorization.
8. **Premature success:** Installed, configured, authenticated, and verified are different states. Only a successful read-only Gmail API query proves the connection works.
9. **Unwanted mutation:** Installation must not create labels or change mail. Label workflows belong in a separate, explicitly authorized step.
10. **Secret leakage:** Never commit `config.toml` containing client secrets, pass output, OAuth URLs, redirected URIs, or logs with credentials.

## Verification checklist

- [ ] Correct container, user, HOME, and interactive TTY verified.
- [ ] User selected Protected interactive mode or explicitly approved Unattended container mode.
- [ ] In Protected mode: user-selected GPG key confirmed; no key generated by the skill.
- [ ] In Unattended mode: dedicated key was explicitly approved, its ID/fingerprint reviewed, and non-interactive round trip succeeded.
- [ ] `pass` round trip succeeded and test entry was removed.
- [ ] Ortie configured with a valid OAuth client.
- [ ] Only Gmail scope remains.
- [ ] OAuth completed through external browser and resume flow.
- [ ] `ORTIE_TOKEN_OK` confirmed without exposing the token.
- [ ] Himalaya Gmail backend configured separately from IMAP/SMTP.
- [ ] Raw access token extraction used when Ortie stores JSON.
- [ ] Read-only Gmail API envelope query returned real data.
- [ ] No Gmail labels or messages were mutated during installation.
