# Capitolo 11 — Integrazione: un sistema vero, non pezzi separati

## Obiettivi

- Progettare l'architettura di un sistema PC + ESP32 + sensori + attuatori.
- Definire un protocollo di comunicazione che non ti tradisca.
- Avere telemetria, log e un modo per capire cosa è successo.
- Portare a termine tre progetti completi, con criteri di "fatto".

---

## 11.1 Architettura di riferimento

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│ PC / Raspberry Pi            │        │ ESP32-S3                     │
│                              │        │                              │
│ - Python: AI, visione        │  USB   │ - Controllo motori 200 Hz    │
│ - pianificazione             │◄──────►│ - lettura encoder            │
│ - dashboard                  │  WiFi  │ - sicurezza, watchdog        │
│ - log e dataset              │        │ - e-paper (stato)            │
└──────────────────────────────┘        └──────────────────────────────┘
                                                  │
                                     ┌────────────┴────────────┐
                                     │ Driver motori, sensori  │
                                     └─────────────────────────┘
```

Principio fondamentale: **il controllo in tempo reale sta sull'ESP32, il pensiero sta sul PC**. Se il PC si blocca, il robot deve fermarsi in modo sicuro, non impazzire.

### Divisione delle responsabilità

| Funzione | Dove | Frequenza |
|----------|------|-----------|
| Lettura encoder | ESP32 (PCNT) | continua |
| PID di giunto | ESP32 | 200–500 Hz |
| Limiti e estop | ESP32 | ogni ciclo |
| Pianificazione traiettoria | PC | 10–50 Hz |
| AI / visione | PC | 5–30 Hz |
| Log e dataset | PC | 20–50 Hz |
| Interfaccia utente | PC o telefono | 1–10 Hz |

---

## 11.2 Il protocollo che userai davvero

Testo per iniziare, binario quando serve banda.

### Versione testuale (leggibile, ottima per il debug)

```
PC → ESP32:
  MOVE 90.0 45.0 -30.0 0.0 0.8     # angoli + velocità (0..1)
  HOME
  STOP
  STATUS
  SET kp_spalla 1.2

ESP32 → PC:
  OK MOVE 1234                     # 1234 = seq
  ERR 12 fuori_limite
  ST 90.1 45.2 -29.8 0.0 0.0 0.42 # posizione + corrente
  EVT estop
```

Regole:

1. Ogni comando ha una risposta, sempre, anche in errore.
2. Un numero di sequenza permette di accoppiare comando e risposta.
3. Timeout di 500 ms: se non arriva risposta, il comando è perso.
4. Nessuna risposta = problema, non "forse è andata".

### Versione binaria (quando il testo non basta)

```
AA 55 | LEN | TYPE | SEQ | PAYLOAD | CRC16
```

- `LEN` massimo 64, controllato.
- `CRC16-CCITT`, lo stesso su entrambi i lati.
- `TYPE`: 0x01 MOVE, 0x02 STATUS, 0x03 ESTOP, 0x04 LOG.

Un pacchetto MOVE può contenere 4 float (16 byte) invece di 20 caratteri: utile a 100 Hz.

---

## 11.3 Firmware lato ESP32 (struttura)

```
main.cpp
 ├── crea code: cmd_queue (PC→firmware), telem_queue (firmware→PC)
 ├── task_comms   (core 0, prio 4)  → parse comandi, invia telemetria
 ├── task_control (core 1, prio 12) → PID, limiti, sicurezza, 200 Hz
 ├── task_display (core 0, prio 2)  → e-paper, 1 Hz
 └── task_monitor (core 0, prio 3)  → heap, temperatura, watchdog
```

Punti chiave:

- Il task di controllo **non fa I/O lento**: niente WiFi, niente display, niente log lunghi.
- La telemetria si accoda; se la coda è piena, si scarta il dato vecchio, non si blocca il controllo.
- `STOP` ed `ESTOP` hanno priorità assoluta: controllati all'inizio del ciclo.
- Se non arrivano comandi per 500 ms: il braccio mantiene la posizione (o si ferma, decidi tu e documentalo).

---

## 11.4 Lato PC: la classe di trasporto

```python
import serial, time, threading

class Braccio:
    def __init__(self, porta: str):
        self.ser = serial.Serial(porta, 115200, timeout=0.1)
        time.sleep(2)
        self.seq = 0
        self._lock = threading.Lock()

    def comando(self, testo: str, attesa: float = 1.0) -> str:
        self.seq += 1
        with self._lock:
            self.ser.reset_input_buffer()
            self.ser.write((testo + "\n").encode())
            t0 = time.time()
            while time.time() - t0 < attesa:
                linea = self.ser.readline().decode(errors="replace").strip()
                if linea.startswith(("OK", "ERR")):
                    return linea
        raise TimeoutError(f"nessuna risposta a {testo!r}")

    def muovi(self, angoli: list[float], velocita: float = 0.5):
        if len(angoli) != 4:
            raise ValueError("servono 4 angoli")
        cmd = "MOVE " + " ".join(f"{a:.2f}" for a in angoli) + f" {velocita:.2f}"
        return self.comando(cmd)
```

Questa classe è il punto unico di contatto: se cambi trasporto (seriale → WiFi), cambi solo qui.

---

## 11.5 Telemetria e dashboard

Minimo indispensabile per capire un robot:

- posizione comando contro posizione misurata (per giunto);
- errore e uscita del PID;
- corrente o duty cycle;
- stato della macchina a stati;
- temperatura, heap libero, RSSI WiFi;
- timestamp monotono.

Con questi dati puoi rispondere a quasi tutte le domande.

### Visualizzazione veloce

```python
import matplotlib.pyplot as plt
from collections import deque

storico = {k: deque(maxlen=500) for k in ("t", "cmd", "pos", "out")}

def aggiorna(d):
    for k in storico:
        storico[k].append(d[k])

# alla fine
plt.plot(storico["t"], storico["cmd"], label="comando")
plt.plot(storico["t"], storico["pos"], label="misura")
plt.legend(); plt.grid(True); plt.show()
```

### Dashboard web minima

Un `FastAPI` + una pagina con `fetch("/stato")` ogni 250 ms è sufficiente per un controllo remoto. Non serve React.

```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/stato")
def stato():
    return {"pos": braccio.ultima_posizione(), "stato": braccio.stato()}

@app.post("/muovi")
def muovi(a: list[float], v: float = 0.5):
    return {"esito": braccio.muovi(a, v)}
```

---

## 11.6 Log e analisi post-mortem

Quando succede qualcosa di strano, l'unica cosa che ti salva è il log.

- Formato: CSV o JSON Lines, con timestamp monotono.
- Livelli: sempre ERROR e WARN, INFO per eventi di stato, DEBUG solo su richiesta.
- Buffer circolare sul dispositivo (ultime 200 righe) scaricabile via comando.
- Un file per sessione, con versione firmware e hash del codice.

```
2026-12-09T18:20:31.412Z,CTRL,MOVE,seq=421,tgt=[90,45,-30,0],vel=0.8
2026-12-09T18:20:31.980Z,CTRL,ERR,seq=421,code=12,msg=fuori_limite
```

---

## 11.7 Progetto 1 — Cruscotto e-paper (2 settimane)

**Criterio di fatto:** il display si aggiorna ogni 10 minuti, mostra ora/temperatura/batteria, dura più di 30 giorni con una 18650.

Fasi:

1. Display acceso e testo statico.
2. Sensore I2C + orologio NTP.
3. Deep sleep e refresh parziale.
4. Misura del consumo e ottimizzazione.
5. Case stampato in 3D e montaggio.

Cosa impari: SPI, driver, layout, gestione energia, OTA.

---

## 11.8 Progetto 2 — Braccio controllato dal PC (4 settimane)

**Criterio di fatto:** riceve una posa, la raggiunge in 2 s con errore < 2°, torna a home, si ferma in sicurezza se perde il comando.

Fasi:

1. Un giunto con encoder e PID.
2. Quattro giunti con limiti e homing.
3. Protocollo testuale + libreria Python.
4. IK e traiettorie fluide.
5. Telemetria e grafico di risposta.
6. Estop hardware.

Cosa impari: controllo, comunicazione, sicurezza, integrazione.

---

## 11.9 Progetto 3 — Pick and place con AI (6–8 settimane)

**Criterio di fatto:** riconosce un oggetto, lo afferra, lo sposta in una zona target, con successo > 70% su 20 tentativi.

Fasi:

1. Visione: camera fissa, rilevamento posizione (soglia di colore o YOLO piccolo).
2. IK verso l'oggetto + discesa verticale.
3. Pinza con sensore di contatto.
4. Registrazione di 50 episodi e imitation learning.
5. Confronto: pipeline classica contro policy appresa.
6. Valutazione statistica e miglioramento.

Cosa impari: visione, dataset, training, valutazione, sim-to-real.

---

## 11.10 Come documentare (e perché ti serve)

Per ogni progetto tieni:

- `README.md`: cosa fa, come si compila, come si usa.
- `docs/architettura.md`: schema a blocchi, protocollo, pinout.
- `CHANGELOG.md`: cosa è cambiato e quando.
- `docs/misure.md`: tabelle di consumo, ripple, tempi.
- Foto e video dei test.

Il pinout è la cosa che dimentichi sempre e ti fa perdere un pomeriggio. Scrivilo subito.

---

## 11.11 Quando chiedere aiuto (e come)

Un buon messaggio di aiuto contiene:

1. Cosa vuoi ottenere.
2. Cosa hai fatto (codice minimo riproducibile).
3. Cosa ti aspettavi.
4. Cosa succede davvero (log, misura, foto).
5. Cosa hai già provato.

Senza questi cinque punti, nessuno può aiutarti — e tu stesso non capirai il problema.

---

## 11.12 Piano di 12 mesi (versione lunga)

| Mese | Focus | Risultato atteso |
|------|-------|------------------|
| 1 | Elettronica + strumenti | Banco attrezzato, misure fatte, alimentazione del robot sistemata |
| 2 | ESP32 periferiche | Ogni periferica usata almeno una volta |
| 3 | FreeRTOS + memoria | Firmware multitask stabile per 24 h |
| 4 | Connettività | Controllo remoto via WiFi/ESP-NOW |
| 5 | E-paper | Cruscotto a batteria funzionante |
| 6 | C++ e architettura | Logica separata e testata |
| 7 | Cinematica | FK/IK + traiettorie fluide |
| 8 | Controllo | PID tarato, risposta documentata |
| 9 | Python | Libreria PC completa |
| 10 | Simulazione | Primo agente RL in panda-gym |
| 11 | Imitation learning | Policy su compito reale |
| 12 | Integrazione | Sistema completo e documentato |

Se un mese slitta, va bene: l'importante è non saltare i test.

---

## Checklist finale del sistema

- [ ] Schema elettrico e pinout scritti
- [ ] Alimentazione dimensionata e misurata
- [ ] Firmware con task, code, watchdog
- [ ] Protocollo con CRC e timeout
- [ ] Limiti, homing, estop
- [ ] Telemetria e log
- [ ] Libreria Python con test
- [ ] Documentazione aggiornata
- [ ] Il sistema si riprende da un reset senza intervento
