# Real-Time Ride Booking Analytics Platform

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Azure Event Hubs](https://img.shields.io/badge/Azure-Event_Hubs-0078D4)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Status](https://img.shields.io/badge/Status-Portfolio_Prototype-blue)

A data engineering portfolio project that simulates ride booking events and publishes them to Azure Event Hubs for downstream streaming analytics. All generated ride records are synthetic.

## Architecture

```mermaid
flowchart LR
 A[Python / Faker] --> B[JSON ride event]
 B --> C[Azure Event Hubs]
 C -. planned downstream .-> D[Databricks Structured Streaming]
 E[Lookup data] -. ADF / Data Lake .-> D
 D -.-> F[Bronze]
 F -.-> G[Silver]
 G -.-> H[Gold]
 H -.-> I[Analytics]
```

Solid arrows represent the producer code available in this repository. Dashed arrows represent the broader cloud pipeline design; downstream deployment artifacts and notebooks are not included in the current repository.

## Implemented components

- Synthetic ride generation with UUIDs, timestamps, fares, distances and lookup identifiers.
- JSON serialization and Event Hubs producer using the Azure Python SDK.
- FastAPI booking interface scaffold.
- Environment-based configuration for cloud credentials.

## Data model

The event grain is one simulated ride confirmation. Lookup identifiers cover vehicle type, vehicle make, payment method, ride status, city and cancellation reason. Measures include distance, duration, base fare, surge multiplier, tips and total fare.

## Repository structure

| File | Purpose |
| --- | --- |
| `data.py` | Synthetic ride generator and lookup mappings |
| `connection.py` | Azure Event Hubs publishing |
| `api.py` | FastAPI booking interface scaffold |
| `files_array.json` | File configuration |
| `requirements.txt` | Python dependencies |
| `pyproject.toml` | Project and dependency configuration |
| `architecture.png`, `Uber_Project.svg` | Architecture reference assets |

## Getting started

Prerequisites: Python 3.12+, an Azure subscription and an Event Hubs namespace with a hub and send permission.

```bash
git clone https://github.com/Yashgarg00/Real-Time-Ride-Booking-Analytics-Platform.git
cd Real-Time-Ride-Booking-Analytics-Platform
python -m venv .venv
# Activate the virtual environment for your operating system.
python -m pip install -r requirements.txt
```

Create a local `.env` file:

```dotenv
CONNECTION_STRING=<your-event-hubs-connection-string>
EVENT_HUBNAME=<your-event-hub-name>
```

Never commit credentials. Generate and publish a single synthetic ride:

```bash
python connection.py
```

Verify that the producer reports success and check incoming messages in Azure Event Hubs. The API scaffold requires the missing HTML templates before its browser routes can run successfully.

## Streaming design and validation

The proposed downstream pipeline uses Azure Data Factory for lookup ingestion and Databricks Structured Streaming for event processing and enrichment. Bronze retains raw events, Silver cleans and validates records, and Gold supports metrics such as ride counts, cancellation rates and fare aggregates.

Recommended validation includes schema checks, unique ride identifiers, valid lookup keys, nonnegative fares, ordered timestamps, and consistency between ride status and cancellation reason. The current generator selects status and cancellation reason independently, so that consistency check is especially important.

## Next steps

- Add versioned Databricks notebooks and ADF pipeline exports.
- Implement and test checkpointing, event-time watermarks and deduplication.
- Add automated validation and reproducible sample outputs.
- Complete the API templates and document deployment.

This is an independent educational project, not an official Uber system. The existing architecture reference was linked in the original README to [anshlambagit/Uber_Data_Engineer_Project](https://github.com/anshlambagit/Uber_Data_Engineer_Project).
