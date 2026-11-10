# DAS - Data-Automated Speculation 

## About the project: 
With this project we're looking to find out how information taken from IoTs can enrich the prediction of things that we could use to trade. 

## What it does: 
This is the information about what we do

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

