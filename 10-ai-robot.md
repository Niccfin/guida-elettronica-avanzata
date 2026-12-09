# Capitolo 10 — AI per far muovere i robot: ML, PyTorch, RL, imitation learning

## Obiettivi

- Capire cosa può e cosa non può fare l'AI su un braccio robotico.
- Addestrare un primo modello con PyTorch, partendo da un dataset.
- Usare reinforcement learning in simulazione (panda-gym, PyBullet).
- Usare imitation learning sui tuoi dati reali (LeRobot).
- Portare un modello piccolo sull'ESP32 (TFLite Micro).

---

## 10.1 Tre strade diverse (e quando usarle)

| Approccio | Dati necessari | Quando usarlo | Rischio |
|-----------|----------------|---------------|---------|
| **Controllo classico** (IK + PID) | nessuno | quando la cinematica è nota e l'ambiente semplice | basso |
| **Imitation learning** | 50–500 dimostrazioni | hai un operatore che sa fare il compito | medio: copia anche gli errori |
| **Reinforcement learning** | simulazione + tempo di calcolo | il compito è difficile da specificare a mano | alto: reward mal progettata |

Regola onesta: **per un braccio che deve fare pick-and-place, IK + PID è spesso superiore e più affidabile di una rete**. L'AI serve quando: l'ambiente è variabile, gli oggetti sono deformabili o sconosciuti, o la cinematica è difficile da modellare.

Il percorso giusto: prima il controllo classico funzionante, poi l'AI come livello sopra.

---

## 10.2 Fondamenti di machine learning in 10 minuti

- Un modello è una funzione con parametri: `y = f(x; θ)`.
- L'addestramento cerca `θ` che minimizzano una **loss** sui dati.
- Il **gradiente** indica la direzione di correzione (discesa del gradiente).
- Si divide il dataset in **train / validation / test**: il test non si tocca mai fino alla fine.
- **Overfitting**: il modello impara a memoria il train e fallisce sul nuovo.
- **Normalizzazione**: gli input con scale molto diverse (0–1 contro 0–1000) rovinano l'addestramento.

### Il primo modello (PyTorch, 30 righe)

```python
import torch
import torch.nn as nn

# dataset: x = [x, y, z] del target, y = [a0, a1, a2] degli angoli
X = torch.randn(1000, 3)
Y = torch.randn(1000, 3)

model = nn.Sequential(
    nn.Linear(3, 64), nn.ReLU(),
    nn.Linear(64, 64), nn.ReLU(),
    nn.Linear(64, 3),
)

opt = torch.optim.Adam(model.parameters(), lr=1e-3)
loss_fn = nn.MSELoss()

for epoca in range(500):
    pred = model(X)
    loss = loss_fn(pred, Y)
    opt.zero_grad()
    loss.backward()
    opt.step()
    if epoca % 50 == 0:
        print(epoca, loss.item())
```

Questa rete impara una IK approssimata se le etichette vengono dalla tua IK esatta. Non serve: è un esercizio per capire il ciclo. La rete diventa utile quando le etichette vengono da **dimostrazioni reali** (con flessione, attrito, errori inclusi).

---

## 10.3 Reinforcement learning: concetti senza matematica pesante

Il ciclo:

```
osservazione → policy → azione → ambiente → ricompensa + nuova osservazione
```

- **Stato**: posizione giunti, posizione oggetto.
- **Azione**: coppie o delta di angoli.
- **Ricompensa**: quanto sei vicino all'obiettivo, meno penalità (tempo, sforzo, collisioni).
- **Episode**: un tentativo, da reset a successo/fallimento.
- **Policy**: la funzione che sceglie l'azione (a volte una rete).

Algoritmi utili:

- **PPO**: stabile, semplice, ottimo per iniziare.
- **SAC**: più efficiente con azioni continue.
- **DQN**: solo azioni discrete, lascialo perdere per i robot.

### Una reward ben fatta

```
reward = -distanza(pinza, oggetto)
         - 0.01 * norma(azione)
         + 10 se oggetto sollevato
         - 50 se collisione
```

Regole:

1. **Reward densa** all'inizio (guida passo-passo), poi più sparsa.
2. Penalizza l'energia: un braccio che vibra non è un buon risultato.
3. Definisci il successo in modo misurabile.
4. Se la reward si può "imbrogliare", il robot lo farà.

### Codice: PPO su un braccio simulato (panda-gym)

```python
import gymnasium as gym
import panda_gym
from stable_baselines3 import PPO
from stable_baselines3.common.env_checker import check_env

env = gym.make("PandaReachDense-v3")
check_env(env)

model = PPO("MultiInputPolicy", env, verbose=1, tensorboard_log="./tb")
model.learn(total_timesteps=200_000)
model.save("ppo_panda_reach")

obs, _ = env.reset()
for _ in range(100):
    action, _ = model.predict(obs, deterministic=True)
    obs, reward, done, truncated, info = env.step(action)
```

Dopo l'addestramento, valuta su 100 episodi e guarda il **tasso di successo**, non la reward media.

---

## 10.4 Simulazione: dove si allena il robot (senza romperlo)

| Strumento | Pro | Contro |
|-----------|-----|--------|
| **PyBullet** | gratuito, facile, veloce | grafica semplice, fisica approssimata |
| **MuJoCo** | fisica di contatto ottima, standard ricerca | curva iniziale |
| **Isaac Lab / Isaac Sim** | GPU, migliaia di ambienti paralleli | richiede NVIDIA, complesso |
| **Gazebo + ROS 2** | ecosistema ROS, hardware reale | pesante da configurare |

### PyBullet: il tuo primo ambiente

```python
import pybullet as p
import pybullet_data

p.connect(p.GUI)
p.setAdditionalSearchPath(pybullet_data.getDataPath())
p.setGravity(0, 0, -9.81)
plane = p.loadURDF("plane.urdf")
robot = p.loadURDF("kuka_iiwa/model.urdf", useFixedBase=True)

for t in range(1000):
    p.stepSimulation()
    # leggi lo stato dei giunti
    stati = p.getJointStates(robot, range(7))
```

Questo è sufficiente per: testare una cinematica, simulare un controllore, generare dati per una rete.

---

## 10.5 Imitation learning: la strada più pratica per te

Idea: **tu muovi il braccio, la rete impara a rifarlo**. Non serve scrivere la reward, non serve un simulatore perfetto.

### Procedura con LeRobot (Hugging Face)

1. **Teleoperazione**: un braccio "leader" (o un joystick, o la tastiera) comanda il braccio "follower".
2. **Registrazione**: ogni episodio salva osservazioni (immagini + giunti) e azioni.
3. **Training**: `lerobot-train` addestra una policy (ACT o Diffusion Policy).
4. **Valutazione**: il robot esegue il compito da solo; conti i successi.

```bash
lerobot-record \
  --robot.type=so101_follower --robot.port=/dev/ttyACM0 \
  --teleop.type=so101_leader --teleop.port=/dev/ttyACM1 \
  --dataset.repo_id=tuo_utente/mio_dataset \
  --dataset.num_episodes=50

lerobot-train \
  --dataset.repo_id=tuo_utente/mio_dataset \
  --policy.type=act \
  --output_dir=outputs/train/act_mio \
  --policy.device=cuda
```

### Cosa serve per avere successo

- **50–100 episodi** per un compito semplice, con variazione di posizione degli oggetti.
- **Camera fissa** e luce costante: se cambia l'illuminazione, la rete si perde.
- **Azioni normalizzate** e coerenti.
- **Episodi puliti**: se sbagli, riparti; non salvare dimostrazioni caotiche.
- **Valutazione onesta**: 20 tentativi, conti i successi. Se 3/20, hai un problema di dati.

### Behavior cloning "fatto in casa"

Se non usi LeRobot, puoi farlo con PyTorch sui tuoi CSV:

```python
dataset = torch.utils.data.TensorDataset(X_obs, Y_act)
loader = torch.utils.data.DataLoader(dataset, batch_size=64, shuffle=True)

for epoca in range(100):
    for xb, yb in loader:
        loss = loss_fn(model(xb), yb)
        opt.zero_grad(); loss.backward(); opt.step()
```

Problema classico: **distribution shift**. La rete sbaglia un po', finisce in uno stato mai visto, sbaglia di più. Rimedi: più dati, data augmentation, DAgger (l'operatore corregge gli errori della rete e si aggiungono al dataset).

---

## 10.6 Sim-to-real: il ponte difficile

Il modello addestrato in simulazione fallisce sul robot vero per:

- attrito e giochi non modellati;
- ritardi (latenza di comunicazione 5–50 ms);
- rumore dei sensori;
- differenze di massa e inerzia;
- illuminazione diversa per la camera.

Rimedi:

1. **Domain randomization**: varia massa, attrito, luce, rumore durante il training.
2. **Ritardo simulato**: aggiungi latenza nel loop di simulazione.
3. **Calibrazione**: misura i parametri reali e usali.
4. **Controllo a basso livello**: la rete manda target di posizione, il PID locale li segue. Molto più robusto che mandare coppie.
5. **Test graduali**: prima a vuoto, poi con oggetti leggeri, poi velocità reale.

---

## 10.7 AI sull'ESP32: cosa è realistico

L'ESP32 non addestra: esegue modelli piccoli.

- **TFLite Micro** o **ESP-DL**: reti da pochi KB a qualche centinaio di KB.
- Casi realistici: classificare un gesto dall'IMU, rilevare una parola chiave, riconoscere un oggetto semplice da un'immagine 96×96, correggere un offset.
- Non realistico: visione complessa, LLM, policy di controllo con immagini ad alta risoluzione. Per quello serve un PC o una Jetson/Raspberry.

Flusso tipico:

```
PyTorch → export ONNX → TFLite → quantizzazione int8 → C array → firmware
```

```python
import torch, torchvision

model.eval()
example = torch.randn(1, 3, 96, 96)
torch.onnx.export(model, example, "modello.onnx")
```

Poi `tflite_convert` con quantizzazione, e `xxd -i modello.tflite > modello.h`.

Architettura consigliata per il tuo braccio:

```
ESP32-S3: controllo motori, sicurezza, sensori (100–500 Hz)
PC / Raspberry: AI, visione, pianificazione (10–30 Hz)
Comunicazione: seriale o WiFi con comandi di posizione
```

Così l'AI non mette a rischio il controllo in tempo reale.

---

## 10.8 Percorso di apprendimento in 8 settimane

| Settimana | Cosa fare |
|-----------|-----------|
| 1 | Python + NumPy + PyTorch base (tutorial ufficiale 60 minuti) |
| 2 | Regressione su dati reali del braccio (predici l'angolo dall'encoder) |
| 3 | Simulazione PyBullet: muovi un giunto con un controllore |
| 4 | panda-gym + PPO: reacher, 200k passi |
| 5 | Valutazione seria: 100 episodi, tasso di successo |
| 6 | Imitation learning con LeRobot o behavior cloning sui tuoi CSV |
| 7 | Sim-to-real: porta la policy sul braccio con target di posizione |
| 8 | Rifai tutto con una variabile in più (oggetto diverso, luce diversa) |

---

## Errori tipici

1. Addestrare senza normalizzare gli input.
2. Valutare sulla reward invece che sul successo reale.
3. Dataset troppo piccolo o troppo uniforme.
4. Camere che si muovono tra registrazione e test.
5. Mettere l'AI nel loop di controllo critico.
6. Credere che RL risolva un problema che è meccanico (gioco, flessione).
7. Non usare un seed fisso: risultati non riproducibili.

---

## Esercizi

1. Addestra una rete che predice gli angoli dalla posizione (dataset dalla tua IK) e misura l'errore massimo.
2. Fai girare PPO su PandaReachDense e riporta il tasso di successo.
3. Registra 30 episodi di un compito reale e addestra un behavior cloning.
4. Aggiungi rumore ai dati e verifica la robustezza.
5. Esporta un modello in TFLite e fai inferenza sull'ESP32 (anche solo un test di latenza).

---

## Checklist

- [ ] So spiegare differenza tra IL e RL
- [ ] Ho una pipeline dati → training → valutazione
- [ ] Valuto con metriche di successo, non solo loss
- [ ] So simulare prima di provare sul robot
- [ ] L'AI non è nel loop di sicurezza
