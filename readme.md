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

## Data Sources

### Open-Meteo

| Setting | Proposed choice |
| --- | --- |
| Data | Temperature, cloud cover and solar radiation forecasts |
| Location | Berlin for testing; actual panel location to be confirmed |
| Resolution | Hourly |
| Period | Current day for the first experiment |
| Format | JSON |

### SMARD

| Setting | Proposed choice |
| --- | --- |
| Data | Day-ahead wholesale electricity prices |
| Market area | Germany–Luxembourg |
| Unit | €/MWh |
| Resolution | 15-minute intervals, to be verified through the API |
| Period | Dates selected for the experiment |
| Format | JSON |

### Solar Equipment

| Setting | Proposed choice |
| --- | --- |
| Data | Measured electrical power, measurement time and equipment ID |
| Location | Actual panel location, to be confirmed |
| Unit | Watts (W) for electrical power |
| Delivery | MQTT messages received by the Listener |
| Frequency | Depends on the publishing equipment; to be confirmed |
| Format | JSON proposed; actual message format to be confirmed |

The Fetcher adds the source and retrieval time to each API response.
The Listener adds the reception time to each solar message.
Original timestamps and units are also preserved if they are provided by the source.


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


## PART 6 - Price Forecast

Guesses the electricity price for each 15-minute slot and decides whether to buy, sell or wait.

![Part 6 diagram](assets/DAS-part6-dia.png)

| Component | Description |
| --- | --- |
| **Timer** | Starts training once a month and forecasting every 15 minutes. |
| **Clean data** | Prices, weather and solar panel readings from Part 5. |
| **Training program** | Learns rules from past data, e.g. "darker panels than forecast means higher prices". Version A uses public data only; version B adds our panels. |
| **Rules file** | Stores the rules. Only rules approved by Part 7 are used. |
| **Forecast program** | Guesses the price and decides. Only trades if the expected profit beats the costs. |
| **Trade proposals** | Each decision: buy or sell, amount, price limit, expiry, and which rules made it. |
| **Worker (Part 8)** | Places the trades. |

**Reliability:** a missed trade costs nothing, a bad trade costs money. So if data is missing or anything fails, nothing is traded. Target: 99.9%, the most the single server in Part 8 allows. Training can run a few days late. Every forecast and error is logged; passwords and keys never are.

**Language:** Python (pandas, scikit-learn, LightGBM): the standard for data work, and Part 8 uses it too. Rust is faster, but speed doesn't matter when we decide every 15 minutes.

**Tests:** no trade on missing data; only approved rules are used; expired proposals are never sent.


## PART 7 - Testing and Checking

Decides which rules may trade, then checks them every day.

![Part 7 diagram](assets/DAS-part7-dia.png)

| Component | Description |
| --- | --- |
| **Timer** | Starts testing after each training, and the daily check every day. |
| **Clean data** | Past data from Part 5. |
| **Rules file** | New rules from Part 6. |
| **Testing program** | Replays past months with the new rules, which never see the prices they're guessing. Approves them only if they beat version A, profit after costs and stay within the daily loss limit. |
| **Test results** | Every score and daily check. |
| **Daily check program** | Compares real results with test results. If they're clearly worse, it pauses trading. |
| **Real trades (Part 8)** | The trades actually made. |
| **Worker (Part 8)** | Pauses trading when asked. |

**Reliability:** if the daily check hasn't run for 24 hours, trading pauses. Testing can run a few days late; the current rules keep trading meanwhile. Every test, check and pause is logged.

**Language:** Python, reusing Part 6's code, so we test exactly what trades.

**Tests:** rules that fail can't trade; a test using future data fails; bad results or a missed check pause trading.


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

## Limits and safety

**Limits**
- A few solar panels can't show the weather for all of Germany, so our signal may be weak.
- We start with only weeks of panel data, so early results are uncertain.
- Professional traders already use satellite forecasts, so our advantage may be small or zero.
- What worked in the past can stop working, which is why we check every day (Part 7).
- Everything runs on one server. If it fails, trading stops (Part 8).

**Safety**
- Real money is at risk. A daily loss limit, a stop-loss at the broker and a pause button keep losses small (Part 8).
- We never trade on missing, late or unapproved data (Parts 6 and 7).
- Panel readings can show when people are home, so we store power readings only, with no owner details.
- Passwords and broker keys stay on the server and are never logged.
- Trading energy is regulated. Before trading real money, we would need legal advice.

---

<sub>**Credits:** Pasca1, T0ny, Const1, Nanda. Mentored by Kit and Adam.</sub>

<sub>**Owners**</sub><br>
<sub>Parts 1 and 2: Tony, data collector (listener, fetchers, API access)</sub><br>
<sub>Parts 3 to 5: Pascal, data engineer (database, cleaner, features)</sub><br>
<sub>Parts 6 and 7: Nanda, modeller (models A and B, backtest)</sub><br>
<sub>Part 8: Constantin, application layer (Docker, scheduler, tests)</sub>
