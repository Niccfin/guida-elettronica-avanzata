# Capitolo 8 — Braccio robotico: meccanica, motori, cinematica, controllo

## Obiettivi

- Scegliere motori e riduzioni in base a coppia e velocità, non a caso.
- Calcolare la cinematica diretta e inversa del tuo braccio e usarla nel firmware.
- Generare traiettorie fluide, senza scatti e senza sovraccarichi.
- Chiudere un anello di controllo con encoder e PID.
- Rendere il robot sicuro: limiti, homing, estop, watchdog.

---

## 8.1 Il modello mentale

Un braccio seriale è una catena: base → spalla → gomito → polso → pinza. Ogni giunto aggiunge un grado di libertà (DOF). Tre DOF ti danno una posizione nello spazio; tre in più danno l'orientamento.

Domande da cui partire, prima di comprare qualsiasi cosa:

1. Che carico devo sollevare al massimo (payload)?
2. A che distanza (braccio utile, lever arm)?
3. Che precisione mi serve (±1 mm? ±5 mm?)?
4. Che velocità massima?
5. Devo controllare l'orientamento o solo la posizione?

La coppia richiesta al giunto base è `T = m·g·L` più l'accelerazione: se sollevi 500 g a 40 cm, sono circa 2 N·m **solo di statica**, e il doppio con l'accelerazione. Questo numero decide tutto il resto.

---

## 8.2 Motori: la scelta che determina il progetto

| Motore | Coppia a bassa velocità | Precisione | Controllo | Costo | Uso |
|--------|-------------------------|------------|-----------|-------|-----|
| Servo hobby (SG90, MG996R) | media | bassa (no feedback vero) | posizione PWM | basso | prototipi, pinza, polso |
| Servo digitale con feedback | media | media | PWM + lettura potenziometro | medio | bracci piccoli |
| Stepper (NEMA 17) | alta | alta (passi) | step/dir | medio | 3D printer, bracci rigidi |
| BLDC con encoder (ODrive, SimpleFOC) | alta | alta | FOC, coppia | alto | robot seri |
| DC con encoder e riduttore | media | media | PID | basso | progetti didattici |

### Servo: quello che nessuno dice

- La coppia dichiarata (es. 10 kg·cm) è **a stallo** e con alimentazione nominale. A 5 V scende, a 4,8 V ancora.
- Il servo hobby non ha reale feedback: il potenziometro interno è collegato al driver, non a te.
- Corrente di picco: un MG996R in movimento può assorbire 1,5–2,5 A. Cinque servi = 10 A di picco. **Alimentazione dedicata. **
- Il PWM va da 500 a 2500 µs, ma molti servo accettano 400–2600. Calibra i limiti reali.
- Il "jitter" (tremolio) nasce da alimentazione rumorosa, non dal firmware.
- I servi economici hanno gioco meccanico (backlash): nessuna precisione sotto 1°.

### Stepper: quando la precisione conta

- 200 passi/giro, con microstepping 1/16 → 3200 passi/giro.
- La coppia cala con la velocità: guarda la curva coppia-velocità della datasheet, non solo la coppia di tenuta.
- Driver: A4988 (economico, 1 A), DRV8825 (1,5 A), TMC2209 (silenzioso, 2 A, StallGuard).
- **TMC2209 è la scelta migliore** per un braccio: silenzioso, fluido, e può rilevare lo stallo senza finecorsa (StallGuard).
- Alimentazione: 12–24 V. Più tensione = più velocità possibile.

```cpp
// step/dir con RMT o timer, non con delayMicroseconds in un loop
void passo() { digitalWrite(STEP_PIN, HIGH); delayMicroseconds(3); digitalWrite(STEP_PIN, LOW); }
```

Ma con `delayMicroseconds` a 20 kHz blocchi la CPU. Per muovere 4 assi insieme serve un generatore di impulsi: usa RMT (capitolo 3) o un timer che genera i passi per tutti gli assi.

### BLDC e FOC (livello successivo)

- Controllo di corrente vettoriale: coppia fluida, silenzioso, efficiente.
- `SimpleFOC` è una libreria Arduino matura per questo.
- ODrive è un controller pronto, costoso ma potente.
- Se il tuo braccio deve essere fluido e "professionale", questo è il livello.

---

## 8.3 Meccanica: dove si perde la precisione

1. **Riduzione**: un rapporto 1:10 moltiplica la coppia e riduce il carico sul motore. Usa cinghie, riduttori planetari o viti.
2. **Gioco (backlash)**: negli ingranaggi economici è 1–3°. Si compensa via software (avvicinati sempre dallo stesso lato) o si evita con cinghie in tensione.
3. **Flessione**: un braccio lungo in PLA flette. Alluminio o fibra per carichi seri.
4. **Bilanciamento**: una molla o un contrappeso riduce la coppia statica richiesta.
5. **Rigidità dei giunti**: un giunto che si torce rende inutile l'encoder.
6. **Errori di montaggio**: se i giunti non sono a 90° quando il software pensa 0°, la cinematica è sbagliata.

Regola: **la precisione nasce dalla meccanica, il software la recupera solo in parte**.

---

## 8.4 Cinematica diretta (FK)

Conoscendo gli angoli, calcoli la posizione della pinza. Con il modello a 2 link nel piano:

```
x = L1·cos(θ1) + L2·cos(θ1+θ2)
y = L1·sin(θ1) + L2·sin(θ1+θ2)
```

```cpp
struct Pose { float x, y; };

Pose fk2(float L1, float L2, float t1, float t2) {
  return { L1*cosf(t1) + L2*cosf(t1+t2),
           L1*sinf(t1) + L2*sinf(t1+t2) };
}
```

Per un braccio 3D a 6 giunti si usa la notazione di **Denavit-Hartenberg** (quattro parametri per giunto: a, alpha, d, theta) e matrici di trasformazione 4×4. In Python la libreria `roboticstoolbox` fa questo e molto altro (vedi capitolo 12).

```python
import roboticstoolbox as rtb
robot = rtb.models.DH.Puma560()
print(robot.fkine([0.1, 0.2, 0.3, 0.4, 0.5, 0.6]))
```

---

## 8.5 Cinematica inversa (IK)

Dalla posizione desiderata agli angoli. Tre approcci:

### 1. Analitico (2 link): la formula chiusa

```
cos(θ2) = (x² + y² − L1² − L2²) / (2·L1·L2)
θ2 = ±acos(...)          → gomito su o giù
θ1 = atan2(y, x) − atan2(L2·sin(θ2), L1 + L2·cos(θ2))
```

```cpp
bool ik2(float L1, float L2, float x, float y, bool gomito_su, float* t1, float* t2) {
  float c2 = (x*x + y*y - L1*L1 - L2*L2) / (2*L1*L2);
  if (c2 > 1.f || c2 < -1.f) return false;      // fuori portata
  float s2 = sqrtf(1.f - c2*c2) * (gomito_su ? 1.f : -1.f);
  *t2 = atan2f(s2, c2);
  *t1 = atan2f(y, x) - atan2f(L2*s2, L1 + L2*c2);
  return true;
}
```

Vantaggi: esatto, veloce, nessuna iterazione. Svantaggi: devi derivarlo per ogni configurazione, e le soluzioni multiple vanno gestite.

### 2. Numerico (Jacobiano): generale

Iteri: calcoli la posizione attuale, l'errore, e correggi gli angoli con la pseudo-inversa dello Jacobiano.

```
q ← q + J⁺ · (target − fk(q))
```

Funziona per qualsiasi robot, ma può non convergere vicino alle singolarità (braccio disteso) e richiede più calcolo. È quello che usano ROS e MoveIt. In Python: `ikpy` o `roboticstoolbox`.

### 3. Appreso (AI): capitolo 10

Una rete impara `posizione → angoli` dai dati. Utile quando la cinematica è difficile da modellare (flessione, giochi) o quando vuoi aggiungere vincoli. Non è magia: serve un dataset e una validazione.

### Regole di robustezza

1. Se il target è fuori portata: **non muoverti**. Logga e resta.
2. Scegli la soluzione più vicina alla posizione attuale (minimo movimento, meno rischio di collisione).
3. Rispetta i limiti meccanici: un angolo calcolato a 200° su un giunto che arriva a 160° va tagliato, non forzato.
4. Vicino alla singolarità (braccio esteso), la velocità dei giunti esplode: limita `dq/dt`.

---

## 8.6 Traiettorie: dal punto A al punto B senza strappi

Un braccio che salta da 0° a 90° in un ciclo genera: picco di corrente, oscillazione, usura, rumore.

### Interpolazione lineare con profilo a trapezio

```
velocità
   ^
   |    ┌──────┐
   |   /        \
   |  /          \
   +--+----------+---> tempo
     acc  crociera  dec
```

Parametri: accelerazione massima, velocità massima. Calcoli il tempo totale e campioni la posizione a ogni ciclo di controllo.

### Smoothstep (più semplice)

```cpp
float smooth(float t) { return t*t*(3.f - 2.f*t); }   // t in [0,1]
```

Velocità zero agli estremi, accelerazione continua. Perfetto per movimenti lenti e fluidi.

### Interpolazione nello spazio cartesiano

Muovi la pinza in linea retta (utile per non sbattere): campioni la retta in N punti e per ognuno calcoli la IK. **Attenzione**: la IK può fallire a metà percorso — controlla ogni punto prima di partire.

### Sincronizzazione degli assi

Se un giunto deve fare 120° e un altro 15°, la durata deve essere la stessa: il giunto più lento detta il tempo, gli altri si muovono più piano. Altrimenti la pinza non segue la retta voluta.

---

## 8.7 Controllo: dall'angolo all'encoder

### Catena aperta

Comandi l'angolo e speri. Il servo hobby funziona così (con il suo loop interno). Per un braccio che deve ripetere posizioni, non basta: gioco, attrito, gravità.

### Catena chiusa con PID

```
errore = target − misura
output = Kp·e + Ki·∫e + Kd·de/dt
```

- `Kp`: reattività. Troppo = oscillazione.
- `Ki`: elimina l'errore a regime (gravità). Troppo = windup e overshoot.
- `Kd`: smorza. Troppo = rumore amplificato.
- Limita l'integrale (anti-windup) e l'uscita.

Procedura di taratura:

1. `Ki = Kd = 0`, aumenta `Kp` fino a leggera oscillazione.
2. Riduci `Kp` del 30%.
3. Aumenta `Kd` finché l'oscillazione sparisce.
4. Aggiungi `Ki` poco alla volta per annullare l'errore statico.

### Feedforward: il trucco dei professionisti

Se conosci la coppia di gravità, la aggiungi in anticipo: `output = feedforward(θ) + PID(e)`. Il PID deve correggere solo gli errori piccoli, e il sistema diventa molto più rigido.

### Frequenza del loop

- Servo PWM: 50 Hz basta per la posizione, ma il loop di controllo a 100–200 Hz.
- Stepper: 1–5 kHz per passo fluido.
- BLDC con FOC: 10–20 kHz (lo fa il driver, non l'ESP32).

Se il loop non è periodico, il PID si comporta in modo imprevedibile: usa `vTaskDelayUntil` e misura il `dt` reale.

---

## 8.8 Sicurezza: obbligatoria

1. **Limiti software** sugli angoli, controllati a ogni comando.
2. **Finecorsa** (microswitch o sensore ottico) per l'homing e come protezione.
3. **Limite di corrente** sull'alimentatore o sul driver.
4. **Watchdog**: se il controllo non gira, taglia l'alimentazione ai motori.
5. **E-stop**: un pulsante che toglie fisicamente l'alimentazione ai motori (relè o MOSFET), non solo un comando software.
6. **Timeout dei comandi**: nessun comando per X ms → fermati.
7. **Zona di lavoro**: delimita lo spazio e non mettere le mani dentro durante i test.
8. **Prima i test a vuoto**, poi con carico, poi veloci.

Un braccio che pesa 2 kg con un servo da 10 kg·cm può fare male. Trattalo come una macchina.

---

## 8.9 Homing e calibrazione

Sequenza standard:

1. Muovi lentamente verso il finecorsa (max 20% velocità).
2. Quando scatta, imposta la posizione a zero.
3. Allontanati di un passo e riavvicinati più piano: misura il punto esatto due volte.
4. Salva l'offset in NVS.
5. Verifica con una posa nota (es. verticale) e misura con un goniometro.

Per uno stepper senza finecorsa: usa StallGuard (TMC2209) o un riferimento meccanico.

Calibrazione della pinza: apri e chiudi fino al contatto, memorizza la posizione di chiusura.

---

## 8.10 Progetto di riferimento (lista concreta)

**Braccio 4 DOF didattico ma serio:**

- Struttura: alluminio 2020 o stampa 3D PETG, cinghie GT2.
- Base e spalla: 2 × NEMA 17 con TMC2209, 12 V 3 A.
- Gomito: NEMA 17.
- Polso: servo MG996R.
- Pinza: servo SG90 o elettromagnete.
- Controllo: ESP32-S3, alimentazione separata 12 V per motori e 5 V/3,3 V per logica, massa a stella.
- Encoder: finecorsa su base e spalla, homing software sugli altri.
- Comunicazione: USB seriale con il PC + ESP-NOW per il telecomando.

Costo indicativo: 150–250 €.

---

## Esercizi

1. Calcola la coppia necessaria al giunto della spalla con il tuo carico reale.
2. Implementa FK e IK per 2 link e verifica che `fk(ik(x,y)) ≈ (x,y)` su 1000 punti casuali.
3. Aggiungi limiti e gestione dell'errore "fuori portata".
4. Fai una traiettoria con smoothstep e misura la corrente del motore: confronta con un salto secco.
5. Taratura PID su un giunto con encoder, documentando i passi.
6. Costruisci la sequenza di homing e verificala 10 volte.

---

## Checklist

- [ ] Conosco coppia e corrente di picco di ogni giunto
- [ ] FK e IK funzionano e sono testate
- [ ] Ho limiti software, finecorsa e watchdog
- [ ] Le traiettorie sono fluide
- [ ] Il loop di controllo ha periodo costante
- [ ] L'estop toglie la potenza ai motori
