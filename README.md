# OpenFox Telegram Bridge

Drive [OpenFox](https://github.com/co-l/openfox) from Telegram: pick a project and a session, send tasks to the agent, follow its work, answer its questions and permission requests, from your phone.

The plugin runs inside OpenFox and talks to the server it runs in. Plain ESM, no dependencies (Node 22+).

## Setup

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
2. Get your Telegram user ID from [@userinfobot](https://t.me/userinfobot).
3. In OpenFox, open **Settings → Plugins**, install from `https://github.com/vv7r/openfox-telegram`, and enable it.
4. In the plugin settings, fill in the **bot token** and the **authorized user ID**, then disable and enable the plugin once to apply the token.
5. Send `/start` to your bot.

Only the authorized user can use the bot. Without an ID, it answers nobody.

## Using it

The keys under the input:

| Key       | Does                                                                           |
| --------- | ------------------------------------------------------------------------------ |
| ▶️ start  | Lists the projects, then their sessions (closes the active session)            |
| ⏹ stop    | Stops the agent                                                                |
| 🤖 agents | Switches between builder and planner, toggles night mode                       |
| 📊 status | Project, session, git branch, agent, model, night mode, activity, context used |

Without an active session, only ▶️ start is shown. Typing `/` lists the commands, in French or English: the four keys, plus `/pause` and `/resume` (see below), `/model` (switch the session's model: providers by name, 10 models per page, type a word to filter), `/criteria` (see below), `/sessions` (sessions of the project), `/new` (new project), `/new_session` (new session), and the git commands below.

Git, from the session's folder:

- `/branch` shows the current branch and the others; `/branch <name>` switches the session to a branch; `/branch new <name>` creates a branch from the current one and switches to it. These go straight to OpenFox, without the agent;
- `/commit` asks the agent to commit the changes with a clear message (it does not push); `/commit <message>` uses your message;
- `/push` asks the agent to push the current branch.

`/commit` and `/push` are a ready-made message to the agent: it runs git itself, and any permission request comes as usual.

Pause, as with the web UI's ⏸ Pause / ▶ Resume:

- `/pause` pauses the agent of the active session. The pause is cooperative: the current model request finishes and the agent stops before its next one; `⏸ Paused` is sent once it has stopped;
- `/resume` continues it in the same turn (or cancels a pause not reached yet);
- a message, photo or file sent during a pause waits in OpenFox's queue: it does not resume the agent;
- `/stop` also stops a paused agent, and `/status` shows the pause (`paused` or `pause requested`).

A plain message goes to the active session. While the agent works:

- one progress message lists the tools it runs, long commands folded in an expandable quote;
- a message you send goes to OpenFox's queue at once, as in the web UI;
- questions come with buttons (or answer by message), permission requests with Allow / Deny / Allow everything (as in the web UI, it switches the session to dangerous mode; it is not offered for `git --no-verify`).

At the end of a turn:

- the answer is formatted (bold, code, lists, links); beyond 7,000 characters it comes as a `reponse.md` file;
- the files the agent changed are summed up: `📝 3 files changed (+45 −12)`, with the list;
- while the session has pending criteria, the build buttons follow, as under the web UI's conversation.

Criteria and build, as in the web UI:

- `/criteria` lists the session's acceptance criteria with their state (⏳ pending, 🔄 in progress, ☑️ completed, ✅ passed, ❌ failed); ➕ Add takes the next message as new criteria, one per line; 🤖 Add the proposed criteria runs OpenFox's "Add criteria" command: the agent adds the criteria it proposed (as from the web UI's commands menu); ✖ Cancel removes the buttons and keeps the list (a tapped button goes away too);
- while criteria are pending, one ▶ button per workflow (e.g. ▶ Build & Verify) starts it; ⋮ starts a single step of it. Workflows with parameters are started from the web UI;
- a workflow is followed to its end, through all its steps (builder, verifier…), then its summary is shown as in the web UI (`🏁 Build & Verify finished`, iterations, time, tool calls, tokens, speed) with the criteria counted by state; `⏹ stop` stops it;
- a workflow paused on a step that waits for you (e.g. "Where to work") shows its choices as buttons.

Photos and files (images, PDFs, text and code files, up to 20 MB) are sent to the session as attachments, with their caption.

The active session is kept across restarts. Opening a session shows its last messages; a long one keeps its end.

In OpenFox, the plugin's row in the plugins menu opens a status panel: Telegram connection, bot name, authorized ID, and each chat's session and activity.

## Settings

| Setting                              | Default   |                                                                                                                          |
| ------------------------------------ | --------- | ------------------------------------------------------------------------------------------------------------------------ |
| Bot token                            | —         | Required. Applied when the plugin restarts.                                                                              |
| Authorized user ID                   | —         | Required. Only this Telegram user drives the bot.                                                                        |
| Follow sessions started from OpenFox | off       | Answers, questions, permission requests and changed files of turns started from the web UI reach Telegram too.           |
| OpenFox URL                          | automatic | The plugin finds the port of the OpenFox it runs in. Set it only for an unusual setup. Applied when the plugin restarts. |
| History message count                | 6         | Messages shown when a session is opened.                                                                                 |
| Characters per history message       | 500       | A longer message keeps its last characters.                                                                              |

Settings other than the token and the URL apply at once.

## Development

```bash
npm test
```

## License

MIT
