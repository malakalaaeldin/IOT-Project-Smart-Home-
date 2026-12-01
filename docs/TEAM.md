# Team responsibilities — Calm Hills Smart Home

Each member owns **one hardware module, its part of the Flutter app, and one bonus feature**. Mohamed also owns **Firebase**.

| Member | Hardware | Flutter (required) | Bonus |
|--------|----------|--------------------|-------|
| **Mohamed Elbassat** | Smart garage (ultrasonic + servo), ESP32 Wi-Fi/Firebase connection | Login, data service, garage card, automation thresholds — **plus Firebase** | Push notifications (FCM) |
| **Rokayya Aly** | Clothes line (rain sensor + servo) | Dashboard (live readings, online/offline, alerts), clothes-line card | History + charts |
| **Malak Alaaeldin** | Street lights + entrance gate (Arduino), 3 general control lights (ESP32) | Lights card, chat assistant | Scheduling |
| **Ahmed** | Fire alarm (flame sensor + buzzer) | Fire card, loading / error / no-internet / offline states | Dark mode + admin/user roles |

---

## Mohamed Elbassat — Smart garage + Firebase

**Hardware**
- HC-SR04 ultrasonic (TRIG GPIO 5, ECHO GPIO 18) and garage servo (GPIO 19, external 5 V, shared GND).
- Auto mode: the garage opens when a car is within `garageDetectCm` (default 15 cm) and closes `garageCloseDelaySec` after it leaves. Both values are read from Firebase.
- The ESP32 core: Wi-Fi reconnect, Firebase login with its own device account, the commands stream, a heartbeat every 5 s, a non-blocking loop, Serial Monitor debugging.
- Code: Wi-Fi, Firebase and garage parts of `firmware/esp32_smart_home/esp32_smart_home.ino`; `firmware/tests/garage_test/`.

**Firebase**
- Database structure: `/smartHome/{commands, status, garage, window, lights, fire, settings, schedules, history}` and `/users/{uid}/role`.
- Email/password authentication, including a separate device account for the ESP32.
- Security rules (`database.rules.json`): only signed-in users can read or write; settings and schedules are admin-only.

**Flutter**
- `screens/login_screen.dart`, `services/auth_service.dart`
- `services/home_service.dart`: every database read and write (streams, commands, settings).
- Garage card in `screens/controls_screen.dart`; thresholds section of `screens/automation_screen.dart`.

**Bonus: push notifications (FCM)**
- `functions/index.js`: a Cloud Function sends a push to the "alerts" topic when fire is detected or rain starts.
- `services/notification_service.dart`: the app subscribes to the topic, shows pushes, and shows local alerts while it is open.

**Demo:** log in → open the garage from the app → change "garage opens within" from 15 cm to 25 cm → show the board reacting at the new distance.

---

## Rokayya Aly — Clothes line (rain)

**Hardware**
- Rain sensor plate on GPIO 4 (internal pull-up; water pulls it LOW) and clothes-line servo on GPIO 23 (open 0°, closed 90°).
- Rain closes the clothes line automatically, and the board refuses to open it while wet. With `clothesLineFollowsRain` on, it reopens when dry.
- 1.5 s debounce, so single drops don't trigger it.
- Code: rain and clothes-line parts of `esp32_smart_home.ino`; `firmware/tests/rain_test/`.

**Flutter**
- `screens/dashboard_screen.dart`: live readings via StreamBuilder (no refresh button), each module's online/offline status from the ESP32's `lastSeen`, and the alerts list.
- `widgets/status_chip.dart`, `widgets/alert_tile.dart`, `models/home_alert.dart`.
- Clothes-line card in `screens/controls_screen.dart`.

**Bonus: history + charts**
- The ESP32 saves a reading to `/smartHome/history` every 30 s (`pushHistory()` in the firmware).
- `screens/history_screen.dart`, `widgets/line_chart_card.dart`, `models/history_reading.dart`: charts of the garage distance and Wi-Fi signal, rain/fire counts, and a list of recent readings.

**Demo:** drip water on the plate → clothes line closes, Dashboard shows "It's raining" → open History.

---

## Malak Alaaeldin — Lights (street lights + general control lights)

**Hardware**
- **Street lights + entrance gate** (Arduino Uno, `firmware/street_lights_gate/`): an IR sensor at the gate turns on the 2 street lights one after the other, opens the servo gate, and shows "Welcome to Calm Hills Villa" on the I2C LCD; the gate closes after 5 s.
- **3 general control lights** on the ESP32 (GPIO 26, 27, 32), controlled from the app.
- Note for the discussion: the street-lights gate runs standalone (the Uno has no Wi-Fi). The general control lights are the part connected to Firebase and the app.

**Flutter**
- Lights card (Light 1–3) in `screens/controls_screen.dart`.
- Chat assistant: `services/assistant/` (instant offline command parser + AI for free-form requests) and `widgets/chat_panel.dart`.

**Bonus: scheduling**
- Schedules section of `screens/automation_screen.dart`, `models/schedule.dart`, e.g. "Light 1 on at 19:00".
- The ESP32 keeps time over the internet (NTP) and runs the schedule every day (`runSchedules()` in the firmware).

**Demo:** car (hand) at the gate → street lights, gate and LCD → in the chat type "turn on light 2" → show a schedule.

---

## Ahmed — Fire alarm

**Hardware**
- Flame sensor on GPIO 34 (this module gives HIGH on flame) and 2-pin buzzer on GPIO 25 (`+` to the pin, `−` to GND).
- 0.3 s confirmation against false alarms; the alarm can be silenced from the app.
- Code: fire parts of `esp32_smart_home.ino`; `firmware/tests/flame_test/`.

**Flutter**
- Fire alarm card (status + Silence button) in `screens/controls_screen.dart`.
- `widgets/state_views.dart`: loading, empty, error, no-internet banner and device-offline states.

**Bonus: dark mode + admin/user roles**
- `services/theme_service.dart`: light / dark / system, remembered on the phone.
- `screens/settings_screen.dart`, `services/user_service.dart`, `models/app_user.dart`: admins can change automation and schedules and promote other users; normal users can view and control.

**Demo:** lighter near the sensor → buzzer and red alert in the app → press Silence → switch the app to dark mode.

---

## Shared by everyone

- **Packet Tracer:** each person adds their module's IoT device and one or two automation rules (at least 3 devices and 5 rules in total).
- **Design document:** each person writes the wiring diagram and app-screenshot section for their own module.
- **Demo video:** each person records their own module's part.
