# IoT Cashless Payment System

A cashless payment system that connects an **ESP32 payment terminal** to a **web wallet**. Pressing the button on the device sends a payment request over **MQTT**. The user confirms it in the browser with their **PIN**, the balance is deducted, and the device lights an LED to show whether the payment **succeeded**, **failed** or was declined for **insufficient balance**.

> Solo project, built for the Internet of Things course midterm (Institut Teknologi Bandung, 2024).

## How it works

```
 ESP32 (button + 3 LEDs)
      │  publish "transaksi/saldo"          ▲  subscribe "transaksi/status"
      ▼                                     │  (berhasil / gagal / kurang)
 MQTT broker (Mosquitto)
      │                                     ▲
      ▼                                     │
 Node.js backend ── WebSocket ──► React dashboard
   │  JWT auth, PIN check, balance        (user enters PIN to approve)
   ▼
 Firebase (users, balances, transactions)
```

1. Pressing the ESP32 button publishes a payment request to the MQTT broker.
2. The backend forwards it in real time to the user's dashboard over a WebSocket.
3. The user enters their PIN. The backend verifies it and deducts the balance.
4. The result is published back over MQTT, and the ESP32 lights the matching LED.

## Features

- **Hardware:** ESP32 firmware (Arduino) with a push button and LEDs for status, using Wi-Fi and MQTT.
- **Backend:** Express REST API (sign up, log in, create/check PIN, top up, pay, transaction history), JWT authentication, MQTT ↔ WebSocket bridge.
- **Frontend:** React (Vite) + Tailwind dashboard with live payment prompts, PIN entry, balance and transaction history.

## My contributions

I built everything in this repository: the ESP32 firmware, the backend and the web frontend.

## Running locally

Requirements: Node.js with Yarn, the [Mosquitto](https://mosquitto.org/) MQTT broker, and the Arduino IDE with the ESP32 board package.

1. Start an MQTT broker (e.g. `mosquitto`).
2. In `uts.ino`, fill in your Wi-Fi name and password and the broker address, then flash it to the ESP32.
3. Copy `backend/.env.example` and `frontend/.env.example` to `.env` and fill in your own values.
4. In two terminals, run this in `backend/` and in `frontend/`:

```bash
yarn install
yarn dev
```

The app runs at http://localhost:5173.

## Author

| Name | Student ID |
| --- | --- |
| Angelica Winasta Sinisuka | 13520097 |
