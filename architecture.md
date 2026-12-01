# DAS architecture

DAS tests whether live solar-panel readings improve 15-minute electricity-price forecasts. Model A uses public data. Model B adds the panel readings. The forecast can produce a trade proposal. The application worker decides whether it can submit the order under the configured rules.

## Data and application flow

| Component | What it does |
| --- | --- |
| Ingestion | Solar equipment sends readings over MQTT. A listener stores the readings and their reception times. Fetchers pull weather and wholesale price data and record when they retrieved it. Open-Meteo is the weather source in the design. SMARD is a candidate for prices. |
| PostgreSQL + TimescaleDB | The shared data store. `raw` preserves incoming records, `clean` holds panel metadata and 15-minute slots, and `results` holds model inputs, predictions and run records. The application also stores settings, proposals, orders and events in PostgreSQL. Timestamps use UTC. |
| Data preparation | A scheduled Python job runs after ingestion. It aligns readings, weather and prices into slots, flags bad or missing readings and builds the inputs for the forecast. |
| Forecast and checks | Python trains monthly and forecasts every 15 minutes. Backtests decide which rules can be used. A daily check compares results with expectations and can pause trading. Trading also pauses when the check has failed to run for 24 hours. |
| Web UI and FastAPI | Users sign in, see results, link an account and manage limits and trading status. Caddy provides HTTPS. FastAPI checks permissions and keeps broker credentials on the server. |
| Worker and trading platform | Stored proposals trigger the worker. Its trading adapter communicates with the linked platform and tracks orders and fills independently of the browser. The platform can hold orders and broker-managed stop-loss protection where supported. |

## Deployment and recovery

The design uses Docker Compose on one Linux server. The listener, database, web services and execution worker keep running while the pipeline, forecast and training jobs run on a schedule. One host keeps deployment simple and means a host outage can take down the whole stack.

The monthly availability target is 99.9% for the web UI and control API, measured with an external check. The worker blocks new entries when the required inputs, order state or safety checks cannot be verified. After restart, it checks broker state and requires an explicit resume. GitHub Actions is planned to run `pytest` with a simulated broker.

## To confirm with the team

- Where do rule approvals, proposals and pause status live? The design uses the database as a shared store and also shows a rules file and a control link between FastAPI and the worker. We need to agree who writes each state and who reads it.
- For the course pilot, our operating proposal is one EU Linux VM with a simulated broker. Confirm the host and who owns backups, recovery and uptime checks.

[DAS README and diagrams](https://github.com/psystems-cmd/das/blob/main/readme.md)
