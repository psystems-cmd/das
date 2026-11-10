# DAS - Data-Automated Speculation 

## About the project: 
DAS (Data-automated speculation) uses live data from solar panels to predict electricity prices and trade on them automatically. 
With this project we're looking to find out how information taken from IoTs can enrich the prediction for the purposes of speculation.  

## What it does: 
- Collects live data from solar panels across Germany
- Predicts electricity prices every 15 minutes
- Trades automatically when it expects a profit
- Tests its predictions on past data
- Shows results on a live dashboard

## Software Architecture Diagram: 
![Software Architecture Diagram](working-process/architecture-diagram.png)

## PART 1 - Data Ingestion Architecture Diagram: 
This first diagram focuses on data recollection. There are 2 main data sources: a solar panel and open-source public weather forecasts and energy prices.
![Data_Ingestion_Architecture](to-be-reviewed/DataIngestionArchitecture.png)

| Component | Description |
| --- | --- |
| **Solar Equipment** | Publishes local solar readings to an MQTT topic. |
| **MQTT Broker** | Receives solar readings and forwards them to subscribers. |
| **Listener** | Subscribes to the MQTT topic and records each reading with its reception time. |
| **Open-Meteo API** | Provides weather forecasts for the selected location. |
| **Wholesale Electricity Price Source** | Provides market prices. SMARD is a candidate. |
| **Fetcher** | Retrieves public weather and price data and records the source and retrieval time. |
| **Raw Data Store** | Preserves raw records from the Fetcher and Listener for later processing. |


## PART 2 - Data Engineering
Data Engineering works on the shared database layout, as well as the data pipeline that tursn raw panel, market and weather data into one clean row per 15 min slot (the "Slot"). These are then turned into prediction inputs (or "features" in ML language). 

<img width="2180" height="1752" alt="image" src="https://github.com/user-attachments/assets/5308ba84-4ab1-4f19-8cf3-47b223c27373" />

| Component | Description |
| --- | --- |
| **Database** | One PostgreSQL database with the TimescaleDB extension (by TigerData) for fast time queries. The only shared place: all parts read and write here, never to each other. All times stored in UTC. |
| **Raw Data (schema `raw`)** | Exactly what arrived, never edited. `raw_readings` (panel messages), `market_raw` (prices and forecasts, every version kept with the time it was fetched), `weather_raw` (weather per panel location). Written by the listener and fetchers; the table layout is defined by Data Engineering. |
| **Clean (schema `clean`)** | Tidied data. `panels` is the ID card of each panel (address, location, size, correction factor), filled once by hand. `slots` holds one tidy row per panel per 15-minute block: average power, share of full sun, quality flags. |
| **Results (schema `results`)** | Everything calculated. `model_inputs` is the card of clues the model gets for each upcoming 15-minute block. `pipeline_runs` logs every pipeline run. `predictions` and `backtest_runs` are written by the prediction team. |
| **Transform Pipeline** | Python program that starts, runs for a few seconds and stops. Reads new raw data, processes it in memory and writes the results back. Consists of the cleaner and the builder. |
| **Cleaner** | Turns raw readings into `slots`: groups them into 15-minute blocks, flags gaps and impossible values, makes panels comparable (per size, share of full sun) and adds the market and weather data that was known at that time. |
| **Builder** | Turns `slots` into `model_inputs`: share of full sun now, trend over the last hour, surprise versus forecast, day-ahead price, official solar forecast, time of day and weekday. |
| **Cron Job** | Starts the pipeline every 15 minutes, after the fetchers have run. Never touches the database itself. |


More details on the Transformation steps: 
<img width="2205" height="1931" alt="image" src="https://github.com/user-attachments/assets/5f87b470-1e3f-4419-8c23-a6d99a0bd1f3" />



## PART 8 - Application Layer

Users log in, view results, link a trading account, set limits/stop-loss and start or pause trading.

![Application Layer](assets/das-application-layer-labels-20261110-180759-0001.png)

| Component | Description |
| --- | --- |
| **Caddy** | Provides HTTPS access. |
| **Web Interface** | Displays results and trading controls. |
| **FastAPI Backend** | Checks account permissions, saves settings and protects credentials server-side. |
| **Worker / Scheduler** | Checks limits and expiry. Its trading adapter submits/cancels orders and tracks fills. |
| **PostgreSQL Database** | Stores proposals, settings, orders and event logs. |
| **Trading Platform** | Holds the linked account and broker-managed stop-loss, which remains active during DAS outages where supported. Execution prices are not guaranteed. |

### How it runs

Docker Compose runs DAS on one Linux server. Stored proposals trigger the worker; 15 minutes is the delivery duration. Pause, invalid inputs, exceeded limits, missing stop-loss protection or database failure block new entries. Unique command IDs and broker-state checks prevent duplicate orders; restart requires explicit resume.

**Availability target:** 99.9% monthly for web UI/control API, checked externally. The server remains a single failure point.

### Planned tests

`pytest` with a simulated broker in GitHub Actions: login/account isolation, settings, safety checks, order/fill tracking and duplicate prevention. Provider integration test: stop-loss remains active after DAS disconnects.

## How to use:
This is how to use this 

## on the safety of our automations:
They are neither safe nor compliant thank you. 


Credits to Pasca1, T0ny, Const1 , Nanda 
Mentored by Kit and Adam# das


Owners:

Data collector Tony / Secondary Pascal
Listener, fetchers, API access
1, 2

Data engineer Pascal / Secondary Nanda
Database, cleaner, features
3, 4, 5

Modeller Nanda / Secondary Constantin
Models A and B, backtest, the thesis answer
6, 7

Application Layer Constantin / Secondary Tony
Docker, scheduler, tests, 
8, How it runs

