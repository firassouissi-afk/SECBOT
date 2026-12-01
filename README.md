# SECBOT

**Local-first activity logging for AI agents.**

SECBOT gives you a searchable timeline of LLM, tool, file, and network events explicitly submitted by your local agent integrations. Events are stored on your device in a JSONL file.

## Download

Download the latest Windows app from the [SECBOT Releases page](https://github.com/firassouissi-afk/SECBOT/releases/latest). The release contains `secbot.exe`; Python is not required.

## Start SECBOT

1. Download `secbot.exe` from the latest release.
2. Open it. SECBOT starts its local collector and opens the dashboard in your default browser.
3. If the browser does not open automatically, visit [http://127.0.0.1:8765](http://127.0.0.1:8765).
4. Keep the SECBOT console window open while you use the dashboard. Press `Ctrl+C` in that window to stop the collector.

The collector listens only on `127.0.0.1`. It is not a hosted web service and is not exposed to your network.

## Dashboard

- View the latest 1,000 locally stored events; the dashboard refreshes every five seconds.
- Search event summaries, agents, run IDs, and event attributes.
- Filter by LLM, tool, file, or network activity.
- Expand an event to inspect its full JSON record.
- Add events manually or export the loaded events as JSONL.

## Connect an agent

An agent integration can submit a JSON event to `http://127.0.0.1:8765/api/events`:

```json
{
  "agent": "research-helper",
  "type": "tool.call",
  "summary": "Invoked search_docs",
  "status": "success",
  "run_id": "run-42",
  "parent_event_id": "previous-event-id",
  "attributes": {
    "tool": "search_docs",
    "duration_ms": 84
  }
}
```

The collector assigns an event ID and UTC timestamp. Supported statuses are `started`, `success`, `error`, `blocked`, and `cancelled`. Event types include `llm.request`, `llm.response`, `tool.call`, `tool.result`, `file.read`, `file.write`, and `network.request`.

API endpoints:

- `GET /api/health` — collector status
- `GET /api/events?limit=1000` — recent events (up to 1,000)
- `POST /api/events` — append one event

## Local data and privacy

Events are appended to `%LOCALAPPDATA%\SECBOT\events.jsonl` on Windows. The log stays on your device unless you choose to share it.

SECBOT records only events an integration explicitly submits. It does not discover or inspect other processes, capture prompts automatically, or proxy model traffic. A local agent may still send requests to a hosted LLM. Avoid submitting credentials, private file contents, raw prompts, or unredacted tool arguments unless you deliberately want them in your log.

## Publisher

SECBOT is by **Souissi Technologie Development Group**.
