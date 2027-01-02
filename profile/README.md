# c6s

**Your agents ask. You decide.**

[c6s](https://c6svault.com) is a password manager. It keeps your passwords and keys
encrypted. When a script or an AI agent needs one, your iPhone shows exactly what it will
run, and you approve it once.

## How a request works

1. **Something needs a secret.** Your script asks through the c6s command line tool. It
   names the secret, never the value.
2. **Your iPhone shows the details.** You see the full command, the folder, the computer
   and which secrets it would get.
3. **It runs once.** Approve, and that exact command gets those secrets one time. Deny,
   and nothing happens.

c6s also holds logins, one-time codes, SSH keys, notes and files, shares a copy of an item
by link, and has vaults for organizations. Items are encrypted before they leave your
device, and our server can't open them.

## Get c6s

c6s is in beta and free, and anyone can create an account. Start with the iPhone: it holds your
vault and approves everything else. The iPhone app comes by an invitation mail for now.

| | Install | Needs |
| --- | --- | --- |
| iPhone | TestFlight, by invitation mail | iOS 17, and iOS 26 for organization vaults |
| Mac | `brew install --cask c6svault/tap/c6s-app` | macOS 14 |
| Command line | `brew install c6svault/tap/c6s` | Apple silicon Mac with macOS 14. [Ubuntu](https://github.com/c6svault/cli#install) is a preview |
| Claude Code and Codex | [c6s skills](https://github.com/c6svault/skills#install) | The command line tool |

## Repositories

| Repository | What it is |
| --- | --- |
| [apple](https://github.com/c6svault/apple) | The iPhone app (GPL-3.0) |
| [android](https://github.com/c6svault/android) | The Android app, in development (GPL-3.0) |
| [cli](https://github.com/c6svault/cli) | The command line tool (GPL-3.0) |
| [relay](https://github.com/c6svault/relay) | The server part that carries requests and sealed results (AGPL-3.0) |
| [web](https://github.com/c6svault/web) | The website and the web app (AGPL-3.0) |
| [skills](https://github.com/c6svault/skills) | Skills for Claude Code and Codex (MIT) |
| [homebrew-tap](https://github.com/c6svault/homebrew-tap) | Homebrew packages (MIT) |
| [feedback](https://github.com/c6svault/feedback) | Bug reports, ideas and questions |

The source of the Mac app and the rest of the server isn't public.

## Help

Ask or report a bug in [feedback](https://github.com/c6svault/feedback/issues/new/choose).
Report a vulnerability [privately](https://github.com/c6svault/.github/blob/main/SECURITY.md),
never in a public issue.
