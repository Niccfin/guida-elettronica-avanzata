# Capitolo 7 — Display e-paper: fisica, driver, grafica, casi reali

## Obiettivi

- Capire come funziona davvero un e-paper e perché ha i difetti che ha.
- Collegarlo e pilotarlo in modo affidabile con GxEPD2 (Arduino) o ESP-IDF.
- Gestire full refresh, partial refresh, ghosting e deep sleep.
- Costruire un'interfaccia leggibile con font, layout e dati live.
- Avere un progetto completo, a batteria, che aggiorna ogni 10 minuti.

---

## 7.1 Fisica: perché l'e-paper si comporta così

Un e-paper elettroforetico contiene microcapsule con particelle bianche (carica positiva) e nere (carica negativa) in un liquido. Applicando un campo elettrico, le particelle si spostano: l'immagine **resta** senza alimentazione.

Conseguenze dirette:

| Proprietà | Perché |
|-----------|--------|
| Consumo quasi nullo a immagine ferma | nessuna corrente per mantenere lo stato |
| Refresh lento (0,3–3 s) | le particelle devono muoversi fisicamente nel liquido |
| Flash bianco/nero nel full refresh | è un ciclo di reset per riportarle agli estremi |
| Ghosting | particelle intrappolate in stati intermedi |
| Non adatto a video | 1–10 Hz massimo, e con danni |
| Sensibile al freddo | il liquido è più viscoso: refresh più lento |
| Rischio di burn-in | immagini fisse per mesi lasciano tracce |

Tipi di pannello:

- **Bianco/nero**: 1 bit per pixel, il più veloce, supporta partial refresh (su alcuni modelli).
- **B/N + rosso (o giallo)**: 2 piani di 1 bit, refresh lento (15–25 s), **nessun partial refresh**.
- **4 colori / 7 colori (ACeP)**: 2–4 bit, refresh 20–30 s, colori spenti.
- **Grayscale 4 livelli**: usato per leggere testo con antialiasing.

---

## 7.2 Elettronica e collegamento

Un pannello SPI ha questi segnali:

| Pin | Significato | Note |
|-----|-------------|------|
| VCC | 3,3 V | **mai 5 V diretto** senza level shifter |
| GND | massa | sempre |
| DIN | MOSI | dati |
| CLK | SCK | clock, 2–10 MHz |
| CS | chip select | attivo basso |
| DC | data/command | distingue comandi da pixel |
| RST | reset | alcuni pannelli lo richiedono |
| BUSY | stato | **fondamentale**: dice quando il refresh è finito |

Note pratiche:

1. Le linee dati sono 3,3 V. Un Arduino 5 V richiede partitore o level shifter; l'ESP32 è perfetto.
2. Molte schede Waveshare hanno già regolatore e level shifter, ma non tutte.
3. Alimenta il pannello da 3,3 V stabile: durante il refresh assorbe 20–40 mA di picco.
4. Il pin BUSY va letto con pull-up o come ingresso: se lo ignori, scrivi durante il refresh e corrompi l'immagine.
5. Cavo piatto lungo = problemi. Tieni i fili corti, meglio una scheda adattatrice.

Schema tipico con ESP32:

```
ESP32        e-paper
GPIO 18  →   CLK
GPIO 23  →   DIN (MOSI)
GPIO 5   →   CS
GPIO 17  →   DC
GPIO 16  →   RST
GPIO 4   ←   BUSY
3V3      →   VCC
GND      →   GND
```

---

## 7.3 Driver IC e librerie

Il pannello è pilotato da un IC (SSD1677, SSD1681, UC8179, UC8151, GDEW...). La libreria deve conoscere:

- risoluzione e formato del buffer (1 bit/pixel, a volte con padding);
- comandi di init specifici (LUT, waveform);
- tempi di BUSY;
- supporto o no del partial refresh.

Librerie:

- **GxEPD2** (ZinggJM): la più completa per Arduino/ESP32. Supporta decine di pannelli, full/partial, grayscale, SPI alternativo, deep sleep.
- **Adafruit EPD**: più semplice, meno pannelli, buona documentazione.
- **ESP-IDF**: driver scritti a mano o componenti della community; per progetti seri vale la pena.

### GxEPD2: struttura minima

```cpp
#define ENABLE_GxEPD2_GFX 0
#include <GxEPD2_BW.h>
#include <Fonts/FreeSans9pt7b.h>

// Scegli la classe del TUO pannello (vedi GxEPD2_Supported_Displays)
GxEPD2_BW<GxEPD2_420, GxEPD2_420::HEIGHT> display(
  GxEPD2_420(/*CS=*/5, /*DC=*/17, /*RST=*/16, /*BUSY=*/4));

void setup() {
  Serial.begin(115200);
  display.init(115200, true, 2, false);  // baud, reset, reset_ms, pulldown
  display.setRotation(1);
  display.setTextColor(GxEPD_BLACK);
  display.setFullWindow();
  display.firstPage();
  do {
    display.fillScreen(GxEPD_WHITE);
    display.setFont(&FreeSans9pt7b);
    display.setCursor(20, 40);
    display.print("Ciao");
  } while (display.nextPage());
  display.hibernate();    // spegne il pannello: risparmio reale
}
```

Perché `firstPage/nextPage`: il buffer completo di un 4,2" è 400×300/8 = 15 KB. Con PSRAM o RAM sufficiente puoi usare `display.display()` dopo aver disegnato (buffer unico), ma il paged drawing funziona anche con poca RAM. **Su ESP32 con PSRAM, usa il buffer unico** per partial refresh semplici.

---

## 7.4 Full refresh, partial refresh, ghosting

### Full refresh

- Flash bianco-nero, poi immagine.
- 1–3 s (B/N), 15–30 s (colori).
- Pulisce il ghosting.
- Consuma di più.

### Partial refresh

- Aggiorna solo una finestra.
- 0,3–1 s, nessun flash.
- **Accumula errore**: dopo N refresh parziali serve un full.

Regola pratica: **un full refresh ogni 20–50 parziali**, o quando l'immagine cambia molto. Per un orologio: full ogni ora, parziali ogni minuto.

```cpp
// esempio: aggiornare solo l'area dell'ora
display.setPartialWindow(10, 10, 120, 40);
display.firstPage();
do {
  display.fillRect(10, 10, 120, 40, GxEPD_WHITE);
  display.setCursor(14, 36);
  display.print(ora);
} while (display.nextPage());
```

### Ghosting: cause e rimedi

Cause: waveform incompleta, temperatura bassa, refresh parziali ripetuti, immagine troppo contrastata.

Rimedi:

1. Full refresh periodico.
2. Non aggiornare più di 1 volta ogni 30 s.
3. Lascia il pannello a riposo dopo un refresh (non togliere alimentazione a metà).
4. Evita immagini con testo sottile su aree grandi: il testo nero pieno "sporca" di più.
5. In inverno, tempi più lunghi.

### Deep sleep + partial refresh

Pattern corretto:

```cpp
RTC_DATA_ATTR bool prima_volta = true;

void setup() {
  display.init(115200, true, 2, false);
  if (prima_volta) {
    disegna_tutto_full();          // layout completo
    prima_volta = false;
  } else {
    aggiorna_solo_dati_partial();  // numeri cambiati
  }
  display.hibernate();
  esp_sleep_enable_timer_wakeup(10ULL * 60 * 1000000);
  esp_deep_sleep_start();
}
```

Attenzione: dopo un deep sleep il controller perde la configurazione; `hibernate()` e una corretta init sono essenziali. Se il pannello mostra rumore, manca un full refresh dopo il risveglio.

---

## 7.5 Grafica: fare una UI che si legge

### Regole di leggibilità

- Font minimo 12 px per testo piccolo, 16–24 px per i valori.
- Contrasto alto: nero su bianco. Niente grigi chiari su e-paper (il grigio diventa sporco).
- Margini generosi: 8–16 px.
- Massimo 3 livelli gerarchici: titolo, dato, dettaglio.
- Allinea i numeri a destra o a sinistra in modo coerente.
- Evita sfondi neri pieni: aumentano ghosting e tempo di refresh.

### Font

- Font `FreeSans9pt7b`, `FreeSansBold12pt7b`, `FreeMonoBold` per numeri.
- Font custom: converti TTF con `fontconvert` di Adafruit. Attenzione alla flash: un font grande occupa decine di KB.
- Per cifre che cambiano, usa un font a larghezza fissa (mono), così non "ballano".

### Layout di un pannello dati (esempio 400×300)

```
┌────────────────────────────────────────┐
│  CASA           12:45      ☀ 21.4°C    │  header 40px
├────────────────────────────────────────┤
│   TEMPERATURA                          │
│      21.4 °C          ┌────────────┐   │
│   max 24.1  min 16.8  │  grafico   │   │
│                       └────────────┘   │
├────────────────────────────────────────┤
│  batteria 78%   aggiornato 3 min fa    │  footer 24px
└────────────────────────────────────────┘
```

### Grafici senza librerie pesanti

Un grafico a linea è solo una polilinea:

```cpp
void grafico(int x0, int y0, int w, int h, const float* v, size_t n, float vmin, float vmax) {
  display.drawRect(x0, y0, w, h, GxEPD_BLACK);
  for (size_t i = 1; i < n; ++i) {
    int x1 = x0 + i * w / (n - 1);
    int y1 = y0 + h - (int)((v[i-1] - vmin) / (vmax - vmin) * h);
    int x2 = x0 + (i + 1) * w / (n - 1);
    int y2 = y0 + h - (int)((v[i] - vmin) / (vmax - vmin) * h);
    display.drawLine(x1, y1, x2, y2, GxEPD_BLACK);
  }
}
```

Attenzione a `n` e ai limiti: un valore fuori scala disegna fuori dal riquadro e rovina il refresh parziale.

### Icone

- Disegnale come bitmap 1 bit (XBM) o con primitive.
- Un'icona 24×24 = 72 byte. Dieci icone = 720 byte: niente.
- Evita icone dettagliate: a 1 bit perdono senso.

---

## 7.6 Caso reale: pannello meteo a batteria

**Requisiti:** 4,2" B/N, aggiornamento ogni 10 minuti, batteria 18650, durata > 6 mesi, dati da API meteo.

**Architettura:**

```
wake (timer 10 min)
  → init display (no full refresh)
  → leggi sensore interno (I2C)
  → WiFi on (3–5 s)
  → HTTP GET api meteo + orario NTP
  → WiFi off
  → disegna partial (o full 1 volta all'ora)
  → hibernate display
  → deep sleep
```

**Numeri misurati in un progetto simile:**

| Fase | Tempo | Corrente | Carica |
|------|-------|----------|--------|
| deep sleep | 590 s | 18 µA | 10,6 mC |
| wake + I2C | 0,5 s | 35 mA | 17,5 mC |
| WiFi + HTTP | 4 s | 130 mA | 520 mC |
| partial refresh | 1,2 s | 30 mA | 36 mC |
| **totale** | 600 s | | **0,163 mAh** |

2500 mAh / 0,163 ≈ 15.300 cicli ≈ 106 giorni. Se aggiorni ogni 30 min: 350 giorni.

**Codice essenziale:**

```cpp
void aggiorna() {
  Meteo m = scarica_meteo();
  display.setPartialWindow(0, 0, display.width(), display.height());
  display.firstPage();
  do {
    disegna_header(m);
    disegna_temperatura(m.temp);
    grafico(200, 120, 180, 100, m.storico, 12, m.min, m.max);
    disegna_footer(batteria_percentuale());
  } while (display.nextPage());
}
```

**Errori da evitare:**

1. Chiamare `display.init()` a ogni risveglio senza `hibernate()`: consumo e danni.
2. Fare full refresh ogni volta: 3 s e flash inutili.
3. Non gestire il fallimento del WiFi: senza timeout il dispositivo resta sveglio 60 s.
4. Scrivere sul display mentre BUSY è alto.
5. Usare un LDO con quiescenza alta: 100 µA raddoppiano il consumo medio.

---

## 7.7 Se passi a ESP-IDF

- Usa SPI con DMA: `spi_bus_initialize` con `SPI_DMA_CH_AUTO`.
- Il buffer del pannello va in PSRAM se è grande.
- Il refresh dura secondi: mettilo in un task a priorità bassa e usa una coda di "immagini da mostrare".
- Le API di sleep del pannello (`hibernate`) vanno chiamate prima di `esp_deep_sleep_start()`.
- Il driver deve controllare BUSY con timeout: un pannello guasto non deve bloccare il firmware.

---

## Esercizi

1. Mostra sul tuo display: ora, temperatura, batteria. Misura il tempo di refresh.
2. Aggiorna solo i minuti con partial refresh e verifica il ghosting dopo 50 cicli.
3. Porta il sistema a battery power e misura la durata reale (non stimata).
4. Progetta una schermata per il braccio: angoli, stato, corrente. Aggiornala a 1 Hz.
5. Aggiungi un grafico dei sensori degli ultimi 30 minuti.

---

## Checklist

- [ ] So spiegare la differenza tra full e partial refresh
- [ ] Il mio codice usa BUSY
- [ ] Chiamo `hibernate()` prima del sonno
- [ ] Ho un piano per il ghosting
- [ ] Ho misurato il consumo reale, non stimato
