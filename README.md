# Cheap Yellow Display Test Code

Small Arduino test sketches for the ESP32-2432S028R "Cheap Yellow Display" (CYD): a 320×240 ILI9341 TFT with an SD card slot and touch. Each sketch tests one thing: drawing JPEGs from the SD card, or sending data between boards over ESP-NOW. More developed CYD work lives in [DAEMON-PANDAEMONIUM](https://github.com/habatrail/DAEMON-PANDAEMONIUM).

The files have no extension. To open one in the Arduino IDE, put it in a folder with the same name and add `.ino`, for example `Receiver_Test/Receiver_Test.ino`.

## Sketches

| Sketch | Runs on | What it does |
|---|---|---|
| `Sender_test` | Any ESP32 | Sends an increasing counter over ESP-NOW once a second to a receiver's MAC address |
| `Receiver_Test` | CYD | Shows "Waiting for Sender...", then draws each received counter in large yellow digits |
| `BMP_From_SD_test` | CYD | Reads `/1.jpg` from the SD card into RAM, then decodes it to the screen, printing read and draw times over serial. (Despite the name, it handles JPEGs, not BMPs.) |
| `Game Terminal Test` | CYD | A "game terminal". It receives `{cardID, hp, atk}` over ESP-NOW, draws `/<cardID>.jpg` from the SD card, and overlays an HP / ATK bar along the bottom |

## Libraries

- **TFT_eSPI**, set up for the CYD (`User_Setup.h` with ILI9341 and the CYD pins). DAEMON-PANDAEMONIUM has a working config in `config/TFT_eSPI_User_Setup.h`.
- **TJpg_Decoder** (for the two JPEG sketches)
- `SD`, `SPI`, `WiFi` and `esp_now` come with the ESP32 Arduino core.

## CYD pins used

| Pin | Use |
|---|---|
| 21 | Backlight |
| 5 | SD card CS |
| 15 | TFT CS |
| 33 | Touch controller CS. `BMP_From_SD_test` holds it HIGH so the touch chip doesn't talk over the SD card. |

## Trying ESP-NOW

1. Flash `Receiver_Test` (or `Game Terminal Test`) to the CYD and note its MAC address. One way to get it is to print `WiFi.macAddress()` over serial.
2. Put that address in `broadcastAddress[]` at the top of `Sender_test`. It's currently hard-coded to `EC:E3:34:1A:F6:14`.
3. Flash `Sender_test` to a second ESP32. The counter should start ticking on the CYD.

`Sender_test` sends a `{count}` struct, so it only matches `Receiver_Test`. To drive `Game Terminal Test`, a sender has to send the `{cardID, hp, atk}` struct, and the SD card needs matching JPEGs (`/1.jpg`, `/2.jpg`, ...) no bigger than 320×240.
