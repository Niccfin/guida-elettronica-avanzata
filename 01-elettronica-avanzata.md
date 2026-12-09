# Capitolo 1 — Elettronica avanzata: componenti reali, alimentazione, rumore, protezioni

## Obiettivi

Alla fine del capitolo sai:

- scegliere un componente reale (non ideale) e sapere perché può bruciarsi;
- progettare una catena di alimentazione stabile per un sistema misto (motori + digitale);
- tenere il rumore fuori dai segnali e dalle misure;
- proteggere ingressi, uscite e alimentazione;
- calcolare dissipazioni e temperature, e capire quando un componente è a rischio.

---

## 1.1 Cosa ti manca davvero (e cosa no)

Sai già risolvere reti in continua e in alternata: questo è il 20% del lavoro reale. Il restante 80% è:

| Argomento | Perché conta nel tuo progetto |
|-----------|-------------------------------|
| Comportamento non ideale dei componenti | Un MOSFET che sembrava ok scalda e brucia |
| Alimentazione e distribuzione | Reset casuali dell'ESP32 quando il servo parte |
| Rumore, masse, accoppiamenti | ADC che legge valori ballerini |
| Protezioni | Ingressi che muoiono al primo contatto |
| Termica | Regolatore lineare che si spegne da solo |
| Tolleranze e derating | Il progetto funziona a 20 °C e non a 60 °C |

**Test di padronanza.** Se non sai rispondere a queste, il capitolo ti serve:

1. Qual è la differenza tra la corrente di gate di un BJT e la carica di gate di un MOSFET?
2. Perché un condensatore ceramico X7R da 10 µF perde metà capacità a 5 V di polarizzazione?
3. Perché un servo da 2 A crea un disturbo che fa resetare un ESP32?
4. Perché un partitore resistivo non va bene per misurare una batteria LiPo con l'ADC dell'ESP32?

---

## 1.2 Componenti reali: schede pratiche

### Resistori

- Tolleranza: 1% (film metallico) per partitori e riferimenti, 5% per pull-up e LED.
- Potenza: calcola sempre `P = V²/R` e `P = I²R`. Un resistore da 1/4 W usato a 0,2 W scalda: deroga al 50%.
- Coefficiente di temperatura: 100 ppm/°C significa 1% ogni 100 °C. Per un partitore di misura conta.
- NTC/PTC: sensori o protezioni. Un NTC 10k B=3950 è la scelta classica per la temperatura.
- Shunt: per misurare corrente usa resistori da 0,01–0,1 Ω, 1%, a 4 terminali (Kelvin) se puoi.

### Condensatori

| Tipo | Usa per | Attenzione |
|------|---------|------------|
| Ceramico C0G/NP0 | filtri, oscillatori, timing | capacità piccole, costoso |
| Ceramico X7R/X5R | decoupling | perde capacità con tensione e temperatura, microfonico |
| Elettrolitico | riserva di energia, bassa frequenza | ESR alto, vita limitata, polarità |
| Tantalio | compatto | esplode se invertito o sovratensione: deroga al 50% |
| Film | filtri audio, snubber | grande |

Regola pratica: **due condensatori in parallelo su ogni alimentazione** — 100 nF ceramico vicino al pin e 10 µF come riserva locale. Per i motori, aggiungi 100–470 µF elettrolitico.

### Induttori

- Non superare la corrente di saturazione: oltre, l'induttanza crolla e la corrente esplode.
- La resistenza in continua (DCR) crea caduta e calore.
- Per i convertitori buck, scegli il valore in base alla frequenza e alla corrente di ripple.

### Diodi

- **1N4148**: segnale veloce, 100 mA.
- **1N4007**: lento, 1 A, solo per raddrizzamento a 50 Hz.
- **Schottky (1N5819, SS34)**: bassa caduta, veloce: protezione e flyback su carichi induttivi.
- **Zener**: regolazione grossolana e clamp. Calcola la potenza.
- **TVS**: protezione ESD e transitori. Scegli la tensione di standoff sopra la tensione di lavoro.
- **LED**: sempre con resistenza o driver a corrente costante; la curva V-I è ripida.

**Diodo di ricircolo**: ogni carico induttivo (relè, solenoide, motore DC, elettrovalvola) deve avere un diodo in antiparallelo. Senza, il picco di tensione distrugge il transistor e disturba la logica.

### BJT

- Tre regioni: interdizione, attiva, saturazione. Come interruttore usa la saturazione: `Ib ≈ Ic / 10`.
- `Vce(sat)` 0,2–0,3 V: a 1 A sono 200–300 mW di calore.
- `hFE` varia con corrente e temperatura: non progettare sul valore tipico.

### MOSFET (il componente che fa la differenza)

Parametri che contano davvero:

- **Vgs(th)**: tensione di soglia. Con logica 3,3 V ti serve un MOSFET **logic level** con Vgs(th) massimo 1–1,5 V.
- **Rds(on)**: resistenza in conduzione. La potenza dissipata è `P = I² · Rds(on) · D` (D = duty cycle).
- **Qg (gate charge)**: determina la corrente che il driver deve dare. Un MOSFET da 60 nC e 10 kHz richiede `I = Qg · f = 0,6 mA` in media, ma picchi molto più alti: serve un driver o almeno una resistenza di gate e un transistor di pull-down.
- **Diodo body**: sempre presente. In un ponte H serve gestire il recupero di energia.
- **Canale N o P**: il canale N è più efficiente; per il lato alto serve un gate driver con pompa di carica o un bootstrap.

Esempio: motore 12 V, 2 A, MOSFET con Rds(on) = 20 mΩ. Dissipazione = 4 · 0,02 = 80 mW. Bene. Con un MOSFET non logic level da 100 mΩ e Vgs(th) 3 V, a 3,3 V di gate potrebbe stare in zona lineare: 4 W e fumo.

### Optoisolatori e relè

- Optoisolatore: separa masse, protegge la logica. Calcola `R = (Vlogica − Vf) / If`.
- Relè: lento (5–20 ms), rimbalza, consuma bobina. Per uso frequente usa MOSFET o SSR.
- SSR: silenzioso, veloce, ma ha caduta e dispersione termica.

---

## 1.3 Alimentazione: la parte che decide se il progetto vive

### Catena tipica di un robot con ESP32

```
USB-C 5V ──► caricatore LiPo ──► batteria 3,7V ──► boost/buck 5V ──► servo
                        │
                        └──► LDO/buck 3,3V ──► ESP32, sensori, e-paper
```

### LDO contro buck

| | LDO (AMS1117, MCP1700) | Buck (MP1584, TPS5430) |
|---|---|---|
| Efficienza | Vout/Vin | 85–95% |
| Calore | alto se Vin >> Vout | basso |
| Ripple | quasi zero | decine di mV a 100 kHz+ |
| Costo | bassissimo | basso |
| Quando usarlo | correnti piccole, sensori analogici | motori, batterie, alte correnti |

Calcolo dissipazione LDO: `P = (Vin − Vout) · I`. Da 12 V a 3,3 V con 300 mA: 2,6 W. Troppo per un SOT-223. Serve buck.

### Buck: cosa controllare

1. Corrente massima reale (non quella pubblicitaria: spesso è di picco).
2. Ripple a carico pieno: misura con oscilloscopio, sonda corta.
3. Frequenza di commutazione: se cade nella banda del tuo ADC o dell'e-paper, hai problemi.
4. Layout: induttore vicino al chip, loop di commutazione corto, piano di massa sotto.

### Batterie

- LiPo/Li-ion: 3,0–4,2 V per cella. Mai sotto 3,0 V, mai sopra 4,2 V.
- **BMS** obbligatorio: protegge da sovraccarica, sovrascarica, corto. Non è un caricatore.
- Caricatore dedicato (TP4056, MCP73831, BQ24075) con controllo di corrente.
- C-rate: una cella 2000 mAh a 1C dà 2 A. Due servi da 2 A in stallo superano la cella: serve attenzione o condensatori.
- USB-C PD: per 12–20 V serve un chip PD (CH224K, IP2721) e negoziazione. Non improvvisare.

### Regola pratica di dimensionamento

Somma le correnti di picco (servo in stallo, motori all'avvio, WiFi al massimo) e moltiplica per **1,5**. Quella è la corrente che l'alimentatore deve dare *in transitorio*. Aggiungi capacità (470–1000 µF) e un diodo di blocco verso la parte logica se serve.

---

## 1.4 Rumore, masse e integrità del segnale

### Decoupling

- 100 nF su ogni pin di alimentazione del microcontrollore, il più vicino possibile.
- 10 µF per ogni gruppo di pin.
- Ferrite bead tra alimentazione digitale rumorosa e analogica (con attenzione alla risonanza).

### Masse

- **Massa a stella** quando hai correnti grandi e segnali piccoli: la corrente dei motori non deve passare sotto l'ADC.
- **Piano di massa** sul PCB: meglio un piano unico con partizione attenta che due piani tagliati male.
- Ground loop: due punti di massa a potenziale diverso creano corrente nel segnale. Soluzione: un solo riferimento, o isolamento.

### Pull-up e pull-down

- I2C: 4,7 kΩ a 3,3 V (2,2 kΩ a 400 kHz con bus corto). Troppo alti = fronti lenti; troppo bassi = corrente inutile.
- Pulsanti: pull-up interno 45 kΩ, debounce RC 10 kΩ + 100 nF (τ = 1 ms) più debounce software 20–50 ms.
- Linee di reset e boot: attenzione, un condensatore sbagliato blocca l'ESP32 in bootloader.

### Livelli logici

- 3,3 V contro 5 V: un ingresso 5 V su un pin 3,3 V può danneggiarlo (o degradarlo lentamente).
- Level shifter: BSS138 per I2C, 74LVC1T45 per segnali veloci, partitore per segnali lenti unidirezionali.
- Uscita 3,3 V verso ingresso 5 V: spesso funziona (soglia 0,3·Vcc = 1,5 V), ma non è garantito: verifica la datasheet.

### Segnali veloci

- SPI a 20–40 MHz: fili corti, ritorno di massa, niente breadboard.
- Ringing: resistenza serie 22–47 Ω sull'uscita del clock.
- Cavi lunghi: attenzione a capacità e riflessioni; per I2C oltre 50 cm serve buffer.

---

## 1.5 Protezioni: le cinque che salvano il progetto

1. **Inversione di polarità**: MOSFET P in serie o diodo Schottky (accetti la caduta).
2. **Sovratensione**: TVS + fusibile; in auto, TVS da 24–36 V.
3. **Sovracorrente**: fusibile o PTC resettabile; ePuse per protezioni elettroniche.
4. **ESD**: TVS sui connettori esposti, resistenze serie 100 Ω sui pin di ingresso.
5. **Carichi induttivi**: diodo flyback, snubber RC, o driver con diodi interni.

Schema mentale: **ogni filo che esce dalla scheda è una porta d'ingresso per il guasto**.

---

## 1.6 Termica e affidabilità

- `Tj = Ta + P · Rth(ja)`. Con Rth(ja) = 60 °C/W e 1 W, in aria ferma hai +60 °C: da 25 °C arrivi a 85 °C.
- Deroga: condensatori elettrolitici all'80% della tensione, resistori al 50% della potenza, MOSFET al 70% della corrente.
- La vita di un elettrolitico dimezza ogni +10 °C. Tienilo lontano dai regolatori.
- Saldature: una giunzione fredda è un resistore che cambia valore. Riscaldala bene, usa flussante.

---

## 1.7 Aggancio ai tuoi progetti

**E-paper.** Il display consuma poco in mantenimento, ma il refresh ha picchi di 20–40 mA. Con deep sleep, il consumo medio dipende quasi solo dal tempo di wake e dal WiFi. Un LDO da 3,3 V con quiescenza 1 µA è meglio di un buck che consuma 50 µA.

**Braccio robotico.** I servi sono il tuo nemico elettrico: corrente impulsiva, rumore, ritorno di massa. Alimentali da un ramo separato con capacità locale e cavo di massa dedicato. Il segnale PWM dell'ESP32 va bene (3,3 V accettato dalla maggior parte dei servi), ma la massa del servo e quella della logica devono incontrarsi in un solo punto.

---

## Errori tipici

1. Alimentare servi da 5 V con l'ESP32: brownout e reset.
2. Dimenticare le masse comuni tra alimentatore e scheda.
3. Usare un MOSFET non logic level con 3,3 V di gate.
4. Mettere un condensatore da 10 µF su una linea di reset pensando di "stabilizzare".
5. Misurare con la sonda dell'oscilloscopio collegata alla massa sbagliata (e creare un corto).
6. Sottovalutare il picco di corrente all'avvio dei motori.

---

## Esercizi

1. Disegna la catena di alimentazione del tuo braccio: batteria, protezione, buck 5 V per servi, LDO 3,3 V per ESP32. Calcola la corrente massima e la dissipazione di ogni stadio.
2. Misura il ripple di un alimentatore USB con l'oscilloscopio (sonda 10x, molla di massa). Confrontalo con quello di un buck economico.
3. Prendi un MOSFET che hai in casa: cerca Vgs(th), Rds(on) e Qg nella datasheet. Calcola la dissipazione per 3 A.
4. Progetta il debounce di un pulsante con RC e scrivi il codice di debounce software.
5. Aggiungi a un relè il diodo di ricircolo e verifica con l'oscilloscopio la differenza sul collettore del transistor.

---

## Checklist di fine capitolo

- [ ] So calcolare dissipazione e temperatura di un componente
- [ ] So scegliere LDO o buck con un criterio
- [ ] So dimensionare un partitore per l'ADC considerando l'impedenza
- [ ] So proteggere un ingresso da ESD e sovratensione
- [ ] So spiegare perché i servi fanno resetare l'ESP32
