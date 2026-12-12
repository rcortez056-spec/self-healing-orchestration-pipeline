# Self-Healing Orchestration Pipeline (Simulation)

A browser simulation of a six-stage incident pipeline in which a failed step is diagnosed, repaired and retried. Open `self_healing_orchestration_live_demo.html` in any browser. It is one static page with scripted steps.

## What the demo shows
A raw incident log comes in, is diagnosed, and the pipeline tries to create a Jira ticket. The scripted Jira call fails with a schema error (`422`, a custom field no longer exists). The pipeline marks the anomaly, "patches" the payload by removing the old field and adding a new one, retries, and succeeds. Every step is written to an on-screen audit trail.

The six stages: Ingest, Diagnose, Ticket (primary execution), Anomaly detection, Root cause and healing, Re-execute.

## Honest limits
- **Everything is scripted.** The incident, the Jira error, the "patched" payload and the 94% confidence figure are fixed text in the page.
- **No Jira API is called and no AI model is used.** The healing step is a scripted message, not an analysis.
- **Timings are not measurements.** The "heal time" and the average shown are random numbers generated for the display.
- **The counters and audit trail live in the page** and reset when you reload it.
- **No tests or CI**, because there is no logic outside this one HTML page.

## Planned (not built)
- A real schema-diff step that compares an API's error response to the payload.
- A bounded retry with a stored audit log.
- A real model call for the repair step, with its output checked before a retry.

## Built by
Ramon Cortez, AI Architect. [linkedin.com/in/ramon-cortez-a227a2112](https://linkedin.com/in/ramon-cortez-a227a2112)

## License
MIT
