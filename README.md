# Smart-Clock
- Used to manage time, alarm, temperature and humidity notifications 
- Esp8266 nodeMCU communicates with led matrix, sensor through Google Assistant. 
- Number of members: 4
- Sources: https://drive.google.com/drive/folders/1kne_SFLUgUvdT48on_-Q_mtkNV3uHnI_?usp=sharing 
- Video Demo: https://www.youtube.com/watch?v=2NACtdJJBYk

## Setup

1. Copy `secrets.example.h` to `secrets.h`.
2. Fill in your [Adafruit IO](https://io.adafruit.com) username and key. Git ignores `secrets.h`, so it is never committed.
3. Open `SmartClock.ino` in the Arduino IDE, install the libraries listed at the top of the file, and upload to the NodeMCU.
4. If the clock has no saved Wi-Fi, it opens its own hotspot. Connect to `SmartClock` (password `SmartClock`), open the IP address shown in the serial monitor, and enter your home Wi-Fi details.
