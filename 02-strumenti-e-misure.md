# Capitolo 2 — Strumenti, misure e debug hardware

## Obiettivi

- Scegliere e usare gli strumenti giusti senza spendere una fortuna.
- Misurare tensione, corrente, tempi, protocolli e consumi in modo affidabile.
- Avere un metodo di debug hardware che porta alla causa in pochi passi.
- Portare una scheda nuova dal "non fa niente" al "funziona" con una sequenza ripetibile.

---

## 2.1 Il banco minimo

| Strumento | Cosa serve | Cosa evitare |
|-----------|------------|--------------|
| Multimetro | 3 cifre e mezzo, CAT II, misura capacità e continuità | i modelli da 5 € con cavi sottili |
| Alimentatore da banco | 0–30 V, 3–5 A, limitazione di corrente regolabile | alimentatori senza controllo di corrente |
| Oscilloscopio | 2 canali, ≥ 100 MHz, 1 GSa/s, trigger decente | DSO "tascabili" senza trigger |
| Logic analyzer | 8 canali, 24 MHz (clone Saleae o DSLogic) | usarlo per l'analogico |
| Saldatore | punta fine, temperatura controllata, 60 W | saldatori a penna senza controllo |
| Terza mano, lente | ispezione giunzioni | occhiali da vicino |
| Breadboard e jumper | prototipi lenti | segnali > 5 MHz |

**Il multimetro e la limitazione di corrente sono i due strumenti che salvano più componenti.** Imposta 100 mA come limite quando provi una scheda nuova: se c'è un corto, non bruci nulla.

---

## 2.2 Misurare bene

### Tensione

- Il multimetro ha impedenza 10 MΩ: su nodi ad alta impedenza (partitori da 1 MΩ) carica il circuito e falsa la misura.
- Per misure di riferimento usa un partitore da 10 kΩ o un buffer operazionale.

### Corrente

- Il multimetro in serie introduce una caduta (**burden voltage**): 200 mV a 2 A. Su 3,3 V è il 6%: può far resettare il circuito.
- Meglio: resistore shunt + misura di tensione, oppure pinza amperometrica DC.
- Correnti di sleep (µA): serve uno shunt da 1–10 Ω con amplificatore, o un misuratore tipo µCurrent. Il multimetro da solo spesso non ha risoluzione.

### Oscilloscopio: le cinque regole

1. Sonda **10x**: banda più alta, capacità più bassa. Compensala sul segnale di calibrazione.
2. La pinza di massa è **collegata alla terra del quadro elettrico**: non agganciarla a un punto che non è massa.
3. Usa la molla di massa corta, non il coccodrillo lungo: altrimenti misuri l'antenna.
4. Trigger: usa il fronte, non la modalità auto, quando cerchi un evento raro.
5. Per i glitch usa la modalità "peak detect" o un trigger su impulso.

### Decodifica dei protocolli

- I2C: guarda SDA e SCL insieme, verifica ACK. Se manca l'ACK, indirizzo sbagliato o pull-up assenti.
- SPI: misura il clock, poi MOSI/MISO, poi CS. Se il clock c'è e i dati no, controlla la modalità (CPOL/CPHA).
- UART: misura il baud reale con la larghezza del bit; un errore del 3% è già pericoloso.

---

## 2.3 Metodo di debug hardware (in quest'ordine)

1. **Alimentazione**: tensione presente? Ripple? Cadute? Corrente assorbita coerente?
2. **Clock**: il microcontrollore ha l'oscillatore? (in genere sì, ma sui chip esterni a volte no)
3. **Reset/boot**: le linee di boot sono al livello giusto? Un condensatore o un pulsante incastrato mandano in bootloader.
4. **Comunicazione**: il programmatore vede il chip? Se no, problema di alimentazione, cavo o pin.
5. **Firmware minimo**: lampeggio LED. Se funziona, il resto è software o periferica.
6. **Una periferica alla volta**: aggiungi un sensore, verifica, poi il successivo.
7. **Confronto**: hai una scheda uguale funzionante? Misura gli stessi punti e confronta.

Regola del dimezzamento: se il sistema non funziona, dividi in due metà e verifica dove si rompe la catena. Ripeti.

---

## 2.4 Saldatura e montaggio

### Through-hole

- Punta a 330–360 °C, 2–3 secondi per giunzione, flussante.
- Una giunzione buona è lucida e a cono. Opaca e sferica = fredda.

### SMD

- Pasta saldante + stencil + forno o aria calda, oppure saldatura manuale con flussante.
- Per gli IC: allinea il pin 1, salda due angoli opposti, poi trascina con abbondante flussante e pulisci la treccia.
- Ispeziona con lente: i ponti tra pin sono il difetto numero uno.

### PCB

- KiCad è gratuito e professionale.
- Regole minime: tracce di alimentazione larghe (1 mm ≈ 1 A con 10 °C di aumento), via multiple per la massa, piano di massa, distanze tra tensione di rete e bassa tensione.
- Prima di ordinare: controlla con il DRC, guarda il 3D, verifica i footprint con il calibro.

---

## 2.5 Debug di un sistema con motori

Problema classico: "l'ESP32 si resetta quando il servo parte". Sequenza:

1. Misura la tensione 3,3 V con l'oscilloscopio in modalità single-shot durante l'avvio del servo.
2. Se scende sotto 2,9 V: alimentazione insufficiente o massa condivisa con caduta.
3. Soluzioni: alimentatore separato per i servi, capacità 470–1000 µF vicino ai servi, cavo di massa più corto e grosso, diodo di blocco verso la logica.
4. Verifica anche il rumore sul segnale PWM: un servo rumoroso può iniettare disturbi.

Questo è il tipo di problema che **non si risolve nel codice**: si risolve nell'alimentazione. Imparare a distinguere i due mondi è metà del lavoro.

---

## 2.6 Documentare

Per ogni prova scrivi:

```
Data:
Obiettivo:
Modifica fatta:
Misura (strumento, punto, valore):
Risultato:
Prossimo passo:
```

Dopo tre mesi questo diario vale più di qualsiasi tutorial, perché è la storia dei tuoi guasti reali.

---

## Esercizi

1. Misura il consumo dell'ESP32 in: attivo senza WiFi, WiFi connesso, modem sleep, deep sleep. Costruisci una tabella.
2. Con il logic analyzer decodifica una transazione I2C del tuo e-paper e individua l'indirizzo.
3. Trova il ripple di tre alimentatori diversi e spiegalo con la topologia.
4. Salda un adattatore SMD e verifica la continuità di ogni pin con il multimetro.
5. Prendi un circuito che non funziona e applica il metodo a 7 passi, scrivendo ogni verifica.

---

## Checklist

- [ ] So misurare corrente senza falsare il circuito
- [ ] So usare il trigger dell'oscilloscopio per un evento raro
- [ ] Ho un metodo scritto di bring-up
- [ ] So distinguere un problema di alimentazione da un problema di codice
- [ ] So saldare SMD senza ponti
