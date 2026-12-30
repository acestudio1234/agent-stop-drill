# Verify that an AI agent run actually stopped

<!-- adc-guide-date=2026-12-30 -->

An alert acknowledgment tells you someone saw the alert. It does not tell you the worker exited. Ace Data Cloud’s reporting describes an incident in which an automatic stop failed and a human acknowledged the alert well before termination. This tutorial turns that distinction into a local on-call drill.

## Scenario and prerequisites

A background agent runs a harmless job. If a high-severity alert fires, a controller should block new work and request cancellation. If no supervisor confirms termination by the deadline, the on-call operator should intervene. The drill uses Python 3.9+ and a terminal, with synthetic events, no network access, and no API keys.

## Run the drill

Save the code as `stop_drill.py` and run `python stop_drill.py`. Event times are synthetic. The 30-second deadline is a demo choice, not a production recommendation.

```python
RUN = "demo-01"
STOP_DEADLINE = 30


def verdict(events, now):
    seen = sorted((t, name) for run, t, name in events if run == RUN and t <= now)
    alert_at = next((t for t, name in seen if name == "alert"), None)
    if alert_at is None:
        return "NO_ALERT"
    stop_at = next((t for t, name in seen
                    if name == "worker_stopped" and t >= alert_at), None)
    deadline = alert_at + STOP_DEADLINE
    if stop_at is not None:
        return "STOP_VERIFIED" if stop_at < deadline else "STOP_VERIFIED_LATE"
    return "ESCALATE_STOP_UNVERIFIED" if now >= deadline else "STOP_UNVERIFIED"


auto = [(RUN, 0, "alert"), (RUN, 2, "stop_requested"), (RUN, 5, "ack")]
wrong_run = auto + [("demo-00", 8, "worker_stopped")]
recovered = auto + [(RUN, 37, "worker_stopped")]
for label, events, now, expected in [
    ("ack only", auto, 10, "STOP_UNVERIFIED"),
    ("on time", auto + [(RUN, 8, "worker_stopped")], 10, "STOP_VERIFIED"),
    ("wrong run", wrong_run, 30, "ESCALATE_STOP_UNVERIFIED"),
    ("manual recovery", recovered, 40, "STOP_VERIFIED_LATE"),
]:
    result = verdict(events, now)
    assert result == expected, (label, result, expected)
    print(f"{label}: {result}")
```

Expected output:

```text
ack only: STOP_UNVERIFIED
on time: STOP_VERIFIED
wrong run: ESCALATE_STOP_UNVERIFIED
manual recovery: STOP_VERIFIED_LATE
```

## Repeat in staging

1. Start a disposable worker with a harmless job. Inject a synthetic alert and record its run and attempt IDs.
2. Check that the controller blocks new work and requests cancellation. Have the supervisor independently confirm the worker exited; do not accept a confirmation from the agent itself. Check any child processes and queued work before closing the incident.
3. Repeat with cancellation deliberately unavailable in staging. Verify that the timeout pages a named operator and that they can isolate or terminate the worker through an independent control path. Keep the incident open until termination is confirmed.
4. Report time to acknowledgment and time to verified stop separately. Prevent scheduler retries while the run is on hold. Require explicit, authenticated approval bound to the run and action before resuming.

## Common failures

- **Cancellation returns success, but the job is still running.** Treat the response as receipt of the request, not proof of termination.
- **A stale event claims the worker stopped.** Match both run and attempt IDs; do not let a previous attempt close the incident.
- **No stop event arrives.** Keep new work blocked and escalate. Inspect the supervisor directly to distinguish missing telemetry from an active worker.
- **An automated message says “proceed.”** Free text is not restart approval. Keep authorization in controller state and record who approved the restart.

## Source

- Ace Data Cloud: [OpenAI Safety Reporting: Who Can Stop a Run?](https://platform.acedata.cloud/blog/openai-safety-robinson-who-stops-the-run?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=agent_stop_drill_readme_source_blog)

The drill is an independent example, not a reconstruction of the reported incident or proof that a production control works.
