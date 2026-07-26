/*
 * ============================================================
 *  MAC ADDRESS FINDER
 * ============================================================
 *  Upload this to EACH ESP32 (one at a time) before flashing
 *  the final firmware, to discover its WiFi MAC address.
 *
 *  Usage:
 *    1. Upload to the Bike Control Unit's ESP32 → copy the MAC
 *       printed on Serial Monitor → paste into helmet_unit.ino
 *       as `bikeMAC[]`.
 *    2. Upload to the HMI Unit's ESP32 → copy the MAC → paste
 *       into bike_control_unit.ino as `hmiMAC[]`.
 *    3. Re-flash each unit with its real firmware afterward.
 * ============================================================
 */

#include <WiFi.h>

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  Serial.print("MAC: ");
  Serial.println(WiFi.macAddress());
}

void loop() {}
