# 💓 Moniteur de santé connecté : ESP32, MAX30102, MQTT et Node-RED

<p align="center"><img width="647" alt="Montage du projet : trois ESP32, le capteur au doigt et la LED d'alarme" src="https://github.com/user-attachments/assets/7369ad9d-4043-43d1-ab56-6045ba8dc766" /></p>

Un capteur au bout du doigt mesure la **fréquence cardiaque** et le **taux d'oxygène dans le sang (SpO2)**. Un ESP32 « **Nœud Principal** » publie ces mesures en **MQTT**. **Node-RED** les affiche sur un dashboard et déclenche une **alarme** quand un seuil est dépassé. L'alarme est visible sur le dashboard et sur la **LED** d'un deuxième ESP32, le « **Nœud de pilotage** ». Ce nœud publie aussi l'état d'un **bouton poussoir**, qui est pris en compte dans la logique d'alarme. Enfin, un troisième ESP32, le « **Nœud de diagnostic** », est relié au Principal en **I2C**. Il affiche l'état de fonctionnement du Principal sur le moniteur série, comme une valise de diagnostic automobile.

> Avertissement : projet pédagogique. Les mesures ne remplacent pas un appareil médical certifié.

## Sommaire
1. [Aperçu du projet](#1-aperçu-du-projet)
2. [Prérequis](#2-prérequis)
3. [Composants nécessaires](#3-composants-nécessaires)
4. [Schémas électriques](#4-schémas-électriques)
5. [Topics MQTT](#5-topics-mqtt)
6. [Le code des ESP32](#6-le-code-des-esp32)
7. [Le flow Node-RED et le dashboard](#7-le-flow-node-red-et-le-dashboard)
8. [Démonstration](#8-démonstration)
9. [Intégration dans le projet global](#9-intégration-dans-le-projet-global)
10. [Critique et perspectives](#10-critique-et-perspectives)
11. [Références](#11-références)
12. [Structure du dépôt GitHub](#12-structure-du-dépôt-github)

---

## 1. Aperçu du projet
<img width="528" height="313" alt="image" src="https://github.com/user-attachments/assets/a59b6259-ccbc-4d1e-833b-c6cebd3747d5" />

<img width="1393" alt="Architecture du système" src="https://github.com/user-attachments/assets/b2029831-1d08-4059-ac5f-5acfa3448959" />

> ⚠️ **À AMÉLIORER :** l'image d'architecture ci-dessus est très écrasée (1393 × 242 px), donc difficile à lire. La remplacer par une version plus haute.

### Où tourne chaque élément ?

| Élément | Matériel | Emplacement physique | Adresse |
|---|---|---|---|
| Broker MQTT | ⚠️ À VÉRIFIER : Mosquitto sur la Raspberry Pi 4, ou broker public `broker.emqx.io` (sur le cloud) ? Le flow Node-RED du dépôt utilise `broker.emqx.io` | ⚠️ À VÉRIFIER | ⚠️ À VÉRIFIER (`172.18.32.47` dans le code) |
| Node-RED + dashboard | ⚠️ À VÉRIFIER : Raspberry Pi 4 ou PC ? | ⚠️ À VÉRIFIER | `http://172.18.32.47:1880` (à confirmer) |
| Nœud Principal | ESP32 FireBeetle + capteur | Sur le doigt du patient | MAC `ec:62:60:5a:78:b4` (étiquette visible sur la photo) · IP ⚠️ À VÉRIFIER |
| Nœud de pilotage | ESP32 FireBeetle + LED + bouton | ⚠️ À VÉRIFIER | MAC / IP ⚠️ À VÉRIFIER |
| Nœud de diagnostic | ESP32 FireBeetle, branché en USB au PC | À côté du PC | MAC / IP ⚠️ À VÉRIFIER |
| PC | — | — | Accès à la Raspberry par SSH/HTTP pour gérer Node-RED |

> Adresses relevées avec `MACADD.ino` et `IPADD.ino` (⚠️ À VÉRIFIER : quelle adresse correspond à quelle carte) : MAC `24:dc:c3:14:36:a4`, `08:f9:e0:00:e2:60`, `ec:62:60:5a:78:b4` · IP `172.18.32.101`, `172.18.32.132`, `172.18.32.124`.

### Déroulement d'une session
1. Le Principal lit la fréquence cardiaque et la SpO2 toutes les 4 s et les publie en MQTT.
2. Node-RED compare les mesures aux seuils. Si un seuil est dépassé (et que l'état du bouton le permet), il envoie `on` à l'ESP32 de pilotage et affiche une alarme sur le dashboard.
3. Le Pilotage allume la LED. Un interrupteur sur le dashboard permet aussi de commander la LED à la main.
4. En parallèle, le Diagnostic interroge le Principal en I2C toutes les 2 s et affiche son code d'erreur sur le moniteur série.

---

## 2. Prérequis

- Arduino IDE avec le support des cartes ESP32 : [Installer les cartes ESP32](https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0/)
- Librairies Arduino : `PubSubClient` (Nick O'Leary), `DFRobot_BloodOxygen_S` (DFRobot), `Wire` (incluse avec l'ESP32)
- Broker MQTT sur Raspberry Pi : [Installer Mosquitto](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/) — ou le broker public [EMQX](https://www.emqx.com/en/mqtt/public-mqtt5-broker) (⚠️ À VÉRIFIER : lequel est utilisé)
- Node-RED : [Installer Node-RED sur Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)
- Dashboard : palette **`@flowfuse/node-red-dashboard`** (FlowFuse Dashboard 2.0), à installer par Menu → *Gérer la palette* — [documentation](https://dashboard.flowfuse.com/getting-started.html)
- Comprendre MQTT : [Random Nerd Tutorials, ESP32 MQTT](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)

---

## 3. Composants nécessaires

| Composant | Référence | Quantité | Rôle |
|---|---|---|---|
| Carte ESP32 | DFRobot FireBeetle ESP32 — ⚠️ À COMPLÉTER : référence exacte (ex. DFR0478 / DFR0654) | 3 | Principal, Pilotage, Diagnostic |
| Capteur de santé | MAX30102 Heart Rate and Oximeter Sensor — DFRobot SEN0518 (⚠️ À VÉRIFIER : la librairie `DFRobot_BloodOxygen_S` du code correspond au SEN0344) | 1 | Fréquence cardiaque, SpO2 |
| Raspberry Pi 4 | ⚠️ À COMPLÉTER : modèle (Go de RAM) | 1 | Broker MQTT et/ou Node-RED |
| LED | ⚠️ À COMPLÉTER : couleur / diamètre (rouge sur la photo) | 1 | Voyant d'alarme |
| Résistance | ⚠️ À COMPLÉTER : valeur (Ω) | 1 | Limite le courant de la LED |
| Bouton poussoir | ⚠️ À COMPLÉTER : référence | 1 | Envoi de son état en MQTT |
| Breadboards, fils, câbles USB | — | — | Montage |

---

## 4. Schémas électriques

<!-- ⚠️ À FAIRE : glisser ici l'image cirkit-schema.png (schéma des 3 ESP32 fait avec Cirkit Designer) -->
<img width="1320" height="710" alt="cirkit-schema" src="https://github.com/user-attachments/assets/a5751db9-e678-4345-98de-a1be19a54325" />

📐 **Schéma interactif :** [projet Cirkit Designer](https://app.cirkitdesigner.com/project/f30833d9-0295-4662-968d-ebac9ac3a266) (le schéma est plus lisible en l'ouvrant sur le site).

> ⚠️ Le schéma Cirkit utilise des ESP32 génériques (DevKitC), car le modèle FireBeetle n'existe pas dans Cirkit Designer.

| Liaison | Broches |
|---|---|
| Capteur MAX30102 ↔ Principal (2e bus I2C) | SDA = GPIO 25, SCL = GPIO 26, alim 3V3 + GND |
| Principal ↔ Diagnostic (I2C) | SDA = GPIO 21, SCL = GPIO 22, **GND commun obligatoire** |
| Bouton (Pilotage) | GPIO 25, `INPUT_PULLUP`, l'autre patte au GND |
| LED (Pilotage) | GPIO 26 → résistance → LED → GND |

Adresses I2C : capteur `0x57`, Principal en esclave `0x55`.

> ⚠️ À VÉRIFIER : le `slave.ino` actuellement sur GitHub initialise le capteur sur GPIO 21/22 (`Wire1.begin(21, 22)`), et non sur 25/26.

---

## 5. Topics MQTT

| Topic | Sens | Contenu |
|---|---|---|
| `esp32/heartrate` | Principal → Node-RED | BPM (entier) |
| `esp32/spo2` | Principal → Node-RED | SpO2 en % |
| `esp32/button1` | Pilotage → Node-RED | `down` ou `up` |
| `esp32/output` | Node-RED → Pilotage | `on` ou `off` (LED) |

> ⚠️ À VÉRIFIER : le code et le flow sur GitHub utilisent d'autres noms de topics. `slave.ino` publie sur `esp32/max30102/bpm` et `esp32/max30102/spo2`, et le flow Node-RED (`Flux nodered`) écoute `ghjxwyz/esp32/max30102/bpm`, `ghjxwyz/esp32/max30102/spo2`, `ghjxwyz/esp32/button1` et publie sur `ghjxwyz/esp32/output`. Le tableau doit correspondre au code final.

---

## 6. Le code des ESP32

Le code est sur le dépôt GitHub : `slave.ino` (Principal), `master.ino` (Diagnostic), `buttonlampe.ino` (Pilotage). Seules les parties essentielles sont expliquées ici.

> ⚠️ À VÉRIFIER : les extraits ci-dessous (`I2C_2`, `sensorPresent()`, code `11`) ne se trouvent pas dans le code actuellement sur GitHub. Il faut pousser la version finale du code.

### Nœud Principal : un code d'erreur réel
Le Principal est **esclave I2C** pour le Diagnostic : il lui renvoie 1 octet, le code d'erreur. Chaque seconde, il vérifie que le capteur répond en I2C, ce qui permet de détecter un débranchement pendant le fonctionnement :

```cpp
bool sensorPresent() {
  I2C_2.beginTransmission(I2C_ADDRESS);
  return I2C_2.endTransmission() == 0;
}

// Priorité des erreurs
if (!sensorConnected) errorCode = ERR_SENSOR_UNPLUGGED; // 11
else if (!wifiOk)     errorCode = ERR_WIFI_LOST;        // 1
else if (!sensorOk)   errorCode = ERR_SENSOR_READ;      // 3
else                  errorCode = ERR_NONE;             // 0
```

Les mesures ne sont publiées que si elles sont valides (sans doigt, la valeur est ≤ 0), pour ne pas déclencher l'alarme sur une donnée fausse.

### Nœud de diagnostic
Il interroge le Principal toutes les 2 s (`Wire.requestFrom`) et traduit le code en texte avec `getErrorMessage()`.

| Code | Message affiché |
|---|---|
| 0 | Aucune erreur |
| 1 | Perte du Wifi |
| 3 | Erreur de lecture du capteur |
| 11 | Erreur de debranchement (capteur débranché) |
| *aucune réponse* | Liaison I2C avec le Principal perdue |

> ⚠️ À VÉRIFIER : dans `master.ino` sur GitHub, le code 2 correspond à « Capteur non connecte » et le code 11 n'existe pas.

### Nœud de pilotage
Il s'abonne à `esp32/output` (`on`/`off` pilote la LED) et publie l'état du bouton avec un anti-rebond de 30 ms. L'état n'est publié qu'au moment où il change.

---

## 7. Le flow Node-RED et le dashboard

<!-- ⚠️ À FAIRE : glisser ici la capture du flow Node-RED -->
> ⚠️ À FAIRE : capture d'écran du flow complet. Le JSON du flow est dans le fichier `Flux nodered` du dépôt.

Logique de l'alarme (nœud `function`) :

```javascript
const HR_MAX = 120;   // ⚠️ À VÉRIFIER : seuil réel
const SPO2_MIN = 92;  // ⚠️ À VÉRIFIER : seuil réel (90 dans le flow du dépôt)
const depasse = hr > HR_MAX || (spo2 > 0 && spo2 < SPO2_MIN);
const mute = flow.get('btn') === 'down';   // le bouton acquitte l'alarme
const alarme = depasse && !mute;
```

Le nœud `rbe` ne laisse passer que les changements, pour ne pas envoyer `on` en boucle.

> ⚠️ À VÉRIFIER : dans le flow du dépôt, le bouton ne coupe pas l'alarme tant qu'il est appuyé. Chaque appui **active ou désactive la surveillance** (fonctionnement en toggle), et il n'y a pas de nœud `rbe` (c'est la fonction elle-même qui n'envoie que les changements). Le texte doit décrire la version qui tourne vraiment.

Le dashboard (FlowFuse Dashboard 2.0) contient :
- un **graphique** de la fréquence cardiaque et de la SpO2 ;
- l'**état du bouton** du Pilotage ;
- un **interrupteur** qui commande la LED à la main ;
- l'**état de l'alarme** (OK / ALARME / acquittée).

<!-- ⚠️ À FAIRE : glisser ici la capture du dashboard, de préférence avec l'alarme déclenchée -->
> ⚠️ À FAIRE : capture d'écran du dashboard, de préférence avec l'alarme déclenchée.

---

## 8. Démonstration

1. Poser le doigt sur le capteur : le graphique évolue.
2. Dépasser le seuil : alarme sur le dashboard et LED allumée.
3. Appuyer sur le bouton : l'alarme est acquittée (⚠️ À VÉRIFIER selon la logique finale du bouton).
4. Couper le WiFi : le Diagnostic affiche `Perte du Wifi`.
5. Débrancher le capteur : le Diagnostic affiche le message de débranchement.

> ⚠️ À FAIRE : capture du moniteur série du Diagnostic, et si possible une courte vidéo ou un GIF de la démonstration.

---

## 9. Intégration dans le projet global

> ⚠️ À COMPLÉTER : dans quel projet global ce système s'intègre-t-il (Home Trainer ?) Ajouter **des photos de l'objet final avec l'emplacement de chaque élément** : où se place le capteur, où sont fixés les ESP32, où est visible la LED.

---

## 10. Critique et perspectives

- Le MAX30102 est sensible aux mouvements et à la pression du doigt : les mesures peuvent être bruitées ou invalides.
- Le Principal n'envoie qu'un code d'erreur sur 1 octet. On pourrait envoyer un message plus riche (RSSI du WiFi, uptime).
- Le seuil est fixé dans Node-RED. On pourrait le régler avec un slider sur le dashboard.
- Pour la partie TinyML, l'analyse devra se faire **sur l'ESP32 Principal, et non dans Node-RED**. Aujourd'hui, Node-RED ne reçoit qu'une mesure toutes les 4 s : l'ESP32 devra donc acquérir et traiter le signal à une fréquence bien plus élevée.
- Les mesures sont envoyées en texte, un topic par valeur. Une amélioration serait de les envoyer en **JSON** dans un seul message (par exemple `{"bpm": 78, "spo2": 97}`).
- Si le broker est public (`broker.emqx.io`), n'importe qui peut lire nos mesures et commander la LED. En dehors d'un TP, il faudrait un broker privé avec identifiant et mot de passe (et TLS).

---

## 11. Références

- [Random Nerd Tutorials : ESP32 MQTT](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
- DFRobot : wiki du capteur MAX30102 — ⚠️ À COMPLÉTER : lien vers la page du produit utilisé
- [Documentation Node-RED](https://nodered.org/docs/)
- [FlowFuse Dashboard 2.0](https://dashboard.flowfuse.com/)
- [Documentation PubSubClient](https://pubsubclient.knolleary.net/)
- [Cirkit Designer](https://app.cirkitdesigner.com/) (schéma électrique)

---

## 12. Structure du dépôt GitHub

> ⚠️ À FAIRE : le dépôt ne suit pas encore cette organisation. Aujourd'hui, tous les fichiers sont à la racine, et le README n'existe pas.

```
README.md             (titre, photo, 3 lignes de description, lien vers le wiki)
firmware/
  principal/principal.ino
  pilotage/pilotage.ino
  diagnostic/diagnostic.ino
node-red/flows.json
images/
```
