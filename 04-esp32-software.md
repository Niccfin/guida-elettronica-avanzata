# Capitolo 4 — ESP32 software: framework, FreeRTOS, memoria, OTA

## Obiettivi

- Capire la differenza tra Arduino core e ESP-IDF, e quando passare dall'uno all'altro.
- Scrivere firmware multitask corretto con FreeRTOS.
- Gestire la memoria senza sorprese: heap, stack, PSRAM, frammentazione.
- Aggiornare il dispositivo via OTA e diagnosticare i crash.

---

## 4.1 I livelli del software

```
Il tuo codice (sketch o app)
        │
Arduino core (digitalWrite, Serial, WiFi.h)   ← opzionale
        │
ESP-IDF (driver, WiFi, BT, FreeRTOS, NVS, OTA)
        │
Hardware ESP32
```

Ogni sketch Arduino **è già** un'applicazione ESP-IDF: `setup()` e `loop()` girano dentro un task FreeRTOS creato per te. Questo spiega due cose:

1. Perché puoi usare `xTaskCreate` in uno sketch Arduino.
2. Perché `delay()` non è un `while` vuoto: è `vTaskDelay`, quindi non blocca gli altri task.

### Quando restare su Arduino

- Prototipo rapido, librerie pronte (GxEPD2, Adafruit, sensori).
- Un solo compito dominante.
- Non ti serve un controllo fine di task, priorità, partizioni.

### Quando passare a ESP-IDF (o PlatformIO)

- Più task con priorità diverse.
- Hai bisogno di driver ufficiali aggiornati, BLE a basso livello, OTA serio, power management.
- Vuoi misurare e controllare l'uso di memoria.
- Vuoi il debugger JTAG su un progetto vero.

**Percorso consigliato:** parti con PlatformIO (VS Code) perché hai entrambi i framework con un solo ambiente, librerie gestite e unit test. Con `framework = arduino` o `framework = espidf` cambi mondo senza cambiare editor.

### Struttura di un progetto ESP-IDF

```
progetto/
├── CMakeLists.txt
├── sdkconfig
├── main/
│   ├── CMakeLists.txt
│   └── main.c
└── components/
    └── mio_driver/
        ├── CMakeLists.txt
        ├── include/mio_driver.h
        └── mio_driver.c
```

Comandi che usi ogni giorno:

```bash
idf.py set-target esp32s3
idf.py menuconfig        # configurazione: PSRAM, flash, log, power
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
idf.py size              # quanto occupa il firmware
idf.py size-components
idf.py erase-flash
```

---

## 4.2 FreeRTOS senza dolore

### Il modello

- **Task**: funzione in un loop infinito, con stack e priorità. Priorità più alta = gira prima.
- **Scheduler**: preemptive. Un task a priorità più alta che diventa pronto interrompe quello a priorità più bassa.
- **Queue**: passa dati tra task in modo sicuro.
- **Semaphore / mutex**: protezione di risorse condivise e sincronizzazione.
- **Event group / task notification**: segnalazioni leggere e veloci.
- **ISR**: deve essere cortissima, e può chiamare solo le API `...FromISR`.

### Il pattern che usi nel 90% dei casi

```c
static QueueHandle_t q_sensori;

typedef struct {
  uint32_t t_ms;
  int16_t  accel[3];
  float    temperatura;
} lettura_t;

void task_sensori(void *arg) {
  TickType_t ultimo = xTaskGetTickCount();
  while (1) {
    lettura_t l = { .t_ms = xTaskGetTickCount() * portTICK_PERIOD_MS };
    leggi_imu(l.accel, &l.temperatura);
    xQueueSend(q_sensori, &l, 0);      // non aspettare: se è piena, scarta
    vTaskDelayUntil(&ultimo, pdMS_TO_TICKS(10));  // periodo esatto 100 Hz
  }
}

void task_controllo(void *arg) {
  lettura_t l;
  while (1) {
    if (xQueueReceive(q_sensori, &l, pdMS_TO_TICKS(20))) {
      // calcolo PID, comando motori
    }
    // se non arriva nulla, il timeout evita il blocco totale
  }
}

void app_main(void) {
  q_sensori = xQueueCreate(8, sizeof(lettura_t));
  xTaskCreatePinnedToCore(task_sensori, "sensori", 4096, NULL, 6, NULL, 0);
  xTaskCreatePinnedToCore(task_controllo, "controllo", 4096, NULL, 10, NULL, 1);
}
```

Punti chiave:

- **`vTaskDelayUntil`** dà periodo costante; `vTaskDelay` dà periodo "almeno". Per il controllo dei motori serve il primo.
- **Pinning**: metti il controllo sul core 1 e la comunicazione sul core 0. Il WiFi usa il core 0: se metti il controllo lì, avrai jitter.
- **Timeout sulle receive**: un task che aspetta per sempre può nascondere un guasto.
- **Coda di dimensione finita**: meglio scartare un dato che esaurire la memoria.

### Priorità: come sceglierle

| Task | Priorità | Note |
|------|----------|------|
| Controllo motori / PID | 10–15 | deve rispettare le scadenze |
| Lettura sensori | 6–8 | periodica |
| Logica / stato | 4–5 | |
| Comunicazione (MQTT, HTTP) | 3–4 | può aspettare |
| Log seriale | 1–2 | |
| `loop()` Arduino | 1 | |

Il task idle ha priorità 0. Non mettere mai tutto a priorità alta: il sistema diventa imprevedibile e il watchdog scatta.

### Mutex e inversione di priorità

Se due task condividono un bus I2C, serve un mutex:

```c
static SemaphoreHandle_t i2c_mutex;

void scrivi_display(...) {
  if (xSemaphoreTake(i2c_mutex, pdMS_TO_TICKS(100)) == pdTRUE) {
    // transazione
    xSemaphoreGive(i2c_mutex);
  } else {
    ESP_LOGW(TAG, "bus occupato");
  }
}
```

FreeRTOS mitiga l'inversione di priorità con l'ereditarietà: il task che tiene il mutex eredita la priorità di chi aspetta. Ma non abusare dei mutex: dividi le risorse per task quando puoi.

### ISR: tre regole

1. Corta: leggere un registro, mandare una notifica, uscire.
2. Solo API `FromISR` e con `BaseType_t *woken`.
3. Mai `printf`, mai `malloc`, mai `vTaskDelay` dentro un'ISR.

```c
static void IRAM_ATTR gpio_isr(void *arg) {
  BaseType_t woken = pdFALSE;
  uint32_t now = xTaskGetTickCountFromISR();
  xQueueSendFromISR(q_impulsi, &now, &woken);
  if (woken) portYIELD_FROM_ISR();
}
```

Per un encoder veloce non usare ISR: usa PCNT (capitolo 3).

### Watchdog

- **Task WDT**: ogni task registrato deve "nutrire" il cane. Se un task si blocca, reset.
- **Interrupt WDT**: scatta se un'ISR dura troppo o se le interruzioni sono disabilitate troppo a lungo.
- Nel controllo motori, un reset improvviso è pericoloso: progetta un **watchdog hardware esterno** (es. TPS3823) che taglia l'alimentazione ai motori se il firmware non risponde.

---

## 4.3 Memoria: dove finisce il tuo codice

| Regione | Cosa contiene | Dimensione tipica |
|---------|---------------|-------------------|
| IRAM | codice critico, ISR | 128–512 KB |
| DRAM | dati, heap, stack | 320–512 KB |
| Flash | codice, costanti, NVS, OTA | 4–16 MB |
| PSRAM (esterna) | buffer grandi, framebuffer, modelli | 2–8 MB |

### Regole

1. **Non allocare nei loop.** `malloc`/`new` continui frammentano l'heap e dopo ore il sistema muore. Alloca all'avvio, riusa.
2. **Stack dimensionato.** Un task con `printf` e float può usare 2 KB in un colpo. Parti da 4096 byte e misura con `uxTaskGetStackHighWaterMark()`.
3. **PSRAM per i buffer grandi, non per gli stack.** L'accesso è più lento e in sleep si perde.
4. **String e std::vector** in firmware: usali con cautela, o sostituisci con buffer statici.
5. **Monitora**: logga ogni minuto `esp_get_free_heap_size()`, `heap_caps_get_largest_free_block()`, high water mark. Se il blocco più grande cala, hai una perdita.

```c
ESP_LOGI(TAG, "heap=%u largest=%u min=%u",
         esp_get_free_heap_size(),
         heap_caps_get_largest_free_block(MALLOC_CAP_8BIT),
         esp_get_minimum_free_heap_size());
```

### PSRAM: come attivarla

In `menuconfig`: *Component config → ESP PSRAM → Support for external SPI RAM*. Poi:

```c
void *p = heap_caps_malloc(200 * 1024, MALLOC_CAP_SPIRAM);
```

Attenzione: durante il deep sleep la PSRAM perde il contenuto, e il codice in ISR non può stare in PSRAM.

---

## 4.4 NVS: salvare impostazioni

```c
nvs_handle_t h;
nvs_open("robot", NVS_READWRITE, &h);
nvs_set_i32(h, "offset_gomito", 1234);
nvs_set_blob(h, "calibrazione", cal, sizeof(cal));
nvs_commit(h);
nvs_close(h);
```

La NVS ha usura limitata: non scrivere ogni secondo. Salva solo su eventi (cambio impostazione, spegnimento).

---

## 4.5 OTA: aggiornare il dispositivo senza cavo

- La flash è divisa in partizioni: `factory`, `ota_0`, `ota_1`, `nvs`, `spiffs/littlefs`.
- Il nuovo firmware viene scritto nella partizione inattiva, poi si cambia il puntatore di boot.
- Se il nuovo firmware non si avvia, il bootloader fa **rollback** alla versione precedente (se abilitato).

```c
// Arduino: OTA via WiFi
ArduinoOTA.begin();
// nel loop: ArduinoOTA.handle();
```

```c
// ESP-IDF: OTA via HTTPS
esp_http_client_config_t cfg = { .url = URL_FIRMWARE, .crt_bundle_attach = esp_crt_bundle_attach };
esp_ota_handle_t ota;
esp_https_ota(&ota_cfg);
```

Regole di sicurezza: firma il firmware, usa HTTPS, mantieni una versione di recupero, e non aggiornare mai mentre il robot si muove.

---

## 4.6 Diagnosticare i crash

1. **Panic handler**: leggi l'indirizzo e la causa (LoadProhibited, StoreProhibited, InstrFetchProhibited).
2. **Backtrace**: `idf.py monitor` decodifica automaticamente se hai i file .elf della build.
3. **Coredump**: abilita il salvataggio in flash; dopo il crash leggi lo stack con `idf.py coredump-info`.
4. **`esp_task_wdt`**: se il crash è un reset WDT, cerca il task che si blocca.
5. **Brownout**: reset da alimentazione insufficiente. Non è un bug software: è il capitolo 1.
6. **GDB**: con S3 e USB nativo hai JTAG senza hardware extra (`idf.py openocd gdb`). Breakpoint veri, variabili, stack. Imparalo: cambia la vita.

---

## 4.7 Log e livelli

```c
static const char *TAG = "ROBOT";
ESP_LOGE(TAG, "errore: %s", esp_err_to_name(err));
ESP_LOGW(TAG, "attenzione");
ESP_LOGI(TAG, "stato %d", stato);
ESP_LOGD(TAG, "debug");
```

In produzione, disabilita i log verbose: consumano tempo, banda e energia. Tieni un buffer circolare in RAM delle ultime righe, da leggere via web quando serve.

---

## 4.8 Test del firmware

- **Unity** (incluso in ESP-IDF): test su target.
- **Test su host**: compila la logica pura (cinematica, PID, parser) sul PC con g++ e testala con pytest o Catch2. È il modo più veloce per trovare bug di matematica.
- **Test di integrazione**: script Python che parla con la scheda via seriale e verifica risposte.

Esempio di separazione sana:

```
robot_math.h/.cpp   → pura matematica, testabile su PC
robot_hal.cpp       → tocca l'hardware
robot_app.cpp       → collega i due
```

Se la tua cinematica è dentro `loop()`, non la puoi testare. Se è una funzione pura, la testi in un secondo.

---

## Aggancio ai tuoi progetti

**E-paper:** un task per il rendering, uno per il refresh, uno per la rete. Il refresh dura 1–3 s e blocca lo SPI: non farlo nel task di controllo.

**Braccio:** task controllo a 200–500 Hz sul core 1, task comandi sul core 0, coda di comandi con timestamp. Il braccio non deve mai aspettare il WiFi.

---

## Esercizi

1. Riscrivi un tuo sketch con tre task: sensori, logica, seriale. Misura lo stack usato.
2. Rompi apposta il firmware (accesso a puntatore NULL) e leggi il backtrace.
3. Attiva PSRAM, alloca 1 MB e verifica con `heap_caps`.
4. Implementa l'OTA su una scheda e fai un rollback volontario.
5. Porta la cinematica del braccio in un file puro e testala su PC.

---

## Checklist

- [ ] So spiegare cosa fa `xTaskCreatePinnedToCore`
- [ ] Uso `vTaskDelayUntil` nei loop periodici
- [ ] So leggere heap libero e blocco più grande
- [ ] Ho un piano di OTA e di recupero
- [ ] So diagnosticare un crash con backtrace
