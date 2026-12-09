# Capitolo 5 — ESP32 connettività e potenza: WiFi, MQTT, BLE, ESP-NOW, deep sleep

## Obiettivi

- Scegliere il protocollo giusto per ogni esigenza (WiFi, BLE, ESP-NOW, seriale).
- Scrivere un client/servitore affidabile, con riconnessione e timeout.
- Usare MQTT e WebSocket per controllare un robot dal PC o dal telefono.
- Fare un vero bilancio energetico e portare il consumo a livelli da batteria.

---

## 5.1 La mappa delle connessioni

| Tecnologia | Portata | Consumo | Latenza | Uso tipico |
|------------|---------|---------|---------|------------|
| UART/USB | 1 m | basso | < 1 ms | debug, PC, altro micro |
| I2C/SPI | 0,1–1 m | basso | µs | sensori, display |
| ESP-NOW | 100–400 m | basso | 1–5 ms | rete di più schede, telecomando |
| BLE | 10–50 m | basso | 10–50 ms | telefono, configurazione |
| WiFi + TCP | 30–100 m | alto | 5–50 ms | rete locale, MQTT, web |
| WiFi + cloud | ovunque | alto | 50–500 ms | telemetria, comandi remoti |

Regola: **usa la tecnologia più semplice che risolve il problema**. Per comandare un braccio in casa, ESP-NOW o WiFi locale bastano. Per un dispositivo a batteria che manda un dato ogni ora, WiFi con deep sleep. Per configurare un prodotto dal telefono, BLE.

---

## 5.2 WiFi: il ciclo di vita corretto

```cpp
#include <WiFi.h>

void connetti() {
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(true);            // modem sleep: risparmia molto
  WiFi.begin(SSID, PASS);
  uint32_t t0 = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - t0 < 15000) {
    delay(100);
  }
  if (WiFi.status() != WL_CONNECTED) {
    ESP_LOGW("wifi", "connessione fallita");
    // non bloccare il robot: riprova dopo
  }
}
```

Problemi reali e soluzioni:

1. **Connessione che cade**: abilita la riconnessione automatica e controlla `WiFi.status()` periodicamente, non solo all'avvio.
2. **Blocchi di 30 s**: `WiFi.begin()` senza timeout può bloccare il task. Usa sempre un timeout e un task separato.
3. **Potenza di trasmissione**: `WiFi.setTxPower(WIFI_POWER_8_5dBm)` riduce i picchi se il router è vicino. Meno consumo, meno disturbi.
4. **Canale affollato**: 2,4 GHz è pieno. Se puoi, usa il 5 GHz su un'altra scheda o sposta i vicini.
5. **AP mode**: per configurazione iniziale, crea un access point con captive portal (`WiFiManager` in Arduino).
6. **mDNS**: `http://robot.local` invece di un IP che cambia.

### HTTP: client e server

Client (leggere dati da un'API):

```cpp
HTTPClient http;
http.begin("https://api.esempio.it/dati");
http.setTimeout(5000);
int code = http.GET();
if (code == 200) {
  String body = http.getString();
}
http.end();
```

Server (comandare il robot dal browser):

```cpp
#include <WebServer.h>
WebServer server(80);

void setup() {
  server.on("/muovi", HTTP_GET, []() {
    int angolo = server.arg("a").toInt();
    if (angolo < 0 || angolo > 180) { server.send(400, "text/plain", "range"); return; }
    imposta_servo(angolo);
    server.send(200, "application/json", "{\"ok\":true}");
  });
  server.begin();
}
void loop() { server.handleClient(); }
```

Per un robot reattivo, `WebServer` (sincrono) è lento: usa `ESPAsyncWebServer` o WebSocket.

### WebSocket: il modo giusto per un joystick

- Connessione persistente, bidirezionale, latenza bassa.
- Il browser manda comandi continui, la scheda manda telemetria.
- Protocollo consigliato: JSON breve (`{"j":[90,45,120],"g":1}`) oppure binario.
- Attenzione: non fare `delay()` nel loop del server; usa task e code.

---

## 5.3 MQTT

Il protocollo standard per IoT: publish/subscribe con un broker (Mosquitto, HiveMQ, EMQX).

```
robot/braccio/stato     → pubblica: {"pos":[...], "temp":41.2}
robot/braccio/comando   → sottoscrivi: {"target":[...]}
robot/braccio/log       → pubblica
```

Vantaggi:

- Disaccoppia chi produce e chi consuma i dati.
- QoS 1 garantisce la consegna (a costo di duplicati).
- Retained message: chi si connette dopo riceve l'ultimo stato.
- Last Will: se il robot si disconnette, il broker pubblica un allarme.

```cpp
#include <PubSubClient.h>
WiFiClient net;
PubSubClient mqtt(net);

void mqtt_callback(char* topic, byte* payload, unsigned int len) {
  // copia in un buffer, valida, accoda: NON eseguire qui
}

void setup() {
  mqtt.setServer("192.168.1.10", 1883);
  mqtt.setCallback(mqtt_callback);
  mqtt.setBufferSize(1024);
}

void loop() {
  if (!mqtt.connected()) {
    if (!mqtt.connect("esp32-braccio", NULL, NULL, "robot/braccio/stato", 1, 1, "offline")) {
      delay(2000); return;
    }
    mqtt.subscribe("robot/braccio/comando");
  }
  mqtt.loop();
}
```

Regole: topic corti, payload piccoli, QoS 1 solo dove serve, TLS se esci dalla rete locale.

---

## 5.4 BLE: cos'è davvero

BLE non è "WiFi più debole". È un protocollo diverso, basato su **GATT**:

- **Service**: un gruppo di funzioni (es. "controllo braccio").
- **Characteristic**: un valore (es. angolo gomito), con permessi read/write/notify.
- **Notify**: il server manda aggiornamenti senza polling.

Struttura tipica:

```
Service 0x1800 (Generic Access)
Service custom 6e400001-... 
  ├─ chr 6e400002  RX (write)   ← comandi dal telefono
  └─ chr 6e400003  TX (notify)  ← telemetria
```

Quando usarlo:

- configurazione iniziale di un prodotto;
- telecomando a basso consumo;
- dati lenti (decine di byte al secondo).

Quando NON usarlo:

- streaming audio/video;
- dati ad alta frequenza (usa ESP-NOW o WiFi);
- file grandi.

In ESP-IDF: NimBLE è lo stack consigliato (più leggero di Bluedroid). In Arduino: `BLEDevice`, `BLEServer`, `BLECharacteristic`.

---

## 5.5 ESP-NOW: la migliore amica dei robot

- Connessione diretta tra schede, senza router, senza handshake.
- Latenza di pochi ms, consumo basso, portata fino a centinaia di metri in campo aperto.
- Massimo 250 byte per pacchetto.
- Puoi cifrare (LMK) e usare peer fissi.

Uso classico per un braccio:

```
Telecomando (ESP32 + joystick + OLED) --ESP-NOW--> Braccio (ESP32-S3)
```

Perché è meglio del WiFi per il controllo: nessun ritardo da DHCP, nessuna disconnessione del router, funziona anche senza rete.

```cpp
#include <esp_now.h>

typedef struct __attribute__((packed)) {
  uint16_t seq;
  int8_t   j[3];   // joystick
  uint8_t  btn;
} cmd_t;

esp_now_peer_info_t peer = {};
memcpy(peer.peer_addr, mac_braccio, 6);
peer.channel = 0;
peer.encrypt = false;
esp_now_add_peer(&peer);
esp_now_send(mac_braccio, (uint8_t*)&cmd, sizeof(cmd));
```

Aggiungi un **numero di sequenza** e un timeout: se non arrivano comandi per 300 ms, il braccio si ferma. Sempre.

---

## 5.6 Bilancio energetico: i numeri che contano

Esempio: e-paper che aggiorna ogni 15 minuti.

| Fase | Corrente | Durata | Carica |
|------|----------|--------|--------|
| Deep sleep | 15 µA | 900 s | 13,5 mC |
| Wake + init | 40 mA | 0,3 s | 12 mC |
| WiFi connect + HTTP | 120 mA | 4 s | 480 mC |
| Refresh e-paper | 25 mA | 2 s | 50 mC |
| Totale per ciclo | | 906 s | 555 mC ≈ 0,154 mAh |

Con una 18650 da 2500 mAh: 2500 / 0,154 ≈ 16.200 cicli ≈ **160 giorni**. Se aumenti il refresh a ogni minuto, crolla a 11 giorni. Se tieni il WiFi sempre acceso, a 3–5 giorni.

Lezione: **il tempo di radio e il tempo di wake dominano tutto**. Ottimizza prima quelli.

Come ridurre:

1. Fixed IP + DNS statico: risparmi 300–600 ms di DHCP.
2. `WiFi.setSleep(true)`, potenza TX ridotta.
3. Un solo pacchetto: manda tutto insieme (MQTT o HTTP), non tre richieste.
4. BLE invece di WiFi per un dato piccolo: 10–20× meno energia.
5. `gpio_hold_en` per non far "galleggiare" i pin durante il sonno.
6. Spegni davvero i sensori (pin di enable o MOSFET di sezionamento).

---

## 5.7 Sicurezza minima

- Non mettere credenziali nel codice pubblico: usa NVS o `menuconfig`.
- HTTPS con certificati: in ESP-IDF `esp_crt_bundle_attach`, in Arduino `WiFiClientSecure` + root CA.
- Password WiFi in un file `.env` o secret di build; mai su GitHub.
- Se esponi un servizio su Internet: autenticazione, rate limit, aggiornamenti. Meglio: VPN o broker cloud.
- Aggiorna il firmware: un ESP32 vulnerabile è una porta nella tua rete.

---

## Aggancio ai tuoi progetti

**E-paper:** il display è perfetto per un ciclo "sveglia → scarica dati → aggiorna → dormi". Usa WiFi solo per pochi secondi, poi `esp_wifi_stop()`.

**Braccio:** joystick ESP-NOW per la teleoperazione, WiFi solo per il PC che manda traiettorie, e un watchdog che ferma tutto se i comandi mancano.

---

## Esercizi

1. Misura il tempo reale di connessione WiFi e il consumo medio di un ciclo.
2. Crea due schede che si parlano con ESP-NOW a 50 Hz e misura la latenza.
3. Fai un piccolo server web che mostra la posizione del braccio in tempo reale (JSON + fetch ogni 200 ms).
4. Pubblica lo stato su un broker MQTT locale e guardalo con MQTT Explorer.
5. Calcola il bilancio energetico del tuo e-paper e verifica con una misura reale.

---

## Checklist

- [ ] Ho un timeout su ogni connessione
- [ ] So scegliere tra ESP-NOW, BLE e WiFi
- [ ] So misurare il consumo medio di un ciclo completo
- [ ] Il mio robot si ferma se perde i comandi
- [ ] Non ho credenziali nel codice
