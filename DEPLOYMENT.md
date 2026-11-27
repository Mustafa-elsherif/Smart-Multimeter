# Deployment

Smart-Multimeter has three parts: the Arduino firmware (`firmware/`), a Node.js
server (`server/`), and a static web dashboard (`dashboard/`).

## 1. Flash the firmware

Open `firmware/smart_multimeter` in the Arduino IDE, set your Wi-Fi SSID and
password and the server address, then upload it to the board.

## 2. Run the server

```bash
cd server
npm install
npm start
```

The server listens on the configured `PORT` (default in `server.js`), receives
readings from the board over Wi-Fi, and serves the dashboard. Open the printed
URL in a browser to see live voltage, current and resistance with charts,
alarms and CSV export.

## Notes

The dashboard needs the running server for live data, so it is not a static
site. For a quick look without hardware, `server/data.csv` holds sample readings.
