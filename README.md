# ESP32-CAM Wi-Fi Webcam

Use an AI Thinker ESP32-CAM as a PC webcam over Wi-Fi, for example in Zoom or Google Meet, through OBS Virtual Camera. Built as a zero-budget alternative when no USB webcam is available.

## How it works
- The ESP32-CAM joins your home Wi-Fi and serves an MJPEG stream.
- OBS Studio reads the stream as a Media Source, and OBS Virtual Camera exposes it to Zoom/Meet as a normal camera.

## Setup
1. Put your Wi-Fi name and password in `WIFI_NAME` / `WIFI_PASS` in the sketch.
2. Upload to the ESP32-CAM, remove the GPIO0-to-GND wire, and press RESET.
3. Open Serial Monitor at 115200 baud to get the board's IP address.
4. Test `http://<IP>/` in a browser, then close that tab (the sketch serves one stream client at a time).
5. In OBS, add a Media Source with input `http://<IP>/stream`, then start Virtual Camera and select it in Zoom/Meet.

## Notes
- VGA resolution is used to keep power draw manageable when the board is powered through an FTDI adapter; a proper 5V supply is more stable.
- Expect some latency compared with a USB webcam; this is a practical fallback, not a replacement.

## Status
Prototype sketch; end-to-end testing in Zoom is in progress.

## 3D Simulation
An interactive 3D simulation of this prototype is in [`simulation/index.html`](simulation/index.html). Download the repository and open that file in any browser — no internet or installation needed. Drag to rotate the 3D view. It simulates the project logic only and is not connected to real hardware.
