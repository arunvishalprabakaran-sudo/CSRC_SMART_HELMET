/*
 * ============================================================
 *  BIKE CONTROL UNIT  —  ESP32 #2
 *  Smart Helmet-Based Rider Safety System
 * ============================================================
 *  Role   : Receives helmet sensor data over ESP-NOW, runs the
 *           6-point safety check, and drives the ignition relay.
 *           Also forwards status to the HMI Unit every 200 ms.
 *
 *  Actuators / Inputs:
 *    - 5V Relay (primary ignition)   GPIO26
 *    - SSR 30A Relay (backup)        GPIO27
 *    - FSR seat pressure sensor      GPIO33 (analog)
 *    - Pair button                   GPIO14
 *    - Reset button                  GPIO15
 *    - Buzzer                        GPIO12
 *
 *  Pairing:
 *    Hold the Pair Button, then power on / bring the helmet
 *    unit in range. The next helmet packet received will be
 *    stored as the authorized helmet MAC (persisted in NVS).
 * ============================================================
 */

#include <esp_now.h>
#include <WiFi.h>
#include <Preferences.h>

// ─── PIN DEFINITIONS ───────────────────────────────────────
#define RELAY_PIN      26
#define SSR_PIN        27
#define FSR_PIN        33
#define PAIR_BTN       14
#define RESET_BTN      15
#define BUZZER_PIN     12
#define LED_RED        13
#define LED_GREEN      2

// ─── CONSTANTS ─────────────────────────────────────────────
#define FSR_THRESHOLD        500   // ADC value for seat pressure
#define HELMET_TIMEOUT       2000  // ms before declared disconnected

// ─── DATA STRUCTURES ───────────────────────────────────────
typedef struct helmet_data {
  uint8_t  helmet_worn;
  uint8_t  face_detected;
  uint8_t  alcohol_detected;
  float    alcohol_level;
  uint8_t  battery_level;
  uint32_t timestamp;
} helmet_data_t;

typedef struct bike_status {
  uint8_t ignition_enabled;
  uint8_t helmet_connected;
  uint8_t helmet_worn;
  uint8_t face_detected;
  uint8_t alcohol_alert;
  float   alcohol_level;
  uint8_t pairing_mode;
  uint8_t block_reason;
} bike_status_t;

helmet_data_t helmetData;
bike_status_t bikeStatus;

uint8_t pairedHelmetMAC[6] = {0};
uint8_t lastSenderMAC[6]   = {0};
uint8_t hmiMAC[]           = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};

unsigned long lastHelmetPacket = 0;
bool helmetConnected = false;
bool pairingMode     = false;
Preferences prefs;

// ─── PAIRING ───────────────────────────────────────────────
void pairHelmet() {
  prefs.begin("bike", false);
  memcpy(pairedHelmetMAC, lastSenderMAC, 6);
  prefs.putBytes("helmetMAC", pairedHelmetMAC, 6);
  prefs.end();
  tone(BUZZER_PIN, 1000, 200);
  delay(250);
  tone(BUZZER_PIN, 1500, 200);
  Serial.println("Helmet Paired!");
  pairingMode = false;
}

// ─── SAFETY CHECK ──────────────────────────────────────────
#define REASON_NOT_PAIRED   0x01
#define REASON_NOT_WORN     0x02
#define REASON_NO_FACE      0x04
#define REASON_ALCOHOL      0x08
#define REASON_NO_RIDER     0x10
#define REASON_DISCONNECTED 0x20

bool checkIgnition() {
  uint8_t reason = 0;
  bool c1 = (memcmp(lastSenderMAC, pairedHelmetMAC, 6) == 0);
  bool c2 = helmetData.helmet_worn;
  bool c3 = helmetData.face_detected;
  bool c4 = !helmetData.alcohol_detected;
  bool c5 = (analogRead(FSR_PIN) > FSR_THRESHOLD);
  bool c6 = helmetConnected;

  if (!c1) reason |= REASON_NOT_PAIRED;
  if (!c2) reason |= REASON_NOT_WORN;
  if (!c3) reason |= REASON_NO_FACE;
  if (!c4) reason |= REASON_ALCOHOL;
  if (!c5) reason |= REASON_NO_RIDER;
  if (!c6) reason |= REASON_DISCONNECTED;

  bikeStatus.block_reason = reason;
  return (c1 && c2 && c3 && c4 && c5 && c6);
}

// ─── ESP-NOW RECEIVE CALLBACK ──────────────────────────────
void onDataReceived(const uint8_t *mac, const uint8_t *data, int len) {
  memcpy(&helmetData, data, sizeof(helmetData));
  memcpy(lastSenderMAC, mac, 6);
  lastHelmetPacket = millis();
  helmetConnected = true;
  if (pairingMode) pairHelmet();
}

// ─── SETUP ─────────────────────────────────────────────────
void setup() {
  Serial.begin(115200);
  pinMode(RELAY_PIN,  OUTPUT); digitalWrite(RELAY_PIN, LOW);
  pinMode(SSR_PIN,    OUTPUT); digitalWrite(SSR_PIN, LOW);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_RED,    OUTPUT);
  pinMode(LED_GREEN,  OUTPUT);
  pinMode(PAIR_BTN,   INPUT_PULLUP);
  pinMode(RESET_BTN,  INPUT_PULLUP);

  // Load paired MAC
  prefs.begin("bike", true);
  prefs.getBytes("helmetMAC", pairedHelmetMAC, 6);
  prefs.end();

  WiFi.mode(WIFI_STA);
  if (esp_now_init() != ESP_OK) while (1);
  esp_now_register_recv_cb(onDataReceived);

  // Add HMI as peer
  esp_now_peer_info_t peer = {};
  memcpy(peer.peer_addr, hmiMAC, 6);
  esp_now_add_peer(&peer);

  Serial.println("Bike Control Unit Ready");
}

// ─── LOOP ──────────────────────────────────────────────────
unsigned long lastStatusSend = 0;
void loop() {
  // Check helmet timeout
  if (millis() - lastHelmetPacket > HELMET_TIMEOUT) helmetConnected = false;

  // Pairing button
  if (digitalRead(PAIR_BTN) == LOW) {
    pairingMode = true;
    Serial.println("Pairing mode activated");
    delay(500);
  }

  // Run safety check and control relay
  bool ignition = checkIgnition();
  digitalWrite(RELAY_PIN, ignition ? HIGH : LOW);
  digitalWrite(SSR_PIN,   ignition ? HIGH : LOW);
  digitalWrite(LED_GREEN, ignition);
  digitalWrite(LED_RED,  !ignition);
  if (!ignition) tone(BUZZER_PIN, 800, 100);

  // Build and send status to HMI every 200ms
  if (millis() - lastStatusSend >= 200) {
    bikeStatus.ignition_enabled  = ignition;
    bikeStatus.helmet_connected  = helmetConnected;
    bikeStatus.helmet_worn       = helmetData.helmet_worn;
    bikeStatus.face_detected     = helmetData.face_detected;
    bikeStatus.alcohol_alert     = helmetData.alcohol_detected;
    bikeStatus.alcohol_level     = helmetData.alcohol_level;
    bikeStatus.pairing_mode      = pairingMode;
    esp_now_send(hmiMAC, (uint8_t*)&bikeStatus, sizeof(bikeStatus));
    lastStatusSend = millis();
  }
}
