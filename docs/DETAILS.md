# Jarvis App: details

![Call, Chat, Switch and Operator (example)](app.png)

One phone page with a menu: **Chat** talks to your assistant, **Switch** shows what it is doing, **Operator** tells your Mac what to do. Add it to the home screen on iPhone or Android.

```bash
brew install mertegemencaliskan/jarvis/jarvis-switch
git clone https://github.com/mertegemencaliskan/jarvis-app.git
cd jarvis-app
bash mobile/install.sh /path/to/openclaw.sqlite /path/to/openclaw-agent.sqlite
```

That gives you the Switch page on your Wi-Fi. Chat and Operator act on your Mac, so they need [Tailscale](https://tailscale.com):

1. Copy [`examples/app.example.json`](../examples/app.example.json) to `~/Library/Application Support/jarvis_switch_mobile/app.json` and set your `openclaw` command. Each effort may also name a `model`. Remove `operator` if you don't use [Jarvis Operator](https://github.com/mertegemencaliskan/jarvis-operator).
2. Next to it, write `tailnet.json`: `{"host": "your-mac.your-tailnet.ts.net", "port": 8769, "ports": [8444], "login": "you@example.com"}`.
3. Run `tailscale serve --bg --https=8444 http://127.0.0.1:8769`, run the install command again, and open `https://your-mac.your-tailnet.ts.net:8444`.

Never put it behind Tailscale Funnel: that is the public internet. Only the login in `tailnet.json` can chat or operate, only from this page itself, and the app never reads or stores your OpenClaw key; it uses the `openclaw` command. Each chat is an OpenClaw session of its own.

**While it works**, a message steers it (OpenClaw's `steer` queue mode). OpenClaw keeps the effort of a turn that has begun, so for a new effort the app lets the running step end, stops the turn and carries on with the new one. If other jobs are waiting, they may go first.

**Files** arrive in pieces and lie in `state/files/<chat>/in`; what your assistant copies into `out` appears under its answer. The app tells it that folder with each question. 20 GB of the disk always stay free. Set `"files": "/another/folder"` inside `chat` to keep them elsewhere (a background service may need permission for an external drive).

**Calls** are optional. `"voice": {"url": "http://127.0.0.1:8771/ws"}` names a voice server on your Mac; the app only passes the call through. It is a WebSocket: the phone sends 16 kHz 16-bit mono audio plus `{"type":"barge_in"}` and `{"type":"playback_done"}`; the server sends 24 kHz audio plus `status` (`state`: listening, transcribing, thinking, speaking), `transcript` and `reply_chunk` (`text`), `clear_audio` and `hangup`. After the phone's `{"type":"app"}` the server may send `{"type":"task","text":"…"}`: the app puts it into the chat and answers `{"type":"task_done","text":"…"}` when it is finished. `"brain": ["~/My Vault"]` draws that Obsidian vault: titles and links only, never a folder called `private`.

It installs a LaunchAgent bound to your LAN interface with a generated bearer key (and optional Tailnet listener), shares the menu bar's live model sample without extra polling, and can show a **Learning & Hygiene** card (24h clean-run rate, benchmark score, and cleanup receipts): pass your assistant's root folder (the one holding `logs/run_metrics.jsonl`) as the fifth argument, after the interface and port: `bash mobile/install.sh CRON_DB SESSION_DB en0 8768 /path/to/assistant`.

The mobile **Power** card updates every second while you view the dashboard, including with the Mac panel closed. To update the companion after a release, rerun the install command with your existing arguments.

**Horizon** shows long tasks: [how to fill it](https://github.com/mertegemencaliskan/jarvis-switch/blob/main/docs/DETAILS.md#jarvis-app).

Not affiliated with OpenClaw or Tailscale. [MIT licensed](../LICENSE).
