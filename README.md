
# Polymarket Wallet Tracker

A Python-based Telegram bot that monitors Polymarket wallets and sends real-time notifications whenever a tracked wallet buys or sells shares in a prediction market.

I originally built this project in 2025, approximately a year before publishing this version of the repository. It was one of my earlier projects exploring WebSocket connections, multithreading, asynchronous programming and automated notifications.

## Features

- Real-time wallet monitoring through Polymarket's WebSocket API.
- Automated Telegram notifications for buy and sell activity.
- Support for monitoring multiple wallets simultaneously.
- Custom names for tracked wallets.
- Duplicate transaction filtering.
- Automatic WebSocket reconnection.
- Persistent wallet storage across application restarts.
- Message delivery with automatic retries.
- Webhook-based Telegram integration.

## How It Works

The application connects to Polymarket's real-time data stream through a WebSocket connection and subscribes to trading activity.

Each tracked wallet runs its own monitoring thread. Incoming trade events are filtered by wallet address, and previously detected transactions are excluded to prevent duplicate notifications.

When a matching trade is detected, its information is formatted and placed into a thread-safe message queue. An asynchronous background task processes the queue every two seconds and delivers notifications through Telegram.

Each notification includes:

- Buy or sell action
- Market name
- Selected outcome
- Number of shares traded
- Execution price
- Total transaction value
- Wallet address or custom name
- Direct market link
- PolygonScan transaction link

The bot also sends periodic heartbeat messages to maintain its WebSocket connections and attempts to reconnect automatically when a connection closes.

## Architecture

```text
Polymarket WebSocket API
          |
          v
Wallet Monitoring Threads
          |
          v
Wallet Filtering & Deduplication
          |
          v
Thread-Safe Message Queue
          |
          v
Asynchronous Message Processor
          |
          v
Telegram Notifications
```

## Tech Stack

- Python 3.11
- Asyncio
- Threading
- WebSockets
- Telegram Bot API
- HTTPX
- JSON
- Railway

## Telegram Commands

| Command | Description |
|---|---|
| `/start` | Start the bot |
| `/add <wallet> [name]` | Add a wallet with an optional name |
| `/remove <wallet>` | Stop monitoring a wallet |
| `/list` | Display tracked wallets |
| `/status` | Display monitoring status |
| `/help` | Display available commands |

## Project Structure

```text
Polymarket-Tracker/
├── main.py
├── polymarket_tracker.py
├── config.json
├── requirements.txt
├── Procfile
├── runtime.txt
└── README.md
```

- `main.py` — Handles Telegram commands, message formatting, queue processing and application startup.
- `polymarket_tracker.py` — Manages WebSocket connections, wallet filtering, transaction deduplication and reconnection.
- `config.json` — Stores tracked wallets, custom names and Telegram chat IDs.
- `requirements.txt` — Contains the application's Python dependencies.
- `Procfile` — Defines the application startup command.
- `runtime.txt` — Specifies the Python runtime.

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
pip install "python-telegram-bot[job-queue,webhooks]==20.7"
```

Configure the Telegram bot token in `main.py`. For security, load it from an environment variable rather than hardcoding it.

Set the following environment variables:

```env
TELEGRAM_BOT_TOKEN=your_bot_token
RAILWAY_PUBLIC_DOMAIN=your_railway_domain
```

Update the token assignment in `main.py`:

```python
TELEGRAM_BOT_TOKEN = os.environ["TELEGRAM_BOT_TOKEN"]
```

Create a valid `config.json` file:

```json
{
  "wallets": [],
  "chat_ids": [],
  "wallet_names": {}
}
```

Start the application:

```bash
python main.py
```

## Deployment

The application was designed for deployment on Railway using Telegram webhooks instead of long polling.

A persistent storage volume mounted at `/data` allows tracked wallets and configurations to survive application restarts.

## Limitations

- The application uses a shared wallet watchlist rather than isolated user accounts.
- Each tracked wallet creates a separate WebSocket connection.
- Transaction deduplication is stored in memory.
- The bot provides trade notifications but does not automatically execute trades.
- Compatibility with the current Polymarket API has not been verified.

## Project Background

This project represents an earlier stage of my Python development journey. Building it helped me gain practical experience with real-time data streams, concurrent programming, external API integration and cloud deployment.

It remains part of my portfolio as a demonstration of my progression as a backend developer.

## Author

Developed by Iro (Bigtime001).
