# Capitolo 3 — ESP32: architettura e tutte le periferiche

## Obiettivi

- Conoscere la famiglia ESP32 e scegliere il chip giusto per un progetto.
- Usare ogni periferica interna con criterio: ADC, DAC, PWM, RMT, PCNT, I2C, SPI, UART, I2S, timer, ULP, touch.
- Evitare le trappole tipiche: pin di boot, ADC2 con il WiFi, alimentazione, PSRAM.
- Capire i modi di risparmio energetico e come usarli davvero.

---

## 3.1 La famiglia ESP32

| Chip | Core | Radio | RAM | Note |
|------|------|-------|-----|------|
| ESP32 | 2 × Xtensa LX6 240 MHz | WiFi 4 + BT classico + BLE | 520 KB SRAM | il classico, ha DAC e touch |
| ESP32-S2 | 1 × LX7 240 MHz | solo WiFi | 320 KB | USB OTG nativo, no BLE |
| ESP32-S3 | 2 × LX7 240 MHz | WiFi + BLE 5 | 512 KB + PSRAM | **ideale per robot e AI**: vettori AI, USB, più GPIO, più PSRAM |
| ESP32-C3 | 1 × RISC-V 160 MHz | WiFi + BLE 5 | 400 KB | economico, RISC-V |
| ESP32-C6 | 1 × RISC-V 160 MHz | WiFi 6 + BLE + Thread/Zigbee | 512 KB | radio moderne |
| ESP32-H2 | 1 × RISC-V | BLE + Thread/Zigbee | 320 KB | senza WiFi |
| ESP32-P4 | 2 × RISC-V 400 MHz | nessuna (host) | con PSRAM esterna | potenza di calcolo, display avanzati |

**Consiglio per i tuoi progetti.**

- E-paper a batteria: ESP32-C3 o ESP32-S3 con PSRAM. Meno consumo, più margine.
- Braccio robotico: ESP32-S3. Ha più pin, due core, USB nativo per il debug, PSRAM per buffer e (in futuro) modelli AI.
- Se devi comprare oggi una scheda sola per imparare tutto: **ESP32-S3 DevKitC-1 con 8 MB PSRAM**.

### Cosa cambia davvero tra i chip

1. **Numero di pin** (S3 ha più GPIO utilizzabili).
2. **PSRAM**: senza, non puoi tenere framebuffer grandi, code di immagini o modelli.
3. **Periferiche**: DAC e touch esistono solo sull'ESP32 classico; MCPWM c'è su ESP32 e S3; RMT su tutti.
4. **USB**: su S3/C3/S2 è nativo (JTAG + seriale in un solo cavo). Enorme comodità per il debug.

---

## 3.2 Piedinatura e trappole

### Pin da evitare o usare con attenzione

- **GPIO 34–39 (ESP32)**: solo ingresso, niente pull-up interno, niente uscita.
- **GPIO 6–11**: collegati alla flash. Non usarli mai.
- **Strapping pins** (0, 2, 5, 12, 15 su ESP32): decidono la modalità di boot. Se un sensore li tira al livello sbagliato all'avvio, la scheda non parte.
- **GPIO 0**: boot. Un pulsante su GPIO 0 premuto all'accensione entra in bootloader: comodo per il flash, pericoloso se è un pulsante utente.
- **GPIO 12 (MTDI)**: se è alto all'avvio, la flash lavora a 1,8 V e la scheda non parte.
- **UART0 (GPIO 1 e 3)**: seriale di debug. Se la usi per un sensore, perdi il monitor.

### ADC: la periferica più fraintesa

- Risoluzione 12 bit (0–4095), ma il valore **non è lineare** su tutta la scala.
- Attenuazione: 0 dB (0–1,1 V), 2,5 dB (0–1,5 V), 6 dB (0–2,2 V), 11 dB (0–3,1 V circa).
- Con 11 dB la zona alta è compressa e rumorosa: meglio un partitore che porti il segnale a 1,5 V e usare 2,5 dB.
- **ADC2 è in conflitto con il WiFi**: se il WiFi è attivo, ADC2 non funziona. Usa ADC1 (GPIO 32–39 su ESP32, altri su S3).
- Calibrazione: usa le API di calibrazione (`adc_cali_*` in ESP-IDF, `analogReadMilliVolts()` in Arduino).
- Rumore: media di 16–64 letture, scarta il primo campione dopo il cambio di canale, aggiungi 100 nF sul pin.
- Impedenza della sorgente: deve essere bassa (< 10 kΩ). Un partitore da 1 MΩ dà letture instabili.

Codice (Arduino core):

```cpp
#include <driver/adc.h>

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  analogSetPinAttenuation(34, ADC_11db);
}

void loop() {
  uint32_t sum = 0;
  for (int i = 0; i < 64; i++) sum += analogRead(34);
  float raw = sum / 64.0f;
  int mv = analogReadMilliVolts(34);
  Serial.printf("raw=%.1f  mv=%d\n", raw, mv);
  delay(200);
}
```

### ADC continuo con DMA (ESP-IDF)

Per campionare a 10–100 kHz (audio, vibrazioni, corrente) serve la modalità continua: campiona in background e riempie un buffer senza CPU.

```c
adc_continuous_handle_cfg_t cfg = {
  .max_store_buf_size = 4096,
  .conv_frame_size = 256,
};
adc_continuous_handle_t handle;
adc_continuous_new_handle(&cfg, &handle);

adc_continuous_config_t dig_cfg = {
  .sample_freq_hz = 20000,
  .conv_mode = ADC_CONV_SINGLE_UNIT_1,
  .format = ADC_DIGI_OUTPUT_FORMAT_TYPE1,
};
adc_digi_configuration_t dig = { .pattern_num = 1, .adc_pattern = &pattern, .sample_freq_hz = 20000 };
adc_continuous_config(handle, &dig);
adc_continuous_start(handle);
```

Poi leggi con `adc_continuous_read()` in un task dedicato. È la base per un amperometro o per leggere un sensore di forza.

### DAC (solo ESP32 classico)

- 8 bit, GPIO 25 e 26, 0–3,3 V.
- Utile per generare riferimenti, forme d'onda lente, controllo di un driver analogico.
- Ha un generatore di coseno hardware per test.
- Per segnali audio veri: usa I2S con DAC esterno.

---

## 3.3 PWM e controllo motori

### LEDC (PWM generico)

- 16 canali indipendenti, 8 timer, risoluzione 1–20 bit.
- La frequenza massima dipende dalla risoluzione: `f = 80 MHz / 2^bit`.
  - 8 bit → 312 kHz
  - 10 bit → 78 kHz
  - 13 bit → 9,7 kHz
  - 16 bit → 1,2 kHz
- Per un servo: 50 Hz, 16 bit, impulso 500–2500 µs. Attenzione: a 50 Hz con 16 bit hai una risoluzione temporale di 20 µs/65536, sufficiente.

```cpp
ledcSetup(0, 50, 16);
ledcAttachPin(13, 0);
// 0 gradi -> 0.5 ms, 180 gradi -> 2.5 ms
uint32_t duty = (uint32_t)((pulse_us / 20000.0) * 65535);
ledcWrite(0, duty);
```

In ESP-IDF: `ledc_timer_config_t` + `ledc_channel_config_t` + `ledc_set_duty` + `ledc_update_duty`. Sempre `ledc_update_duty` dopo `set_duty`, errore classico.

### MCPWM (motori seri)

- Pensato per BLDC, brushed con ponte H, stepper.
- Genera coppie complementari con dead time, fault input, capture per encoder.
- Controllo hardware di corrente e spazio vettoriale (FOC) con il componente `esp_bldc` (community, non ufficiale).
- Se costruisci un braccio con motori DC e encoder, MCPWM + PCNT sono la coppia giusta.

### RMT (Remote Control Transceiver): la periferica segreta

RMT genera/riceve treni di impulsi con precisione al ciclo di 80 MHz, senza CPU. Usala per:

- **WS2812 / SK6812**: un simbolo = 0,3–0,9 µs. Senza RMT il timing è fragile.
- **Segnali IR**: NEC, RC5, ricezione e trasmissione.
- **Stepper driver (step/dir)**: generi treni di impulsi a frequenza controllata, senza jitter, mentre la CPU fa altro. **Fondamentale per un braccio con motori passo-passo**: il movimento resta fluido anche con WiFi attivo.
- **Ultrasoni, DHT22, protocolli custom**.

```c
rmt_config_t cfg = RMT_DEFAULT_CONFIG_TX(GPIO_NUM_18, RMT_CHANNEL_0);
cfg.clk_div = 2; // 40 MHz -> tick 25 ns
rmt_config(&cfg);
rmt_driver_install(cfg.channel, 0, 0);
rmt_item32_t items[1];
items[0].level0 = 1; items[0].duration0 = 400;  // 10 us alto
items[0].level1 = 0; items[0].duration1 = 400;  // 10 us basso
rmt_write_items(cfg.channel, items, 1, true);
```

In ESP-IDF 5.x l'API è cambiata (`rmt_tx_channel_config_t`, encoder `rmt_new_bytes_encoder`, `rmt_new_copy_encoder`). Le vecchie API restano con `driver/rmt.h` deprecato.

### PCNT (Pulse Counter): encoder in hardware

- Conta impulsi in hardware su 8 unità: perfetto per encoder incrementali in quadratura.
- Leggi il contatore quando vuoi: nessun interrupt, nessun carico CPU.
- Per un encoder da 1000 PPR a 3000 rpm: 50 kHz per canale. Con interrupt perderesti colpi; con PCNT no.

```c
pcnt_config_t pcnt_cfg = {
  .pulse_gpio_num = 34,
  .ctrl_gpio_num = 35,
  .channel = PCNT_CHANNEL_0,
  .unit = PCNT_UNIT_0,
  .pos_mode = PCNT_COUNT_INC,
  .neg_mode = PCNT_COUNT_DEC,
  .lctrl_mode = PCNT_MODE_REVERSE,
  .hctrl_mode = PCNT_MODE_KEEP,
};
pcnt_unit_config(&pcnt_cfg);
pcnt_counter_pause(PCNT_UNIT_0);
pcnt_counter_clear(PCNT_UNIT_0);
pcnt_counter_resume(PCNT_UNIT_0);
```

---

## 3.4 Bus di comunicazione

### I2C

- Due fili, indirizzi a 7 bit, multi-dispositivo.
- Velocità: 100 kHz, 400 kHz, 1 MHz (con pull-up forti e bus corto).
- Pull-up 4,7 kΩ tipici. Bus lungo o molti dispositivi → 2,2 kΩ.
- L'ESP32 ha due controller I2C, puoi rimappare i pin.
- Clock stretching: alcuni sensori lo usano; l'ESP32 lo supporta.
- Debug: `i2c_scanner` per trovare indirizzi; se vedi 0x00 o tutto vuoto, controlla pull-up e massa.

```cpp
Wire.begin(21, 22, 400000);
Wire.beginTransmission(0x76);
Wire.write(0xD0);
Wire.endTransmission();
Wire.requestFrom(0x76, 1);
```

### SPI

- 4 fili (+ CS multipli), full duplex, 10–80 MHz.
- L'ESP32 ha 3–4 host SPI: SPI1 per la flash (non usarlo), SPI0/2/3 liberi.
- **DMA**: per e-paper, LCD e SD usa la modalità DMA: trasferisci un buffer da 4–16 KB senza CPU.
- Modalità 0–3: se il display non risponde, prova le quattro modalità con il logic analyzer.

### UART

- 3 UART. UART0 è il monitor seriale.
- Baud: 115200 standard, 921600 per flash veloci; anche 2 Mbaud.
- Per parlare con il PC o con un altro micro: protocollo con prefisso, lunghezza e checksum (vedi capitolo 11).

### I2S

- Non solo audio: è un'interfaccia DMA sincrona per flussi di campioni.
- Usi: microfono I2S (INMP441), DAC I2S (MAX98357), ADC esterno ad alta velocità, lettura di più canali.
- Con DMA e doppio buffer puoi avere latenza < 10 ms.
- Per un robot: microfono per comandi vocali, o lettura sincrona di più sensori analogici.

---

## 3.5 Timer, watchdog, RTC, ULP

- **Timer hardware**: 4 × 64 bit (2 gruppi). In ESP-IDF usa `gptimer`; in Arduino `hw_timer_t` con ISR.
- **esp_timer**: timer software ad alta risoluzione (µs), base per `delay`, timeout, callback periodiche. È la scelta giusta nella maggior parte dei casi.
- **Task watchdog**: se un task non "rinnova" entro il timeout, il chip si resetta. Utile; ma se hai loop lunghi senza `vTaskDelay`, ti resetta il progetto. Rinnova con `esp_task_wdt_reset()` o aumenta il timeout.
- **RTC**: mantiene l'ora in deep sleep con un cristallo da 32,768 kHz. Senza cristallo, il tempo deriva.
- **ULP**: coprocessore che gira in deep sleep. Su ESP32 è un FSM (programmazione scomoda); su S2/S3 è RISC-V (puoi scrivere C). Usalo per leggere un sensore e svegliare il chip solo se serve: è così che un e-paper dura mesi.

```c
// esempio concettuale ESP32-S3: ULP legge ADC e sveglia il main se supera soglia
esp_sleep_enable_ulp_wakeup();
```

---

## 3.6 Touch, hall, e sensori interni

- **Touch capacitivo** (ESP32, S2/S3): 10 canali. Utile per pulsanti senza parti meccaniche. Richiede calibrazione e attenzione all'umidità.
- **Hall sensor** (solo ESP32): misura campi magnetici. Poco usato, poco preciso.
- **Temperatura interna**: esiste ma è affetta dall'autoriscaldamento. Non usarla come termometro ambiente.

---

## 3.7 Risparmio energetico

| Modalità | Corrente tipica | Cosa resta attivo |
|----------|-----------------|-------------------|
| Attivo WiFi TX | 160–240 mA (picchi 350) | tutto |
| Modem sleep | 20–30 mA | CPU, WiFi connesso a intervalli |
| Light sleep | 0,8–2 mA | RAM, RTC, wake rapidi |
| Deep sleep | 10–150 µA | RTC, ULP, RTC memory |
| Hibernation | 5–10 µA | solo RTC |

Sorgenti di risveglio: timer, GPIO (ext0/ext1), touch, ULP, UART.

Regole per un dispositivo a batteria:

1. WiFi spento quando non serve (`esp_wifi_stop()`), non solo disconnesso.
2. Fai una cosa sola per risveglio: leggi, trasmetti, torna a dormire.
3. Salva lo stato in RTC memory (`RTC_DATA_ATTR`) per non riavviare da zero.
4. Misura sempre: un LED di stato può consumare più del micro.
5. Attenzione ai regolatori: un LDO con 5 mA di quiescenza rovina tutto.

```cpp
RTC_DATA_ATTR int bootCount = 0;

void setup() {
  esp_sleep_enable_timer_wakeup(600ULL * 1000000ULL); // 10 min
  // oppure: esp_sleep_enable_ext0_wakeup(GPIO_NUM_33, 0);
  bootCount++;
  // ... lavoro ...
  esp_deep_sleep_start();
}
void loop() {}
```

---

## 3.8 Sicurezza hardware

- **Secure boot**: verifica la firma del firmware. Una volta attivato, non si torna indietro (eFuse).
- **Flash encryption**: il contenuto della flash diventa illeggibile.
- **eFuse**: memoria one-time. Attenzione: un errore è permanente.
- **NVS**: chiave-valore in flash, cifrabile. Usala per credenziali e calibrazioni.
- Per un progetto personale non serve subito, ma sappi che esiste: se pubblichi un prodotto con WiFi, la sicurezza diventa obbligatoria.

---

## Aggancio ai tuoi progetti

**E-paper.** Usa SPI con DMA, RTC memory per non rifare il full refresh a ogni risveglio, ULP o timer per il risveglio, e tieni il WiFi spento.

**Braccio.** RMT per i passi dei motori, PCNT per gli encoder, LEDC o MCPWM per i servi, I2C per un IMU, UART o WiFi per i comandi. Un core per il controllo, uno per la comunicazione: questo è il capitolo 4.

---

## Errori tipici

1. Usare ADC2 con il WiFi attivo.
2. Mettere un pulsante su GPIO 0 o 12 e non capire perché la scheda non parte.
3. Alimentare un servo dal pin 3,3 V.
4. Dimenticare `ledc_update_duty`.
5. Usare `delay()` in un task e bloccare tutto il sistema.
6. Contare encoder con interrupt e perdere passi ad alta velocità.

---

## Esercizi

1. Leggi un potenziometro con ADC1, media di 64 campioni, e confronta la lettura con il multimetro.
2. Genera con RMT un treno di 1000 impulsi a 5 kHz e verificalo con il logic analyzer.
3. Collega un encoder e leggi la posizione con PCNT a 2000 rpm (simula con un motore).
4. Misura il consumo in deep sleep con e senza un LED di stato.
5. Scrivi un programma che usa ULP (o timer) per svegliarsi ogni 10 minuti e aggiornare l'e-paper.

---

## Checklist

- [ ] Conosco i pin proibiti della mia scheda
- [ ] So scegliere tra LEDC, MCPWM e RMT
- [ ] So usare ADC1 con calibrazione e media
- [ ] So mettere il chip in deep sleep e svegliarlo con tre sorgenti diverse
- [ ] So leggere un encoder senza interrupt
