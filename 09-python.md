# Capitolo 9 — Python: dal primo script al codice da ingegnere

## Obiettivi

- Scrivere Python corretto, tipizzato e testato.
- Usare l'ecosistema scientifico: NumPy, SciPy, Matplotlib, Pandas.
- Parlare con l'ESP32 da Python (seriale, socket, WebSocket, MQTT).
- Strutturare un progetto che non diventi un file unico da 2000 righe.

Perché Python: è la lingua di AI, analisi dati, prototipazione, ROS e strumenti di laboratorio. Il firmware resta in C++; Python è il cervello esterno.

---

## 9.1 Ambiente: il primo errore da evitare

Non installare pacchetti nel Python di sistema. Crea un ambiente per ogni progetto.

```bash
# opzione moderna e veloce
uv venv
source .venv/bin/activate
uv pip install numpy pyserial matplotlib

# oppure classico
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Su Windows: `.venv\Scripts\activate`.

Regole:

- Un ambiente per progetto.
- `requirements.txt` o `pyproject.toml` sempre aggiornato.
- Python 3.11+ (type hint moderni, prestazioni migliori).
- Strumenti: `ruff` (lint + format), `mypy` (tipi), `pytest` (test).

```bash
ruff check . && ruff format .
mypy robot/
pytest -q
```

---

## 9.2 Il linguaggio: le cose che contano davvero

### Tipi e typing

```python
def media(valori: list[float]) -> float:
    if not valori:
        raise ValueError("lista vuota")
    return sum(valori) / len(valori)
```

I type hint non cambiano l'esecuzione: documentano e permettono a mypy di trovare errori prima di eseguire. Su un progetto di robotica sono oro.

### Strutture dati

```python
posa = {"x": 0.2, "y": 0.1, "z": 0.3}
angoli = [0.0, 45.0, -30.0, 0.0]
target = {"base": 90, "spalla": 45, "gomito": -30}   # dict = mappa nome→valore
```

### Dataclass: il modo giusto per i dati strutturati

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Posa:
    x: float
    y: float
    z: float

@dataclass
class Comando:
    seq: int
    angoli: tuple[float, ...]
    velocita: float = 1.0
```

`frozen=True` rende l'oggetto immutabile: se una funzione "cambia" la posa, ottieni un errore invece di un bug silenzioso.

### Funzioni pure e composizione

```python
def da_gradi_a_rad(deg: float) -> float:
    return deg * 3.141592653589793 / 180.0

def limita(v: float, lo: float, hi: float) -> float:
    return max(lo, min(hi, v))
```

Funzioni piccole, senza stato, facili da testare.

### Errori gestiti, non nascosti

```python
class ErroreRobot(Exception):
    pass

def invia(comando: Comando) -> None:
    if len(comando.angoli) != 4:
        raise ErroreRobot(f"attesi 4 angoli, ricevuti {len(comando.angoli)}")
```

`try/except` specifico, mai `except:` nudo.

### Context manager

```python
with open("log.csv", "w") as f:
    f.write("t,angolo\n")
```

Chiude il file anche se c'è un'eccezione. Stesso schema per seriale, socket, connessioni.

### Comprendenti e generatori

```python
quadrati = [x*x for x in range(10)]
pari = (x for x in range(1_000_000) if x % 2 == 0)   # pigro, non occupa RAM
```

### argparse: script usabili da terminale

```python
import argparse

p = argparse.ArgumentParser(description="Comanda il braccio")
p.add_argument("--porta", default="/dev/ttyUSB0")
p.add_argument("--angolo", type=float, required=True)
args = p.parse_args()
```

---

## 9.3 File, JSON, CSV, logging

```python
import json, logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("robot")

config = json.loads(open("config.json").read())
log.info("config caricata: %s", config["porta"])
```

Non usare `print` nei programmi veri: `logging` ha livelli, timestamp e può scrivere su file.

Salvataggio dati di una sessione:

```python
import csv, time

with open(f"sessione_{int(time.time())}.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["t", "target", "misura", "errore"])
    # nel loop: w.writerow([t, target, misura, errore])
```

---

## 9.4 NumPy: il calcolo che serve alla robotica

```python
import numpy as np

theta = np.array([0.1, 0.2, 0.3])
J = np.array([[1, 0, 0], [0, 1, 0], [0, 0, 1]])   # Jacobiano
dq = np.linalg.inv(J) @ np.array([0.01, 0.0, 0.0])
print(np.rad2deg(theta), dq)
```

Cose che userai sempre:

- `np.deg2rad`, `np.clip`, `np.interp` (interpolazione tra punti)
- `np.linalg.inv`, `np.linalg.pinv`, `np.linalg.norm`
- `np.sin`, `np.cos`, `np.arctan2` su array
- `np.linspace` per campionare traiettorie

Esempio: traiettoria lineare di 50 punti tra due posizioni

```python
t = np.linspace(0, 1, 50)
xs = np.interp(t, [0, 1], [0.1, 0.3])
ys = np.interp(t, [0, 1], [0.2, 0.25])
```

### SciPy: ottimizzazione e filtri

```python
from scipy.optimize import minimize
from scipy.signal import butter, filtfilt

# IK numerica: minimizza la distanza tra FK(q) e target
def costo(q):
    x, y = fk(q)
    return (x - tx)**2 + (y - ty)**2

res = minimize(costo, x0=[0, 0], bounds=[(-3, 3), (-3, 3)])

# filtro passa-basso su un segnale rumoroso
b, a = butter(2, 0.1)
segnale_filtrato = filtfilt(b, a, segnale)
```

---

## 9.5 Matplotlib: vedere i dati (e capire i bug)

```python
import matplotlib.pyplot as plt

t = np.arange(len(target)) * 0.01
plt.figure(figsize=(8, 4))
plt.plot(t, target, label="target")
plt.plot(t, misura, label="misura")
plt.plot(t, errore, label="errore", linestyle="--")
plt.xlabel("tempo [s]")
plt.ylabel("angolo [gradi]")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("risposta.png", dpi=150)
plt.show()
```

Un grafico di risposta al gradino ti dice Kp, overshoot, tempo di assestamento **meglio di dieci prove a caso**. Fallo sempre dopo una taratura.

---

## 9.6 Parlare con l'ESP32

### Seriale (pyserial)

```python
import serial, time

with serial.Serial("/dev/ttyUSB0", 115200, timeout=1) as ser:
    ser.reset_input_buffer()
    ser.write(b"STATUS\n")
    for _ in range(10):
        linea = ser.readline().decode(errors="replace").strip()
        if linea:
            print(linea)
```

Attenzione: aprire la seriale fa resettare l'ESP32 (DTR/RTS). Aspetta 2 s dopo l'apertura.

### Protocollo binario con CRC16

```python
import struct

def crc16(data: bytes) -> int:
    crc = 0xFFFF
    for b in data:
        crc ^= b << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) & 0xFFFF if crc & 0x8000 else (crc << 1) & 0xFFFF
    return crc

def pacchetto(tipo: int, seq: int, payload: bytes) -> bytes:
    corpo = bytes([len(payload) + 2, tipo, seq & 0xFF]) + payload
    return b"\xAA\x55" + corpo + struct.pack("<H", crc16(corpo))
```

### Socket TCP e WebSocket

```python
import socket

with socket.create_connection(("192.168.1.50", 5000), timeout=3) as s:
    s.sendall(b"MOVE 90 45 -30 0\n")
    print(s.recv(256))
```

```python
# websocket-client
from websocket import create_connection
ws = create_connection("ws://192.168.1.50:81/")
ws.send('{"j":[90,45,-30,0]}')
print(ws.recv())
```

### MQTT

```python
import paho.mqtt.client as mqtt

c = mqtt.Client()
c.connect("192.168.1.10", 1883)
c.subscribe("robot/braccio/stato")
c.on_message = lambda cl, ud, msg: print(msg.topic, msg.payload.decode())
c.loop_forever()
```

---

## 9.7 Async e concorrenza (quando serve)

Con `asyncio` puoi leggere la seriale e servire un'interfaccia web nello stesso programma:

```python
import asyncio, websockets

async def leggi_seriale(): ...
async def server_ws(ws):
    async for msg in ws:
        print(msg)

async def main():
    await asyncio.gather(
        leggi_seriale(),
        websockets.serve(server_ws, "0.0.0.0", 8765),
    )

asyncio.run(main())
```

Regola: `asyncio` per I/O concorrente (rete, seriale, più dispositivi), thread per codice bloccante semplice, multiprocessing per calcolo pesante.

---

## 9.8 Struttura di un progetto Python serio

```
robot-pc/
├── pyproject.toml
├── README.md
├── src/robot/
│   ├── __init__.py
│   ├── protocollo.py     # pacchetti, CRC
│   ├── seriale.py        # trasporto
│   ├── cinematica.py     # FK/IK pure
│   ├── controller.py     # logica
│   └── cli.py            # interfaccia
└── tests/
    ├── test_protocollo.py
    └── test_cinematica.py
```

```python
# tests/test_cinematica.py
import pytest
from robot.cinematica import ik2, fk2

def test_andata_ritorno():
    for x, y in [(0.2, 0.1), (0.1, 0.25), (0.15, 0.0)]:
        t1, t2 = ik2(0.3, 0.25, x, y, gomito_su=True)
        px, py = fk2(0.3, 0.25, t1, t2)
        assert px == pytest.approx(x, abs=1e-6)
        assert py == pytest.approx(y, abs=1e-6)
```

Test così trovano errori di segno e di unità in pochi secondi.

---

## 9.9 Programma completo: teleoperazione + registrazione

```python
import time, csv, serial

def main():
    ser = serial.Serial("/dev/ttyUSB0", 115200, timeout=0.1)
    time.sleep(2)
    with open("traiettoria.csv", "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["t", "a0", "a1", "a2", "a3"])
        t0 = time.time()
        for i in range(600):          # 600 campioni a 20 Hz = 30 s
            angoli = [90, 45, -30 + 0.1 * i, 0]
            riga = f"MOVE {' '.join(str(a) for a in angoli)}\n"
            ser.write(riga.encode())
            w.writerow([round(time.time() - t0, 3)] + angoli)
            time.sleep(0.05)

if __name__ == "__main__":
    main()
```

Questo dataset è anche il punto di partenza per l'imitation learning (capitolo 10).

---

## Esercizi

1. Riscrivi uno script esistente con type hint e dataclass.
2. Aggiungi logging e gestione degli errori alla comunicazione seriale.
3. Leggi 10 secondi di dati dal braccio, salvali in CSV e mostra un grafico.
4. Implementa il CRC16 in Python e verifica che coincida con quello del firmware.
5. Scrivi test per FK/IK e per il parser: rompi apposta i dati e verifica che vengano rifiutati.
6. Crea un CLI con argparse che accetta posa target e velocità.

---

## Checklist

- [ ] Uso un ambiente virtuale per ogni progetto
- [ ] Ho type hint e ruff/mypy configurati
- [ ] So comunicare con l'ESP32 via seriale e via rete
- [ ] Salvo i dati in modo strutturato
- [ ] Ho test automatici per la matematica
