# Real-Time Crypto Price Tracking with Microsoft Fabric

![Microsoft Fabric, Python, Binance.US API, Eventstream, Eventhouse, KQL](assets/stack.svg)

This project tracks cryptocurrency prices from the **Binance.US ticker API** through to a **Microsoft Fabric Real-Time Dashboard**. The dashboard shows prices across trading pairs and lets users isolate a single pair to follow its movement over time.

Each batch covers hundreds of trading pairs. Fabric Eventstream converts the incoming JSON into typed records, and Eventhouse keeps the price history available for analysis between runs.

## Highlights

| Feature | What it captures |
| --- | --- |
| 📡 **Market snapshots** | One price observation per trading pair per poll, with a shared timestamp across the batch. |
| 🌊 **Stream processing** | Typed prices and timestamps ready for numeric comparisons and time-series charts. |
| 🔎 **KQL analytics** | A watchlist of USDT pairs and a separate ranking of distinct price levels. |
| 📈 **Live monitoring** | A table of individual observations alongside a line chart with selectable trading pairs. |

## Architecture

![Binance.US ticker snapshots flow through a Python notebook and Fabric Eventstream into Eventhouse. A KQL database serves the dashboard and queryset. Dashed paths show optional Power Automate, Reflex, and Power BI integrations.](assets/architecture.svg)

## 📡 From API snapshots to events

[View the Jupyter notebook](notebooks/Real-Time-Crypto-Stream.ipynb)

The Python notebook polls [Binance.US ticker prices](https://api.binance.us/api/v3/ticker/price) using `requests`. Each response contains trading symbols and their latest prices. The notebook adds a collection timestamp, serializes each record as JSON, and publishes the messages together using the Azure Service Bus Python SDK. It waits two seconds after each cycle before polling again.

Each event represents a **price observation**. If the price of `ETHUSDT` stays unchanged across consecutive polls, both observations remain in the history. A flat line can therefore represent several successful polls.

## 🌊 Inside Fabric Eventstream

The `Binance_ES` eventstream handles the conversion from incoming JSON to structured records before they reach the database.

| Component | Role in the pipeline |
| --- | --- |
| **CustomEndpoint-Source** | Receives the messages published by the Python notebook. |
| **Binance_ES-stream** | Carries the incoming ticker events to the transformation step. |
| **ManageFields** | Keeps `symbol` as text, converts `price` from a string to a number, and parses `datetime` as a timestamp. |
| **KQL_DB** | Routes the transformed events to the KQL database in Eventhouse. |

## 🗄️ Eventhouse and the KQL database

The `Crypto_EH` Eventhouse hosts the KQL database of the same name. The captured dataset contains hundreds of thousands of observations in the `Test` table. Each row records both collection time and ingestion time.

| Fields | Meaning |
| --- | --- |
| `symbol`, `price` | The trading pair and its latest price in the pair’s quote currency. |
| `datetime` | When the notebook collected the batch. |
| `date`, `time` | Separate calendar date and clock time for filtering and display. |
| `IngestionTime` | When Fabric ingested the record into the destination table. |

The **Eventhouse overview** compares the original and compressed storage sizes. The **table activity view** shows incoming row counts by time interval, making gaps in ingestion visible separately from periods of stable prices.

## 🔎 KQL analysis

The **watchlist query** in `Crypto_EH_queryset` narrows the full feed to five pairs that share USDT as their quote currency.

```kusto
Test
| where symbol in ("BTCUSDT", "ETHUSDT", "XRPUSDT", "BCHUSDT", "LTCUSDT")
| project symbol, price, ['datetime'], ['date'], ['time']
```

A separate **dense ranking query** sorts observations by price and selects the five highest distinct price levels. Tied observations share a rank, so the result can include several timestamps for the same price.

## 📊 Real-Time Dashboard

The dashboard combines individual price observations and trends in a single view.

- **Price table** — Displays the symbol, price, collection timestamp, date, and time. Rows sharing a timestamp belong to the same snapshot.
- **Time-series chart** — Plots price over time with a line for each selected pair. Selecting `ETHUSDT` in the legend isolates Ether’s price movements from the wider price range of the other pairs.
- **Time range** — Narrows the dashboard to a period of interest. The table provides the individual values behind changes visible in the chart.
