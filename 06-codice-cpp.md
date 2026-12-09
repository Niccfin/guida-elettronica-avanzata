# Capitolo 6 — Codice C++ professionale per firmware

## Obiettivi

- Scrivere codice che sopravvive a 1000 ore di funzionamento.
- Separare logica, hardware e comunicazione.
- Usare macchine a stati, RAII, interfacce, template con misura.
- Gestire gli errori senza nasconderli.
- Avere un flusso Git e una checklist di revisione.

---

## 6.1 Perché il tuo codice attuale ti rallenta

Sintomi tipici dopo qualche mese di progetto:

- un file `.ino` da 1500 righe;
- variabili globali sparse;
- `delay()` per coordinare le cose;
- la logica del robot dentro `loop()`;
- nessun test, quindi ogni modifica è un azzardo;
- "funziona, non toccarlo".

Il rimedio non è "scrivere più elegante": è **separare le responsabilità**. Tre strati bastano:

```
app/        → logica: cosa deve fare il robot (testabile su PC)
hal/        → hardware: come si parla con pin, bus, display
comm/       → protocolli: pacchetti, seriale, WiFi
main/       → collega i tre, crea i task
```

Regola: **la logica non conosce l'hardware**. Se `calcola_cinematica()` chiama `digitalWrite`, non puoi testarla e non puoi simularla.

---

## 6.2 Regole pratiche di C++ embedded

1. **Niente `new` nei loop.** Alloca all'avvio, riusa buffer.
2. **Niente eccezioni.** Sull'ESP32 sono supportate, ma costano flash e RAM. Usa codici di errore o `std::optional`.
3. **`const` ovunque puoi.** Ti fa trovare errori a compilazione.
4. **`constexpr`** per i valori di configurazione.
5. **`enum class`** invece di `int` per gli stati.
6. **`static`** per le funzioni interne a un file: evita collisioni.
7. **`volatile`** solo per variabili toccate da ISR; meglio `std::atomic` quando serve.
8. **Nomi**: `snake_case` per variabili e funzioni, `PascalCase` per tipi, `kCostante` o `COSTANTE`.
9. **Una responsabilità per file.** 200–400 righe sono un buon limite.
10. **Nessun numero magico.** Tutto con un nome e un commento che spiega il perché.

---

## 6.3 RAII: il pattern che elimina i bug di stato

RAII = la risorsa si acquisisce nel costruttore e si libera nel distruttore. In embedded serve per: lock, pin, bus, timer, alimentazione.

```cpp
class BusLock {
public:
  explicit BusLock(SemaphoreHandle_t m, TickType_t to = pdMS_TO_TICKS(50))
    : m_(m), ok_(xSemaphoreTake(m, to) == pdTRUE) {}
  ~BusLock() { if (ok_) xSemaphoreGive(m_); }
  bool ok() const { return ok_; }
  BusLock(const BusLock&) = delete;
  BusLock& operator=(const BusLock&) = delete;
private:
  SemaphoreHandle_t m_;
  bool ok_;
};

void aggiorna_display() {
  BusLock l(i2c_mutex);
  if (!l.ok()) return;          // nessun percorso senza unlock
  ...
}  // unlock automatico anche con return anticipato
```

Stesso schema per: accensione di un sensore (pin alto nel costruttore, basso nel distruttore), misura di tempo (cronometro), selezione di un chip (CS basso/alto).

---

## 6.4 Macchine a stati: la struttura che ti salva

Un robot è sempre una macchina a stati: IDLE, HOMING, MOVING, HOLDING, FAULT, ESTOP.

### Versione semplice (switch)

```cpp
enum class Stato { Idle, Homing, Moving, Holding, Fault };

void update() {
  switch (stato_) {
    case Stato::Idle:
      if (comando_.muovi) { avvia_movimento(); stato_ = Stato::Moving; }
      break;
    case Stato::Moving:
      if (raggiunto()) stato_ = Stato::Holding;
      else if (errore_) stato_ = Stato::Fault;
      break;
    ...
  }
}
```

Va bene fino a 6–8 stati. Oltre, diventa illeggibile.

### Versione scalabile (tabella di transizioni)

```cpp
struct Transizione {
  Stato da;
  Evento ev;
  Stato a;
  void (*azione)(void*);
};

static const Transizione tabella[] = {
  { Stato::Idle,    Evento::Start,  Stato::Homing,  nullptr },
  { Stato::Homing,  Evento::Done,   Stato::Idle,    nullptr },
  { Stato::Moving,  Evento::Fault,  Stato::Fault,   ferma_motori },
  { Stato::Fault,   Evento::Reset,  Stato::Idle,    azzera_errori },
};
```

Vantaggi: aggiungi stati senza toccare la logica, e puoi testare la tabella su PC.

### Regole

1. Ogni stato ha una **entry action** e una **exit action** chiare.
2. Gli eventi arrivano da una coda, non da variabili globali.
3. `Fault` e `Estop` sono sempre raggiungibili da ogni stato.
4. Le transizioni sono **loggate**: quando il robot fa qualcosa di strano, la storia degli stati spiega tutto.

---

## 6.5 Gestione degli errori

### Codici di errore

```cpp
esp_err_t leggi_imu(float* out);

if (leggi_imu(&a) != ESP_OK) { ... }
```

Regole:

- Controlla **tutti** i ritorni delle funzioni che toccano hardware.
- `ESP_ERROR_CHECK` solo all'avvio, dove un errore è fatale.
- Mai `return;` silenzioso: logga con contesto.

### `std::optional` per "nessun valore"

```cpp
std::optional<float> leggi_temperatura();

if (auto t = leggi_temperatura()) usa(*t);
else log_warn("sensore non pronto");
```

### Timeout e retry

```cpp
for (int tentativo = 0; tentativo < 3; ++tentativo) {
  if (prova() == ESP_OK) break;
  vTaskDelay(pdMS_TO_TICKS(50 << tentativo));   // backoff
}
```

Senza timeout, un guasto hardware diventa un blocco del sistema. Con timeout, diventa un messaggio d'errore.

---

## 6.6 Comunicazione: pacchetti fatti bene

Un protocollo seriale robusto ha sempre:

```
[START 0xAA 0x55][LEN][TYPE][SEQ][PAYLOAD...][CRC16]
```

- **START**: sequenza improbabile nei dati.
- **LEN**: lunghezza massima controllata (es. ≤ 64).
- **SEQ**: per scoprire pacchetti persi.
- **CRC16**: obbligatorio. Un checksum XOR non basta.

Parser a macchina a stati (non `readStringUntil`, che si blocca se il dato non arriva):

```cpp
class Parser {
public:
  enum class Rc { Incompleto, Ok, Errore };
  Rc push(uint8_t b) {
    switch (fase_) {
      case 0: if (b == 0xAA) fase_ = 1; break;
      case 1: if (b == 0x55) fase_ = 2; else fase_ = 0; break;
      case 2: len_ = b; if (len_ > 64) { fase_ = 0; return Rc::Errore; } fase_ = 3; idx_ = 0; break;
      case 3: buf_[idx_++] = b; if (idx_ >= len_) fase_ = 4; break;
      case 4: if (crc_ok(buf_, len_)) { fase_ = 0; return Rc::Ok; } fase_ = 0; return Rc::Errore;
    }
    return Rc::Incompleto;
  }
private:
  uint8_t fase_ = 0, len_ = 0, idx_ = 0, buf_[64] = {};
};
```

Lato PC (Python) usi la stessa struttura: è il capitolo 11.

---

## 6.7 Classi utili: esempi veri

### Servo con limiti e rampa

```cpp
class Servo {  // alias di una classe tua, non la libreria
public:
  Servo(int pin, float min_deg, float max_deg)
    : pin_(pin), min_(min_deg), max_(max_deg) {}

  void begin(uint8_t ch, uint32_t freq_hz) {
    ch_ = ch;
    ledcSetup(ch_, freq_hz, 16);
    ledcAttachPin(pin_, ch_);
  }

  void set_target(float deg) { target_ = clamp(deg); }

  void update(float dt_s) {          // chiamata a 100–200 Hz
    float err = target_ - pos_;
    float step = speed_ * dt_s;      // gradi al secondo
    if (fabs(err) <= step) pos_ = target_;
    else pos_ += (err > 0 ? step : -step);
    write_pulse(pos_);
  }

  float pos() const { return pos_; }

private:
  float clamp(float d) const { return d < min_ ? min_ : (d > max_ ? max_ : d); }
  void write_pulse(float deg) {
    float us = 500.f + deg * (2000.f / 180.f);
    uint32_t duty = (uint32_t)((us / 20000.f) * 65535.f);
    ledcWrite(ch_, duty);
  }
  int pin_, ch_ = 0;
  float min_, max_, pos_ = 0, target_ = 0;
  float speed_ = 60.f;
};
```

Perché è meglio del solito `myservo.write(angolo)` in un loop: limite di corsa, rampa (meno corrente di picco, meno usura), e una sola scrittura per ciclo.

### PID testabile

```cpp
class Pid {
public:
  Pid(float kp, float ki, float kd, float lim) : kp_(kp), ki_(ki), kd_(kd), lim_(lim) {}

  float update(float setpoint, float misura, float dt) {
    float e = setpoint - misura;
    integ_ += e * dt;
    integ_ = clamp(integ_, -lim_, lim_);         // anti-windup
    float d = (e - prev_) / dt;
    prev_ = e;
    float out = kp_ * e + ki_ * integ_ + kd_ * d;
    return clamp(out, -lim_, lim_);
  }

  void reset() { integ_ = 0; prev_ = 0; }

private:
  static float clamp(float v, float lo, float hi) { return v < lo ? lo : (v > hi ? hi : v); }
  float kp_, ki_, kd_, lim_, integ_ = 0, prev_ = 0;
};
```

Questa classe non tocca l'hardware: la testi con un programma sul PC, vedi se oscilla, la simuli con un modello del motore. **Fallo**: è il modo più rapido per capire il controllo.

---

## 6.8 Git e revisione del codice

- Un progetto = un repository. Non "cartella finale2_definitivo".
- Commit piccoli, messaggio al presente: `aggiunge limite di corsa al gomito`.
- Branch per le prove: `feature/ik-analitica`, `fix/jitter-pwm`.
- Tag per le versioni: `v0.3.1`.
- `.gitignore`: build, `.pio`, `sdkconfig.old`, segreti.
- Mai credenziali nel repository, nemmeno in un vecchio commit.

### Checklist di revisione (usala anche su di te)

1. Ogni funzione hardware controlla l'errore di ritorno?
2. Ci sono `delay()` dove servirebbe un task?
3. Ci sono allocazioni dinamiche in un loop?
4. Le variabili condivise tra task sono protette?
5. Gli stati principali loggano le transizioni?
6. I numeri magici hanno un nome?
7. Si può testare la logica senza la scheda?
8. Cosa succede se un sensore non risponde? E se il WiFi cade?
9. Cosa succede all'accensione dopo un reset durante un movimento?
10. C'è un limite fisico di sicurezza (corrente, angolo, tempo)?

---

## 6.9 Test su PC: il moltiplicatore di velocità

Con PlatformIO puoi compilare lo stesso codice per il PC:

```ini
[env:native]
platform = native
build_flags = -std=c++17 -Iinclude
lib_deps = catchorg/Catch2
```

```cpp
#include <catch2/catch_test_macros.hpp>
#include "pid.h"

TEST_CASE("pid converge") {
  Pid p(0.5f, 0.1f, 0.01f, 100.f);
  float y = 0;
  for (int i = 0; i < 1000; ++i) y += p.update(10.f, y, 0.01f) * 0.1f;
  REQUIRE(y > 8.f);
}
```

Senza scheda, senza flash, in 200 ms. Così si sviluppa.

---

## Esercizi

1. Prendi il tuo codice del braccio e separa la cinematica in un file puro. Scrivile un test.
2. Converti il loop principale in macchina a stati con almeno 5 stati.
3. Implementa il parser con CRC16 e testalo con dati corrotti.
4. Sostituisci i `delay()` con task e `vTaskDelayUntil`.
5. Aggiungi il logging delle transizioni e ricostruisci una sessione reale.

---

## Checklist

- [ ] Nessuna logica dentro `loop()`
- [ ] Nessun `new` in un loop
- [ ] Errori sempre controllati
- [ ] Stati espliciti e loggati
- [ ] Logica testabile senza hardware
- [ ] Commit piccoli e leggibili
