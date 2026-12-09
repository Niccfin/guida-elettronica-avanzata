# Capitolo 12 — Risorse: documenti, video, libri, community

Questa è la biblioteca della guida. Non leggere tutto: scegli in base al capitolo che stai studiando. I link puntano a fonti ufficiali o a materiali molto noti. Se un link cambia, cerca il titolo esatto.

---

## 12.1 ESP32 — documentazione ufficiale (da avere nei preferiti)

| Risorsa | Link | A cosa serve |
|---------|------|--------------|
| ESP-IDF Programming Guide | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/index.html | la bibbia: API, guide, esempi |
| Peripherals API | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/index.html | ADC, DAC, I2C, SPI, I2S, RMT, MCPWM, PCNT |
| FreeRTOS (IDF) | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html | dual core, SMP, task, critical section |
| FreeRTOS Overview | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos.html | panoramica e differenze |
| Sleep Modes | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/sleep_modes.html | light/deep sleep, sorgenti di risveglio |
| Low Power Mode | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/low-power-mode/low-power-mode-soc.html | power management del sistema |
| JTAG Debugging | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/index.html | breakpoint veri, GDB, OpenOCD |
| BLE Overview | https://documentation.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/ble/overview.html | stack BLE, GATT, NimBLE |
| Bluetooth Architecture | https://documentation.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/bt-architecture/overview.html | classico vs BLE, task dello stack |
| Arduino-ESP32 docs | https://docs.espressif.com/projects/arduino-esp32/en/latest/ | core Arduino per ESP32 |
| Arduino come componente IDF | https://docs.espressif.com/projects/arduino-esp32/en/latest/esp-idf_component.html | unire i due mondi |
| ESP Techpedia: environment setup | https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/get-started/environment-setup.html | confronto tra framework |
| Peripheral Description (Techpedia) | https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/get-started/case-study/peripherals-examples/peripheral-description.html | dettagli su I2C, SPI e differenze tra chip |
| ESP-IDF SDK | https://www.espressif.com/en/products/sdks/esp-idf | download, release notes |

### Confronti utili

- **ESP-IDF vs Arduino**: https://bluegrays.com/en/blog/esp-idf-vs-arduino — tabella chiara dei livelli.
- **PlatformIO vs IDF vs Arduino CLI**: https://www.pistack.xyz/posts/2026-10-16-embedded-build-toolchains-platformio-esp-idf-arduino-cli-comparison — quando usare quale.
- **Come programmare ESP32**: https://epicmicrodev.com/blog/how-to-program-esp32 — panoramica di tutti i framework (Arduino, IDF, MicroPython, Rust, Zephyr, ESPHome).

---

## 12.2 E-paper

| Risorsa | Link | Perché |
|---------|------|--------|
| GxEPD2 (GitHub) | https://github.com/ZinggJM/GxEPD2 | la libreria di riferimento, con esempi per decine di pannelli |
| Esempio GxEPD2 completo | https://github.com/ZinggJM/GxEPD2/blob/master/examples/GxEPD2_Example/GxEPD2_Example.ino | pin, init, partial, grayscale |
| Esempio GxEPD2_GFX | https://github.com/ZinggJM/GxEPD2/blob/master/examples/GxEPD2_GFX_Example/GxEPD2_GFX_Example.ino | bitmap, font, modalità |
| Waveshare: teoria e refresh | https://docs.waveshare.com/ESP32-Peripheral-Tutorials/Display/E-Paper | fisica, ghosting, full vs partial, SPI |
| Waveshare wiki driver board | https://www.waveshare.com/wiki/E-Paper_ESP32_Driver_Board | scheda ESP32 per e-paper, pinout |
| Makerguides: stazione meteo | https://www.makerguides.com/weather-station-on-e-ink-display-with-esp32/ | progetto completo con GxEPD2 |
| Makerguides: partial refresh | https://www.makerguides.com/partial-refresh-e-paper-display-esp32 | partial + deep sleep, codice |
| ESPHome ePaper SPI | https://esphome.io/components/display/epaper_spi | esempi di full_update_every e partial |
| Seeed reTerminal: refresh e low power | https://www.seeedstudio.com/sticky/docs/en/device-guide/esp-refresh | strategie di refresh in un prodotto reale |

---

## 12.3 Robotica: cinematica, controllo, ROS

| Risorsa | Link | Perché |
|---------|------|--------|
| Robotics Toolbox for Python | http://petercorke.github.io/robotics-toolbox-python/intro.html | FK, IK, dinamica, traiettorie in Python |
| MIT Manipulation (Capitolo 6, Motion Planning) | https://manipulation.csail.mit.edu/trajectories.html | IK come problema di ottimizzazione, spiegato bene |
| Corso MIT Manipulation (indice) | https://manipulation.csail.mit.edu/ | il corso completo, note e notebook |
| MoveIt 2 su robot reale | https://omartronics.com/moveit2-motion-planning-real-robot-tutorial | pianificazione + hardware, con ESP32 |
| NVIDIA Newton: Inverse Kinematics | https://docs.nvidia.com/learning/physical-ai/getting-started-with-newton/latest/newton-fundamentals/inverse-kinematics.html | IK moderno su GPU, con esempi |
| Hiwonder: cinematica braccio | https://docs.hiwonder.com/projects/MasterPi/en/latest/docs/7.basic_course_kinematics.html | derivazione passo-passo per un braccio didattico |
| ROS 2 Documentation | https://docs.ros.org/ | ecosistema standard per robot |
| SimpleFOC | https://simplefoc.com/ | controllo BLDC con Arduino |
| ODrive | https://odriverobotics.com/ | controller BLDC pronto |

---

## 12.4 AI e apprendimento

| Risorsa | Link | Perché |
|---------|------|--------|
| PyTorch Tutorials | https://pytorch.org/tutorials | percorso ufficiale |
| Deep Learning 60 Minute Blitz | https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html | il primo giro completo |
| Hugging Face Deep RL Course | https://huggingface.co/learn/deep-rl-course/unit0/introduction | RL spiegato e praticato, gratuito |
| Unità 6: A2C su Panda-Gym | https://huggingface.co/learn/deep-rl-course/en/unit6/hands-on | **il tuo primo braccio che impara** |
| LeRobot: imitation learning | https://huggingface.co/docs/lerobot/main/en/il_robots | registra, addestra, valuta su robot vero |
| Stable-Baselines3 | https://github.com/DLR-RM/stable-baselines3 | algoritmi RL affidabili |
| SB3: tips and tricks | https://stable-baselines3.readthedocs.io/en/master/guide/rl_tips.html | errori da evitare, iperparametri |
| panda-gym | https://github.com/qgallouedec/panda-gym | ambienti di braccio per RL |
| Isaac Lab: robot learning | https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-lab/latest/robot-learning-fundamentals/index.html | RL su larga scala, sim-to-real |
| PyBullet | https://pybullet.org/ | simulazione fisica gratuita |

---

## 12.5 Python

| Risorsa | Link | Perché |
|---------|------|--------|
| Tutorial ufficiale Python | https://docs.python.org/3/tutorial/ | le basi, fatte bene |
| Real Python | https://realpython.com/ | articoli pratici su ogni argomento |
| NumPy Quickstart | https://numpy.org/doc/stable/user/quickstart.html | array e algebra |
| Matplotlib gallery | https://matplotlib.org/stable/gallery/index.html | copia il grafico che ti serve |
| pyserial | https://pyserial.readthedocs.io/en/latest/ | comunicazione con l'ESP32 |
| FastAPI | https://fastapi.tiangolo.com/ | dashboard e API in poche righe |

---

## 12.6 Video: i canali che valgono il tempo

### Elettronica e hardware

- **Phil's Lab** — https://www.youtube.com/@PhilsLab — progetto hardware serio: PCB, alimentazione, segnali misti, DSP. Il video del sito: https://www.phils-lab.net/videos. Ideale dopo il capitolo 1–2.
- **EEVblog** — https://www.youtube.com/@EEVblog — teardown, strumenti, errori reali. Impara a misurare guardando chi misura da 40 anni.
- **GreatScott!** — https://www.youtube.com/@greatscottlab — progetti piccoli con spiegazioni chiare.
- **ElectroBOOM** — https://www.youtube.com/@ElectroBOOM — sicurezza e "cosa succede se sbagli", in modo divertente ma corretto.
- **Andreas Spiess** — https://www.youtube.com/@AndreasSpiess — il canale più utile per ESP32 e consumo energetico, con misure reali.
- **DroneBot Workshop** — https://www.youtube.com/@DroneBotWorkshop — Arduino, motori, sensori, spiegati con calma.
- **Ben Eater** — https://www.youtube.com/@BenEater — elettronica digitale dal basso: capisci cosa succede dentro.

### Embedded e firmware

- **Embedded Systems Diary — "Learn Embedded Systems from Scratch"** — https://www.youtube.com/playlist?list=PLSeBTw0Hp0NO8Z7mmI6_dP7M9SkWeSrUg — playlist che copre C/C++, Arduino, ESP32, STM32, PlatformIO, FreeRTOS.
- **Ground Embedded** — https://groundembedded.com/en/ — roadmap con video ordinati: motori, bus di comunicazione, controllo, embedded Linux.
- **STMicroelectronics Learning** — https://www.youtube.com/@STMicroelectronics-learning — corsi MOOC gratuiti su microcontrollori e motor control. Utile per capire il livello "sotto" Arduino.
- **Paul McWhorter** — https://www.youtube.com/@paulmcwhorter — serie passo-passo su Arduino, ESP32 e Python; ottimo per consolidare.

### Robotica

- **Kevin Wood | Robotics & AI — Kinematics & Dynamics (ROS 2, Python)** — https://www.youtube.com/watch?v=oMwpsOjmWRM — quattro ore con capitoli: matrici di rotazione, quaternioni, DH, FK, IK, Jacobiano, traiettorie, dinamica. **Guardalo dopo il capitolo 8**, con carta e penna.
- **OmArTronics — MoveIt 2 su braccio reale** — https://www.youtube.com/watch?v=uoQdc1Idffc — pianificazione, IK, Gazebo, Python API, bridge seriale verso l'ESP32.
- **Nikodem Bartnik** — https://www.youtube.com/@NikodemBartnik — bracci robotici economici, stampa 3D, progetti completi.
- **RootSaid — Robotics per principianti** — https://www.youtube.com/playlist?list=PL4g1oAdmuCfqmYvURLzVFkMMUI7839biN — basi di robotica e Arduino.

### Python e AI

- **Patrick Loeber** — https://www.youtube.com/@patloeber — PyTorch, machine learning, Python avanzato.
- **Real Python: lista canali** — https://realpython.com/python-youtube-channels/ — selezione aggiornata e motivata.

### Come guardare un video tecnico

1. Leggi prima il capitolo della guida. Il video consolida, non introduce.
2. Guarda a 1,25×, fermati e prendi appunti sui numeri.
3. Apri l'editor e rifai il codice senza copiare.
4. Scrivi tre domande a cui il video non risponde: sono il tuo prossimo studio.

---

## 12.7 Libri (in ordine di utilità per te)

1. **The Art of Electronics** — Horowitz & Hill. Il riferimento. Non si legge tutto: si consulta.
2. **Practical Electronics for Inventors** — Scherz & Monk. Più accessibile, pieno di tabelle.
3. **Make: Electronics** — Charles Platt. Esperimenti che insegnano il comportamento reale.
4. **Making Embedded Systems** — Elecia White. Architettura del firmware, debugging, memoria. Perfetto per il capitolo 6.
5. **Mastering the FreeRTOS Real Time Kernel** — Barry. Gratuito in PDF, spiega il RTOS a fondo.
6. **Robotics, Vision and Control** — Peter Corke. Cinematica e controllo con esempi in MATLAB/Python.
7. **Deep Reinforcement Learning Hands-On** — Maxim Lapan. RL pratico con PyTorch.

---

## 12.8 Community

- **ESP32 Forum** — https://www.esp32.com/ — domande specifiche sul chip.
- **Arduino Forum** — https://forum.arduino.cc/ — hardware e librerie.
- **ROS Discourse** — https://discourse.ros.org/ — robotica e ROS 2.
- **Hugging Face Discord** (per LeRobot) — link nella documentazione LeRobot.
- **r/esp32, r/robotics, r/PrintedCircuitBoard** — idee e diagnosi rapide, con cautela.

---

## 12.9 Strumenti software da installare oggi

| Strumento | Uso |
|-----------|-----|
| VS Code + PlatformIO | firmware, debug, test |
| ESP-IDF Tools | toolchain ufficiale |
| KiCad | PCB |
| Python + uv + ruff + pytest | codice PC |
| Git + GitHub | versioni e backup |
| Saleae Logic / PulseView | protocolli |
| MQTT Explorer | vedere i topic |
| Fusion 360 / FreeCAD | meccanica |
| Blender | render e video dei progetti |

---

## 12.10 Percorso di visione consigliato

**Settimana 1–2 (elettronica):** 3 video di Phil's Lab su alimentazione e misura + 2 di EEVblog sui multimetri.

**Settimana 3–4 (ESP32):** una serie di Andreas Spiess sul consumo + un video di DroneBot su FreeRTOS o sui bus.

**Settimana 5–6 (e-paper):** leggi la documentazione Waveshare, poi il video/esempio di GxEPD2.

**Settimana 7–8 (robotica):** il corso di Kevin Wood sui capitoli FK/IK.

**Settimana 9–10 (AI):** due unità del corso Deep RL di Hugging Face, poi l'unità 6 con panda-gym.

**Settimana 11–12 (integrazione):** il video MoveIt 2 di OmArTronics per vedere un sistema completo.

---

## Nota sulle fonti

Le parti elaborate in questa guida sono originali. I documenti e i video linkati restano dei rispettivi autori e servono come approfondimento: leggili accanto al capitolo corrispondente, non al posto suo. La data di consultazione è dicembre 2026.