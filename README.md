# Smart IoT Pet Feeder (Blynk Controlled)

An IoT-based **Smart Pet Feeder** built with an **ESP32** microcontroller. The feeder connects to the Blynk IoT Cloud, allowing users to remotely dispense pet food via their mobile app or web browser by triggering a relay-activated food release mechanism.

## System Setup

![Pet Feeder Setup](./images/1.png)

---

## Features

- **Remote Feed Control**: Trigger feed dispensing from anywhere in the world using the Blynk app button.
- **Timed Auto-Close**: Once activated, the dispenser relay remains active for 3 seconds before turning off to prevent overfeeding.
- **Visual Telemetry**: The Blynk virtual pin automatically resets its state to reflect the mechanical lock status.

---

## Pin Mapping & Connections

| Component | ESP32 GPIO Pin | Function / Description | Blynk Virtual Pin |
|---|---|---|---|
| **Dispenser Relay** | GPIO 23 | Controls the feed door solenoid / motor | `V0` (State: 1 = Dispense, 0 = Locked) |

---

## Hardware Configuration

1. **ESP32** Development Board
2. **5V Single-Channel Relay Module**
3. Solenoid Door Lock, Continuous Rotation Servo, or DC motor dispenser
4. Power source for the motor/solenoid
5. Jumper wires

---

## Project Structure

* **code/**: Contains the Arduino setup sketch.
  * [pet-feeder-code.docx](./code/pet-feeder-code.docx): Raw C++ source sketch code.
* **images/**: Wiring and structural assembly screenshots.
  * [images/1.png](./images/1.png): Front view of the pet feeder assembly.
  * [images/2.png](./images/2.png): Circuit schematic details.
  * [images/3.png](./images/3.png): Blynk App interface dashboard layout.

---

## Software Installation & Configuration

1. Log into your Blynk Developer account and create a template named **"Pet Feeder"**.
2. Setup Virtual Pin `V0` as an integer data type with a range of `0` to `1`.
3. Open your Arduino IDE, copy the C++ code from [pet-feeder-code.docx](./code/pet-feeder-code.docx), and paste it into a new sketch.
4. Replace the credentials at the top of the file:
   ```cpp
   #define BLYNK_TEMPLATE_ID "YOUR_TEMPLATE_ID"
   #define BLYNK_TEMPLATE_NAME "Pet Feeder"
   #define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"
   ```
5. Enter your Wi-Fi credentials:
   ```cpp
   char ssid[] = "YOUR_WIFI_NAME";
   char pass[] = "YOUR_WIFI_PASSWORD";
   ```
6. Set the target board to **ESP32 Dev Module**, select your COM port, and upload.
