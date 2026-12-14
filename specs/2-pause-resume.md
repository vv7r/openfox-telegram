# Spec: `/pause` and `/resume` commands

## Context

Issue: https://github.com/vv7r/openfox-telegram/issues/2 ("Pas de /pause ni /resume dans Telegram").

Today the only lever on a running agent from Telegram is `/stop` (`⏹ stop` key). It calls `POST /api/sessions/:id/stop`, which abandons the turn, empties OpenFox's message queue and cancels pending questions and permission requests. The OpenFox web UI also has a cooperative ⏸ Pause / ▶ Resume control, and the plugin does not offer it.

OpenFox already exposes everything server side (checked against `co-l/openfox` `main`: `src/server/index.ts`, `src/server/session/manager.ts`, `src/server/ws/server.ts`, `src/shared/types.ts`, `src/shared/protocol.ts`, `e2e/pause.test.ts`):

- `POST /api/sessions/:id/pause`, no body.
  - `200 { "success": true, "pauseState": "pending" }`.
  - `404 { "error": "Session not found" }`.
  - `409 { "error": "Session is not running" }` when `session.isRunning` is false.
  - `409 { "error": "A pause is already in progress" }` when the pause state is not `none` (`pending`, `paused` or `resuming`).
- `POST /api/sessions/:id/resume`, no body.
  - `200 { "success": true, "pauseState": "none" }` when it cancels a pending pause (the running request was never interrupted).
  - `200 { "success": true, "pauseState": "resuming" }` when it releases a paused agent.
  - `404 { "error": "Session not found" }`.
  - `409 { "error": "Nothing to resume" }` when the state is `none` or `resuming`.
- Pause state type: `PauseState = 'none' | 'pending' | 'paused' | 'resuming'`. Transitions: `none → pending` (pause requested), `pending → paused` (the agent reached the gate before its next LLM request), `pending → none` (resume cancels it, or the turn ends first), `paused → resuming → none` (resume releases the agent). A stop or the end of the run (`setRunning(false)`) clears any state back to `none`.
- WebSocket event, sent to clients subscribed to the session on every transition: `{ "type": "session.pause", "sessionId": "<id>", "payload": { "pauseState": "<PauseState>" } }`.
- `GET /api/sessions/:id` returns `session.pauseState` (absent means `none`) next to `session.isRunning`.
- A message posted to `POST /api/sessions/:id/message` while the session runs is queued by OpenFox; it never calls `requestResume`, so it does not resume a paused agent.

In the plugin (`src/index.js`): `BOT_COMMANDS` / `BOT_COMMANDS_EN` list the `/` commands; `OpenFoxRestClient.stopSession()` is the only control call; `Conversation.handleText()` routes commands; the runtime's `dispatch()` runs `/stop`, `/status`, `/agents`, `/criteria` and `/branch` at once (not behind the running turn); `createWsSubscribe()` keeps only the active session's events and only a whitelist of event types; `showStatus()` builds the `/status` text from `getSessionDetail()`; strings live in `MESSAGES.fr` / `MESSAGES.en`.

Human decision (issue comments): **Go**. Commands only (`/pause`, `/resume`), **no keyboard button**. A message sent during a pause waits in OpenFox's queue and does **not** resume the agent. The pause is cooperative (the current LLM request finishes); an immediate stop is out of scope.

## User story

As the authorized Telegram user following the agent from my phone, I want to pause the agent with `/pause` and continue it with `/resume`, so that I can stop it from going further in a doubtful direction, or read what it did, without losing the turn, its queued messages or its pending questions as `/stop` does.

## Acceptance criteria

All criteria are checked with `node:test` in `src/index.test.js`, using the existing fakes (`fakeTelegram()`, `fakeTimer()`, `fakeSubscribe()`, a fake `rest` object, or a fake `fetchImpl` for `OpenFoxRestClient`). "Active session" means `conv.state.sessionId`. Texts are given as `fr` / `en`; the locale is the conversation's (`this._locale`), French by default.

New strings (keys in `MESSAGES.fr` and `MESSAGES.en`, used verbatim by the criteria below):

| Key                    | fr                                                                                    | en                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `pause_requested`      | `⏸ Pause demandée : l'agent s'arrêtera avant sa prochaine requête au modèle.`         | `⏸ Pause requested: the agent stops before its next model request.`   |
| `paused`               | `⏸ En pause. /resume pour reprendre, /stop pour arrêter.`                             | `⏸ Paused. /resume to continue, /stop to stop.`                       |
| `nothing_to_pause`     | `Rien à mettre en pause.`                                                             | `Nothing to pause right now.`                                         |
| `pause_already`        | `⏸ Une pause est déjà demandée ou en cours.`                                          | `⏸ A pause is already requested or in progress.`                      |
| `pause_failed`         | `⚠️ Pause impossible : {err}`                                                         | `⚠️ Could not pause: {err}`                                           |
| `pause_cancelled`      | `▶ Pause annulée : l'agent continue.`                                                 | `▶ Pause cancelled: the agent keeps going.`                           |
| `resumed`              | `▶ Reprise : l'agent continue.`                                                       | `▶ Resumed: the agent continues.`                                     |
| `nothing_to_resume`    | `Rien à reprendre.`                                                                   | `Nothing to resume right now.`                                        |
| `resume_failed`        | `⚠️ Reprise impossible : {err}`                                                       | `⚠️ Could not resume: {err}`                                          |
| `status_pause_pending` | `pause demandée`                                                                      | `pause requested`                                                     |
| `status_paused`        | `en pause`                                                                            | `paused`                                                              |
| `paused_queued`        | `⏸ Agent en pause : message mis en file. /resume pour reprendre, /stop pour arrêter.` | `⏸ Agent paused: message queued. /resume to continue, /stop to stop.` |

`{err}` is the error's `message` (as for the existing `/stop` failure), e.g. `OpenFox 500: boom`.

### REST client

1. **pauseSession calls the pause endpoint.** Given an `OpenFoxRestClient` with a fake `fetchImpl` answering `200 { success: true, pauseState: 'pending' }`, when `pauseSession('s 1')` is called, then exactly one request is made to `<baseUrl>/api/sessions/s%201/pause` with method `POST`, and the call resolves to `{ success: true, pauseState: 'pending' }`.
2. **resumeSession calls the resume endpoint.** Given the same setup answering `200 { success: true, pauseState: 'resuming' }`, when `resumeSession('s1')` is called, then exactly one `POST` is made to `<baseUrl>/api/sessions/s1/resume`, and the call resolves to `{ success: true, pauseState: 'resuming' }`.
3. **Errors keep their status.** Given a fake `fetchImpl` answering `409 { error: 'Nothing to resume' }`, when `resumeSession('s1')` is called, then it rejects with an error whose `status` is `409` and whose `message` is `OpenFox 409: Nothing to resume` (same behavior as every other `_request` call; the same holds for `pauseSession`).

### Command list

4. **Both commands are in the `/` list, FR and EN.** `BOT_COMMANDS` contains `{ command: 'pause', description: "Mettre l'agent en pause" }` and `{ command: 'resume', description: "Reprendre l'agent en pause" }`, placed right after `stop`; `BOT_COMMANDS_EN` contains `{ command: 'pause', description: 'Pause the agent' }` and `{ command: 'resume', description: 'Resume the paused agent' }`, at the same positions. Both lists keep the same command names in the same order, and `registerBotCommands()` registers them unchanged (French by default, English with `languageCode: 'en'`).
5. **No keyboard button.** `menuKeyboard()` (with and without a session) still holds exactly `▶️ start`, `⏹ stop`, `🤖 agents`, `📊 status` (or only `▶️ start`): no pause or resume key is added, and `KEYBOARD_COMMANDS` is unchanged.

### /pause

6. **Pause during a turn started from Telegram.** Given an active session `s1` with a turn running from Telegram (`conv.runTurn('s1', 'go')` started, a `session.running { isRunning: true }` event received), when the authorized user sends `/pause`, then `rest.pauseSession` is called exactly once with `'s1'`, no other session id is ever passed to it, `rest.stopSession` is not called, the turn is not ended, and Telegram receives `pause_requested` (`⏸ Pause demandée : l'agent s'arrêtera avant sa prochaine requête au modèle.` / `⏸ Pause requested: the agent stops before its next model request.`).
7. **`/pause` does not wait behind the running turn.** Given the runtime (`createRuntime`) with a turn running for the chat, when the authorized user sends `/pause` (and later `/resume`), then the command is handled at once (as `/stop` is), before the turn ends; `isCommand('/pause')` and `isCommand('/resume')` are true, so neither is forwarded to OpenFox as a plain message or queued with `queueText`.
8. **Pause of a turn started elsewhere.** Given an active session `s1` with no turn started from Telegram, whose agent runs (started from the web UI), when the user sends `/pause`, then `rest.pauseSession('s1')` is called and `pause_requested` is sent; on OpenFox's answer the plugin relies on the server's `409 Session is not running` rather than on a local guess (no extra `getSessionDetail` call is required).
9. **pending → paused is announced once.** Given criterion 6, when the turn's subscription receives `{ type: 'session.pause', payload: { pauseState: 'pending' } }` then `{ type: 'session.pause', payload: { pauseState: 'paused' } }`, then Telegram receives `paused` (`⏸ En pause. /resume pour reprendre, /stop pour arrêter.` / `⏸ Paused. /resume to continue, /stop to stop.`) exactly once, and nothing is sent for `pending`. A repeated `paused` event without a state change in between sends nothing more.
10. **Typing indicator stops while paused.** Given criterion 9, while the last pause state received is `paused`, the turn's "typing…" loop sends no `sendChatAction` on the next timer ticks; after a `session.pause` event with `resuming` or `none` (or any `chat.delta` / `chat.tool_call`), the typing loop runs again until the turn ends.
11. **A paused turn does not time out.** Given a turn paused as in criterion 9 and `getSessionDetail('s1')` answering `{ session: { isRunning: true, pauseState: 'paused' } }`, when the turn watchdog fires after `turnTimeoutMs` of silence, then the turn is not ended, `turn_timeout` is not sent, and the watchdog is re-armed (existing behavior of `_stillRunning`, kept).
12. **No active session.** Given a conversation with no active session (`state.sessionId` null), when the user sends `/pause` (or `/resume`), then neither `pauseSession` nor `resumeSession` is called and Telegram receives `no_active_session` (`Pas de session active. Utilisez /start pour en choisir une.` / `No active session. Use /start to pick one.`) with the start-only keyboard (`menuKeyboard({ session: false })`).
13. **409, session not running.** Given `rest.pauseSession` rejecting with an error `{ status: 409, message: 'OpenFox 409: Session is not running' }`, when the user sends `/pause`, then Telegram receives `nothing_to_pause` (`Rien à mettre en pause.` / `Nothing to pause right now.`), and never the raw error text.
14. **409, pause already pending or paused.** Given `rest.pauseSession` rejecting with `{ status: 409, message: 'OpenFox 409: A pause is already in progress' }`, when the user sends `/pause`, then Telegram receives `pause_already` (`⏸ Une pause est déjà demandée ou en cours.` / `⏸ A pause is already requested or in progress.`). The choice between criteria 13 and 14 is made on `status === 409` plus the presence of `already in progress` in the message; any other 409 gives `nothing_to_pause`.
15. **Network or server error on pause.** Given `rest.pauseSession` rejecting with `{ status: 500, message: 'OpenFox 500: boom' }` (or an error with no `status`, e.g. `fetch failed` / a timeout), when the user sends `/pause`, then Telegram receives `pause_failed` with that message (`⚠️ Pause impossible : OpenFox 500: boom` / `⚠️ Could not pause: OpenFox 500: boom`), the running turn (if any) is not ended, and the failure is logged with `logger.error` with the session id and the error message only. A `404` is handled the same way.

### /resume

16. **Resume a paused agent, same turn, same thread.** Given criterion 9 (turn paused), when the user sends `/resume` and `rest.resumeSession('s1')` resolves `{ success: true, pauseState: 'resuming' }`, then `resumeSession` is called exactly once with `'s1'`, Telegram receives `resumed` (`▶ Reprise : l'agent continue.` / `▶ Resumed: the agent continues.`), `rest.sendMessage` is not called again (no new turn), and the next `chat.tool_call` / `chat.tool_result` events update the same progress message (`editMessageText` on the same `message_id` as before the pause); the final answer of the turn is sent exactly once at `chat.done`.
17. **Resume cancels a pending pause.** Given a pause requested (criterion 6) but no `paused` event yet, when the user sends `/resume` and `rest.resumeSession('s1')` resolves `{ success: true, pauseState: 'none' }`, then Telegram receives `pause_cancelled` (`▶ Pause annulée : l'agent continue.` / `▶ Pause cancelled: the agent keeps going.`) and not `resumed`; a later `session.pause { pauseState: 'none' }` event sends nothing, and `paused` is never sent for this pause.
18. **409, nothing to resume.** Given `rest.resumeSession` rejecting with `{ status: 409, message: 'OpenFox 409: Nothing to resume' }`, when the user sends `/resume`, then Telegram receives `nothing_to_resume` (`Rien à reprendre.` / `Nothing to resume right now.`), never the raw error text.
19. **Network or server error on resume.** Given `rest.resumeSession` rejecting with `{ status: 502, message: 'OpenFox 502: bad gateway' }` (or an error without `status`), when the user sends `/resume`, then Telegram receives `resume_failed` with that message (`⚠️ Reprise impossible : OpenFox 502: bad gateway` / `⚠️ Could not resume: OpenFox 502: bad gateway`), the turn is not ended, and the failure is logged with `logger.error` (session id and error message only).

### Pause state transitions

20. **The turn ends while a pause is pending.** Given a pause requested (criterion 6), when the turn receives `session.pause { pauseState: 'none' }` then `chat.done` (the agent finished before reaching the gate), then the answer is forwarded as usual, and neither `paused` nor any pause message is sent.
21. **resuming → none sends nothing.** Given criterion 16, when the subscription receives `session.pause { pauseState: 'resuming' }` then `session.pause { pauseState: 'none' }`, then no Telegram message is sent for these two events (the `resumed` confirmation already came from the REST answer).
22. **Pause or resume from the web UI, follow mode.** Given follow mode on (`follow: true`), the active session `s1` watched, no turn started from Telegram, when the watcher receives `session.pause { pauseState: 'paused' }`, then Telegram receives `paused` once, and the watcher's typing indicator stops; with follow mode off, nothing is sent for any `session.pause` event outside a turn started from Telegram.

### /status

23. **Pause state in /status.** Given an active session whose `getSessionDetail` answers `session.isRunning: true` and `session.pauseState`, when the user sends `/status`, then the `⏳ Agent : …` / `⏳ Agent: …` line shows `status_paused` (`en pause` / `paused`) for `paused`, `status_pause_pending` (`pause demandée` / `pause requested`) for `pending`, and the existing `status_running` (`en cours` / `working`) for `resuming` or `none` or an absent `pauseState`; with `isRunning: false` it shows `status_idle` (`au repos` / `idle`) whatever `pauseState` says. The other lines of the status template are unchanged.

### /stop and queued messages

24. **/stop works on a paused session and is unchanged.** Given a turn paused as in criterion 9, when the user sends `/stop`, then `rest.stopSession('s1')` is called exactly once, `rest.resumeSession` is not called, the turn ends, and Telegram receives `stopped` (`Tour arrêté.` / `Turn stopped.`), exactly as for a running turn. Without a turn started from Telegram, `/stop` keeps using `stopActiveSession()`: when `getSessionDetail` answers `isRunning: true, pauseState: 'paused'`, it calls `stopSession('s1')` and sends `stopped`.
25. **A message sent while paused goes to OpenFox's queue and does not resume.** Given a turn paused as in criterion 9, when the user sends the plain text `look at the README first`, then `rest.sendMessage('s1', 'look at the README first', …)` is called once (the existing queue path, `queueText`), Telegram receives the existing `queued` text (`📥 Ajouté à la file : l'agent le lira après sa tâche en cours.` / `📥 Queued: the agent reads it after its current task.`), `rest.resumeSession` is never called, and no `resumed` / `pause_cancelled` message is sent. The same holds for a photo or file sent while paused (`handleFile` uses the same queue path).

### Turn started on an already-paused session

The session can be paused with no Telegram turn to see the `paused` event: the Telegram turn ended while OpenFox stayed paused, the plugin restarted during a pause, or the pause came from the web UI with follow mode off. The rule: `runTurn()` without `launch` (the path of `forwardText()`, `handleFile()` and the agent `/` commands) reads `getSessionDetail(sessionId)` once, before it starts the typing loop (`startTyping()`) and before `rest.sendMessage()`, and starts the turn in the pause state it finds. A workflow launch (`runTurn` with `launch`) does not read it and is unchanged.

Order while the read is pending (it can take up to `REQUEST_TIMEOUT_MS`, 30 s): `runTurn()` sets `this._turn`, `this._turnSessionId` and `this._abortTurn` **before** it calls `getSessionDetail()`, so `/stop` and a second message see a running turn during the read (`isTurnRunning()` is true, `/stop` takes the running-turn path, not `stopActiveSession()`). The turn's first post (`rest.sendMessage()` of the turn's own message) still comes before any message queued on that turn: `queueText()` waits until the turn's first post has settled (resolved or rejected) before it calls `rest.sendMessage()` for its own message, and posts it right then, without waiting for the turn to end. If the turn ends before its first post (`/stop` during the read), the turn's message is never posted, whatever the read answers afterwards, and a message waiting in `queueText()` is not posted either (as `/stop` empties OpenFox's queue). A workflow launch keeps today's order: its turn has no first post to wait for, and `queueText()` does not wait.

26. **Plain text on an already-paused session.** Given an active session `s1`, no turn started from Telegram (`isTurnRunning()` false), follow mode off (no busy watcher on `s1`), and `getSessionDetail('s1')` answering `{ session: { isRunning: true, pauseState: 'paused' } }`, when the authorized user sends `hello`, then `getSessionDetail('s1')` is called exactly once before any `sendChatAction` and before `rest.sendMessage`; `rest.sendMessage('s1', 'hello', undefined)` is called exactly once (OpenFox queues it, the agent is not resumed); `rest.resumeSession` is never called; once `sendMessage` resolves, Telegram receives `paused_queued` (`⏸ Agent en pause : message mis en file. /resume pour reprendre, /stop pour arrêter.` / `⏸ Agent paused: message queued. /resume to continue, /stop to stop.`) exactly once; `paused` is not sent; and no `sendChatAction` is sent, neither at once nor on the next timer ticks.
27. **Leaving the pause continues the turn.** Given criterion 26, a further `session.pause { pauseState: 'paused' }` event sends nothing. When the subscription then receives `session.pause` with `resuming` or `none`, or a `chat.delta` / `chat.tool_call` event, then the typing loop starts (one `sendChatAction(chatId, 'typing')` at once, then one per tick) and the turn goes on like any turn: progress messages, texts, and the final answer sent once at `chat.done`. A `/resume` sent during the wait behaves as in criterion 16: `resumeSession('s1')` resolving `{ success: true, pauseState: 'resuming' }` sends `resumed` and calls `rest.sendMessage` no second time.
28. **Photos and files follow the same rule.** Given the setup of criterion 26, when the user sends a photo with the caption `look`, then the file is downloaded as today, `getSessionDetail('s1')` is called once, `rest.sendMessage('s1', 'look', [attachment])` is called exactly once, Telegram receives `paused_queued` exactly once, and no `sendChatAction` is sent until the events of criterion 27 arrive. The same holds for a document (`handleFile()` goes through `runTurn()`).
29. **Pending, resuming or no pause: the turn starts as today.** Given the setup of criterion 26 but `getSessionDetail('s1')` answering `pauseState: 'pending'`, when the user sends `hello`, then `rest.sendMessage('s1', 'hello', undefined)` is called once, the typing indicator is sent at once (the agent still works until its next model request), and no pause message is sent; the turn starts in the `pending` state, so a later `session.pause { pauseState: 'paused' }` sends `paused` once and stops the typing loop (criteria 9 and 10), and a later `/resume` answered `pauseState: 'none'` sends `pause_cancelled` (criterion 17). With `resuming`, `none`, an absent `pauseState`, or `isRunning: false` (whatever `pauseState` says), the turn starts exactly as today, with no pause message.
30. **The pause state cannot be read.** Given the setup of criterion 26 but `getSessionDetail('s1')` rejecting with `{ status: 500, message: 'OpenFox 500: boom' }` (or `fetch failed`, or a `rest` without `getSessionDetail`), when the user sends `hello`, then the turn starts exactly as today (`rest.sendMessage('s1', 'hello', undefined)` called once, typing indicator at once, no `paused_queued`), nothing about the failure is sent to Telegram, no exception escapes `forwardText()`, and the failure is logged once with `logger.warn('telegram: pause state unavailable', { sessionId: 's1', error: 'OpenFox 500: boom' })`: session id and error message only, never the bot token or a Telegram API URL.
31. **The watchdog while waiting on an already-paused session.** Given criterion 26 and no event for `turnTimeoutMs`, when the turn watchdog fires and `getSessionDetail('s1')` answers `isRunning: true` (paused or not), then the turn is not ended, `turn_timeout` is not sent, no `sendChatAction` is sent, and the watchdog is re-armed (as in criterion 11). If it answers `isRunning: false` or fails, the turn ends with `turn_timeout` exactly as today.

32. **The turn counts as running during the read.** Given an active session `s1`, no turn started from Telegram, follow mode off, and a `getSessionDetail` fake that returns a promise the test resolves (or rejects) itself, when the authorized user sends `hello` and the read is still pending, then `getSessionDetail('s1')` has been called once, `conv.isTurnRunning()` is true, `rest.sendMessage` has not been called, and no `sendChatAction` has been sent.
33. **`/stop` during the read: the message is never posted.** Given criterion 32 (read pending), when the user sends `/stop` through the runtime (`createRuntime().dispatch()`, handled at once as today), then `rest.stopSession('s1')` is called exactly once, `getSessionDetail` is not called a second time (`stopActiveSession()` is not used), the turn ends (`conv.isTurnRunning()` is false and the `runTurn()` promise resolves without throwing), and Telegram receives `stopped` (`Tour arrêté.` / `Turn stopped.`). When the test then resolves the read (with `pauseState: 'none'`, `'pending'` or `'paused'`) or rejects it, then `rest.sendMessage` is never called for `hello`, no `sendChatAction`, `paused_queued`, `turn_timeout` or other message is sent, neither at once nor on the next timer ticks, and every subscription opened for the turn is closed. If a plain text was sent during the same read before `/stop` (criterion 34), `rest.sendMessage` is never called for it either. If `stopSession` rejects, the turn still ends and the message is still never posted; Telegram receives `⚠️ {err}` as today instead of `stopped`.
34. **A second message during the read is posted after the first, not after the turn.** Given criterion 32 (read pending), when the user sends the plain text `and the tests` through the runtime, then it is handled at once (not behind the turn in `runInOrder()`) through `queueText()`, and `rest.sendMessage` is still not called, for either message. When the test resolves the read with `{ session: { isRunning: true, pauseState: 'none' } }`, then `rest.sendMessage('s1', 'hello', undefined)` is called first, and `rest.sendMessage('s1', 'and the tests', undefined)` is called only after that first call has resolved: never before it, never at the same time, and without waiting for `chat.done`; Telegram then receives `queued` for the second message, and the turn counts it (`turn.queued`), so the first `chat.done` with reason `complete` does not end the turn (existing behavior). The order is the same when the read resolves `pauseState: 'paused'` (`hello` posted, `paused_queued` sent once, then `and the tests` posted, `queued` sent, `rest.resumeSession` never called) and when the read rejects (`hello` posted as in criterion 30, then `and the tests`). If the post of `hello` rejects (e.g. `OpenFox 500: boom`), the turn ends as today (`⚠️ OpenFox 500: boom`) and `and the tests` is then posted once, with `queued` or `⚠️ {err}` as `queueText()` does today. A photo or file sent during the read follows the same order (`handleFile()` uses `queueText()`).

### Product rules

35. **Unauthorized user gets nothing.** Given the runtime with an authorized user ID `42`, when an update with `/pause` or `/resume` comes from user `43` (or when no authorized ID is set), then `pauseSession` and `resumeSession` are never called and no Telegram message is sent to that chat.
36. **Events from another session never reach Telegram.** Given `createWsSubscribe(baseUrl)('s1', onEvent)` with a fake `WebSocket`, when the socket delivers `{ type: 'session.pause', sessionId: 's2', payload: { pauseState: 'paused' } }`, then `onEvent` is not called; when it delivers the same event with `sessionId: 's1'`, then `onEvent` receives it unchanged (`session.pause` is added to the forwarded event types). In a conversation whose active session is `s1`, a `paused` state of `s2` never produces a Telegram message.
37. **No reasoning or command output added.** The changes forward only `pauseState` from `session.pause`; `chat.thinking` and `chat.tool_output` keep reaching the handlers without content (existing tests stay green), and no pause message contains any text coming from the agent.
38. **The bot token is never logged.** In every path above (success, 409, 5xx, network error), no `logger` call receives the bot token or the Telegram API URL that contains it.

## Out of scope

- Any change to OpenFox (server, web UI, protocol).
- An immediate stop that interrupts the current LLM request: OpenFox only offers a cooperative pause; `/stop` stays the way to abort.
- A `⏸ pause` / `▶ resume` key in the Telegram keyboard, or inline buttons on the pause messages (human decision: commands only).
- Resuming automatically when a message, photo or file is sent during a pause (human decision: it waits in OpenFox's queue).
- Pausing or resuming a **workflow** as such: workflow steps waiting for a choice keep their existing buttons (`workflow_waiting`, `btn_workflow_continue`). `/pause` during a workflow run uses the same session endpoint as for any turn.
- Announcing in Telegram a resume done from the web UI (only the `paused` state is announced from WebSocket events, criteria 9 and 22).
- Pausing a session other than the active one (e.g. via an argument such as `/pause <id>`): an argument is ignored and `/pause <text>` is not a recognized command (it goes through the usual plain-text path).

## Technical impact

- `src/index.js`:
  - `BOT_COMMANDS` and `BOT_COMMANDS_EN`: two entries each (criterion 4).
  - `MESSAGES.fr` and `MESSAGES.en`: the twelve new keys above.
  - `OpenFoxRestClient`: `pauseSession(sessionId)` and `resumeSession(sessionId)`, built like `stopSession()`.
  - `isCommand()`: `/pause` and `/resume`.
  - `Conversation.handleText()`: routes `/pause` and `/resume` to two new methods; the turn runner and the follow watcher handle `session.pause` (announce `paused` once, pause and restart the typing loop).
  - `runTurn()` (without `launch`): reads `getSessionDetail(sessionId)` once before `startTyping()` and `rest.sendMessage()`; on `paused` it holds the typing loop, sends `paused_queued` after the message is posted, and starts the turn's pause state there; on `pending` it starts the turn's pause state there with typing on; on a failure it logs a warning and starts as today. Order: `this._turn`, `this._turnSessionId` and `this._abortTurn` are set before the read, then the read, then (if the turn has not ended meanwhile) the typing loop, the subscription and `rest.sendMessage()`; if `finish()` ran during the read (`/stop`), `runTurn()` posts nothing, starts no typing loop, closes any subscription and returns (criteria 26 to 34).
  - `queueText()`: waits for the running turn's first post to settle before its own `rest.sendMessage()`, and posts nothing if that turn ended before its first post; a workflow turn (`launch`) is not waited on (criteria 33 and 34).
  - `showStatus()`: the activity value takes `session.pauseState` into account.
  - `createWsSubscribe()`: `session.pause` added to the forwarded event types (the existing `sessionId` filter applies).
  - `createRuntime().dispatch()`: `/pause` and `/resume` handled at once, like `/stop`.
- `src/index.test.js`: tests for the criteria above, with the existing fakes.
- `README.md`: the "Using it" section lists `/pause` (cooperative: the agent stops before its next model request) and `/resume`, says that a message sent during a pause waits in OpenFox's queue, that `/stop` also stops a paused agent, and that `/status` shows the pause; the keys table is unchanged.
- `CHANGELOG.md`: an entry for the release that ships it (by the release step, not by this spec).
- Stored data: **no change**. The pause state is not persisted by the plugin: it is read from OpenFox (`session.pauseState`, `session.pause` events) and only held in memory for the running turn or watcher. The plugin's persisted state (active session, project, settings) keeps its current format.
- Dependencies: **none** added (plain ESM, Node 22+ built-ins only).

## Risks

- **product-go-no-go**: settled. The human answered Go on the issue (decision relayed by tg-po, confirmed by tg-gatekeeper); this spec follows the three answers (Go, commands only, a message during a pause does not resume).
- **open-questions**: none left (see below). The one question not asked in Orca (cooperative vs immediate pause) has a single possible answer, since OpenFox only offers a cooperative pause; an immediate stop is out of scope.
- **user-data**: no new data stored, nothing persisted changes format; messages sent during a pause go to OpenFox's queue exactly as today.
- **new-dependency**: none.
- **security**:
  - Only the authorized user: `/pause` and `/resume` go through `isAuthorized()` in `dispatch()` like every other update (criterion 35). These commands only call OpenFox's pause and resume endpoints of the active session; they cannot reach another session or run anything.
  - Token never logged: the new log lines carry the session id and the error message only (criterion 38); OpenFox URLs do not contain the bot token.
  - Nothing from another session: `session.pause` goes through the existing `sessionId` filter of `createWsSubscribe()`, and the commands always use `state.sessionId` (criteria 6 and 36).
  - No reasoning or command output to Telegram: only the `pauseState` value is read from the new event (criterion 37).
- **Behavioral risk, the watchdog**: a pause can last longer than `turnTimeoutMs` (5 minutes). The watchdog already asks OpenFox whether the session still runs (`isRunning` stays true while paused), so the turn is kept (criterion 11). If OpenFox cannot be reached at that moment, the turn ends on the Telegram side as today, while the session stays paused on OpenFox; `/status` and `/resume` still work then, because neither depends on a turn started from Telegram. A message sent afterwards starts a turn that reads the pause state first (criteria 26 to 34), so the user is told the agent is paused and the typing indicator stays off; the same holds after a plugin restart or a web UI pause with follow mode off.
- **Extra call per turn**: every Telegram turn without `launch` makes one more `GET /api/sessions/:id` before posting. A slow answer delays the post by at most the REST client's timeout (`REQUEST_TIMEOUT_MS`, 30 s); during that wait the turn already counts as running, so `/stop` cancels the post and a second message is posted right after the first (criteria 32 to 34); a failure never blocks the message (criterion 30).
- **Upstream contract risk**: the 409 messages are matched on OpenFox's text `A pause is already in progress`; if OpenFox changes it, the user gets `nothing_to_pause` instead of `pause_already`, never a raw error.

## Open questions

None.
