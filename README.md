# Guida completa: elettronica, ESP32, codice, Python e AI per robot

Questa guida è scritta per chi ha già una base solida: sai la corrente continua e alternata, sai risolvere i circuiti, conosci Arduino e il C++. L'obiettivo non è ripetere le basi, ma portarti a un livello professionale su cinque fronti:

1. **Elettronica reale** — componenti veri, alimentazione, rumore, protezioni, misure, PCB.
2. **ESP32 al 100%** — tutte le periferiche, FreeRTOS, dual core, risparmio energetico, connettività, OTA, sicurezza.
3. **Codice di qualità** — C++ moderno, macchine a stati, test, Git, architettura del firmware.
4. **Python e AI** — Python da zero a livello utile, PyTorch, reinforcement learning e imitation learning applicati al tuo braccio robotico.
5. **Integrazione** — un sistema vero: PC + ESP32 + sensori + attuatori + AI.

I tuoi due progetti (display e-paper e braccio robotico) sono usati come filo conduttore: ogni capitolo finisce con esercizi e con un "aggancio" al progetto.

---

## Come usare la guida

- Leggi un capitolo e **fai subito** gli esercizi. La lettura da sola non produce abilità.
- Ogni capitolo ha: obiettivi, spiegazione, esempi di codice, errori tipici, esercizi, risorse.
- Le risorse esterne (documenti e video) sono nel capitolo 12. Sono link a fonti ufficiali e a video scelti.
- Tieni un **diario di laboratorio**: data, cosa hai provato, cosa hai misurato, cosa non ha funzionato. È la cosa che distingue chi cresce da chi resta fermo.

## Indice dei capitoli

| # | Capitolo | File |
|---|----------|------|
| 1 | Elettronica avanzata: componenti reali, alimentazione, rumore, protezioni | [01-elettronica-avanzata.md](01-elettronica-avanzata.md) |
| 2 | Strumenti, misure e debug hardware | [02-strumenti-e-misure.md](02-strumenti-e-misure.md) |
| 3 | ESP32: architettura e tutte le periferiche | [03-esp32-hardware.md](03-esp32-hardware.md) |
| 4 | ESP32 software: Arduino core, ESP-IDF, FreeRTOS, memoria, OTA | [04-esp32-software.md](04-esp32-software.md) |
| 5 | ESP32 connettività e potenza: WiFi, MQTT, BLE, ESP-NOW, deep sleep | [05-esp32-connettivita-potenza.md](05-esp32-connettivita-potenza.md) |
| 6 | Codice C++ professionale per firmware | [06-codice-cpp.md](06-codice-cpp.md) |
| 7 | Display e-paper: fisica, driver, grafica, casi reali | [07-e-paper.md](07-e-paper.md) |
| 8 | Braccio robotico: meccanica, motori, cinematica, controllo | [08-braccio-robotico.md](08-braccio-robotico.md) |
| 9 | Python: dal primo script al codice da ingegnere | [09-python.md](09-python.md) |
| 10 | AI per far muovere i robot: ML, PyTorch, RL, imitation learning | [10-ai-robot.md](10-ai-robot.md) |
| 11 | Integrazione e progetti completi | [11-integrazione-progetti.md](11-integrazione-progetti.md) |
| 12 | Risorse: documenti, video, libri, community | [12-risorse.md](12-risorse.md) |

## Percorso consigliato (6 mesi, 8-10 ore a settimana)

**Mese 1 — fondamenta solide e strumenti**
Capitoli 1 e 2. Compra o sistema: multimetro decente, alimentatore da banco, oscilloscopio (anche economico 2 canali 100 MHz). Misura tutto: ripple, rumore, tempi di salita.

**Mese 2 — ESP32 a fondo**
Capitoli 3 e 4. Riscrivi un tuo progetto Arduino con FreeRTOS: un task per i sensori, uno per la logica, uno per la comunicazione. Impara la gestione della memoria.

**Mese 3 — connettività, potenza, e-paper**
Capitoli 5 e 7. Porta il display e-paper a funzionare a batteria per settimane con deep sleep e refresh parziali.

**Mese 4 — codice e robotica**
Capitoli 6 e 8. Aggiungi al braccio robotico una cinematica inversa funzionante e un controllo PID.

**Mese 5 — Python**
Capitolo 9. Scrivi l'app Python che parla con l'ESP32 via seriale o WiFi e comanda il braccio.

**Mese 6 — AI**
Capitolo 10. Addestra un primo agente in simulazione (panda-gym o PyBullet) e poi un modello di imitation learning sui tuoi dati reali.

---

## Regole d'oro

1. **Misura, non indovinare.** Ogni ipotesi va verificata con uno strumento.
2. **Un cambiamento alla volta.** Se cambi tre cose e funziona, non sai perché.
3. **Prima l'alimentazione.** Il 70% dei guasti misteriosi è alimentazione o massa.
4. **Documenta mentre lavori.** Il "io me lo ricordo" è una bugia.
5. **Il codice si legge più di quanto si scrive.** Scrivi per il te 6 mesi dopo.
6. **La simulazione è gratis, il robot vero si rompe.** Prova prima in simulazione.

---

Licenza: uso personale e didattico. Le fonti esterne restano dei rispettivi autori; i link sono nel capitolo 12.
