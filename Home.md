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
<img width="1393" height="242" alt="architecture1" src="https://github.com/user-attachments/assets/7d168db9-5c10-46d7-ad85-4eebf6fc93bc" />

**Schéma interactif :** [Ouvrir l'architecture dans draw.io][drawio]

### Où tourne chaque élément ?

| Élément | Matériel | Emplacement physique | Adresse |
|---|---|---|---|
| Broker MQTT (Mosquitto) | Raspberry Pi 4 | Sur le réseau local `iot` | `172.18.32.47`, port 1883 |
| Node-RED + dashboard | Raspberry Pi 4 (même machine que le broker) | Sur le réseau local `iot` | `http://172.18.32.47:1880` |
| Nœud Principal | ESP32 FireBeetle + capteur MAX30102 | Le capteur est posé sur le doigt du patient ; la carte est sur la grande breadboard | MAC `ec:62:60:5a:78:b4` |
| Nœud de pilotage | ESP32 FireBeetle + LED + bouton | Sur une petite breadboard séparée, avec la LED rouge et le bouton | Adresse IP attribuée par le réseau `iot` |
| Nœud de diagnostic | ESP32 FireBeetle, relié en I2C au Principal | Sur une petite breadboard, câble USB vers le PC pour le moniteur série | Pas d'adresse IP utile : il communique uniquement en I2C |
| PC | Ordinateur portable | À côté du montage | Accès à la Raspberry par SSH et par navigateur (Node-RED) |

Adresses relevées sur le réseau avec les sketchs `MACADD.ino` et `IPADD.ino` :

| MAC | IP |
|---|---|
| `24:dc:c3:14:36:a4` | `172.18.32.101` |
| `08:f9:e0:00:e2:60` | `172.18.32.132` |
| `ec:62:60:5a:78:b4` | `172.18.32.124` |

### Déroulement d'une session
1. Le Principal lit la fréquence cardiaque et la SpO2 toutes les 4 s et les publie en MQTT.
2. Node-RED compare les mesures aux seuils. Si un seuil est dépassé (et que l'état du bouton le permet), il envoie `on` à l'ESP32 de pilotage et affiche une alarme sur le dashboard.
3. Le Pilotage allume la LED. Un interrupteur sur le dashboard permet aussi de commander la LED à la main.
4. En parallèle, le Diagnostic interroge le Principal en I2C toutes les 2 s et affiche son code d'erreur sur le moniteur série.

---

## 2. Prérequis

- Arduino IDE avec le support des cartes ESP32 : [Installer les cartes ESP32](https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0/)
- Librairies Arduino : `PubSubClient` (Nick O'Leary), `DFRobot_BloodOxygen_S` (DFRobot), `Wire` (incluse avec l'ESP32)
- Broker MQTT sur Raspberry Pi : [Installer Mosquitto](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/)
- Node-RED : [Installer Node-RED sur Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)
- Dashboard : palette **`@flowfuse/node-red-dashboard`** (FlowFuse Dashboard 2.0), à installer par Menu → *Gérer la palette* — [documentation](https://dashboard.flowfuse.com/getting-started.html)
- Comprendre MQTT : [Random Nerd Tutorials, ESP32 MQTT](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)

---
## 3. Composants nécessaires

| Composant | Référence | Quantité | Rôle |
|---|---|---|---|
| Carte ESP32 | DFRobot FireBeetle ESP32 (DFR0478) | 3 | Nœud Principal, Nœud de pilotage, Nœud de diagnostic |
| Capteur de santé | DFRobot Gravity SEN0518, capteur de fréquence cardiaque et d'oxymétrie (MAX30102), interface I2C | 1 | Mesure de la fréquence cardiaque et de la SpO2 || Ordinateur monocarte | Raspberry Pi 4 Model B | 1 | Broker MQTT (Mosquitto) et Node-RED |
| LED | LED rouge | 1 | Voyant d'alarme |
| Résistance | 220 Ω | 1 | Limite le courant de la LED |
| Bouton poussoir | Bouton poussoir tactile | 1 | Envoi de son état (appuyé ou relâché) en MQTT |
| Breadboards, fils de connexion, câbles USB | — | — | Montage et alimentation |
---

## 4. Schémas électriques

<img width="900" alt="Schéma électrique des 3 ESP32 (Cirkit Designer)" src="https://github.com/user-attachments/assets/a5751db9-e678-4345-98de-a1be19a54325" />

Le schéma interactif est disponible sur [Cirkit Designer](https://app.cirkitdesigner.com/project/f30833d9-0295-4662-968d-ebac9ac3a266) : il est plus lisible en l'ouvrant sur le site.

> Remarque : le schéma utilise des cartes ESP32 génériques (DevKitC) à la place des FireBeetle, car ce modèle n'existe pas dans Cirkit Designer. Les numéros de GPIO sont les mêmes.

| Liaison | Broches |
|---|---|
| Capteur SEN0518 ↔ Nœud Principal (2e bus I2C) | VCC → 3V3, GND → GND, D/T (SDA) → GPIO 25, C/R (SCL) → GPIO 26 |
| Nœud Principal ↔ Nœud de diagnostic (I2C) | SDA = GPIO 21, SCL = GPIO 22, **GND commun obligatoire** |
| Bouton (Nœud de pilotage) | GPIO 25, `INPUT_PULLUP`, l'autre patte au GND |
| LED (Nœud de pilotage) | GPIO 26 → résistance 220 Ω → LED → GND |

Adresses I2C : capteur `0x57`, Nœud Principal en esclave `0x55`.

Le Nœud Principal utilise **deux bus I2C distincts** : un bus maître sur GPIO 25/26 pour lire le capteur, et un bus esclave sur GPIO 21/22 pour répondre au Nœud de diagnostic.

> Le SEN0518 possède un interrupteur **I2C / UART** sur la carte : il doit être placé sur **I2C**, sinon le capteur ne répond pas sur le bus.

## 5. Topics MQTT

| Topic | Sens | Contenu |
|---|---|---|
| `esp32/max30102/bpm` | Nœud Principal → Node-RED | Fréquence cardiaque en BPM (entier) |
| `esp32/max30102/spo2` | Nœud Principal → Node-RED | SpO2 en % |
| `esp32/button1` | Nœud de pilotage → Node-RED | État du bouton : `down` (appuyé) ou `up` (relâché) |
| `esp32/output` | Node-RED → Nœud de pilotage | `on` ou `off` : commande de la LED |

Tous les nœuds se connectent au même broker MQTT (Mosquitto, Raspberry Pi, `172.18.32.47`, port 1883). Les messages sont envoyés en texte simple, un topic par valeur.
>[!NOTE]
> 📝 **Remarque pour ESTEBANNNNNNEEEE DON'T FORGET TO CHECK ITTTT PLZZZ :** ces noms de topics doivent être **identiques** dans le code des ESP32 et dans le flow Node-RED. Si un nom diffère (par exemple un préfixe en plus dans le flow), Node-RED ne reçoit rien et le dashboard reste vide. Avant de modifier un topic, mets-le à jour aux trois endroits : code, flow et ce tableau.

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

> ⚠️ À FAIRE : capture d'écran du dashboard, de préférence avec l'alarme déclenchée.

---
## 8. Démonstration

1. Poser le doigt sur le capteur : le graphique de la fréquence cardiaque et de la SpO2 évolue sur le dashboard.
2. Dépasser le seuil : l'alarme s'affiche sur le dashboard et la LED du nœud de pilotage s'allume.
3. Appuyer sur le bouton : la lampe s'éteint. Un nouvel appui la rallume.
4. Couper le WiFi : le nœud de diagnostic affiche `Perte du Wifi`.
5. Débrancher le capteur : le nœud de diagnostic affiche `Erreur de debranchement`.
---


## 9. Critique et perspectives

- Le MAX30102 est sensible aux mouvements et à la pression du doigt : les mesures peuvent être bruitées ou invalides.
- Le Principal n'envoie qu'un code d'erreur sur 1 octet. On pourrait envoyer un message plus riche (RSSI du WiFi, uptime).
- Le seuil est fixé dans Node-RED. On pourrait le régler avec un slider sur le dashboard.
- Pour la partie TinyML, l'analyse devra se faire **sur l'ESP32 Principal, et non dans Node-RED**. Aujourd'hui, Node-RED ne reçoit qu'une mesure toutes les 4 s : l'ESP32 devra donc acquérir et traiter le signal à une fréquence bien plus élevée.
- Les mesures sont envoyées en texte, un topic par valeur. Une amélioration serait de les envoyer en **JSON** dans un seul message (par exemple `{"bpm": 78, "spo2": 97}`).
- Si le broker est public (`broker.emqx.io`), n'importe qui peut lire nos mesures et commander la LED. En dehors d'un TP, il faudrait un broker privé avec identifiant et mot de passe.

---

## 10. Références

- [Random Nerd Tutorials : ESP32 MQTT](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
- [DFRobot : wiki du capteur Gravity MAX30102 (SEN0518)](https://wiki.dfrobot.com/SKU_SEN0518_Gravity_MAX30102_Heart_Rate_and_Oximeter_Sensor)
- [Documentation Node-RED](https://nodered.org/docs/)
- [FlowFuse Dashboard 2.0](https://dashboard.flowfuse.com/)
- [Documentation PubSubClient](https://pubsubclient.knolleary.net/)
- [Cirkit Designer](https://app.cirkitdesigner.com/) (schéma électrique)

---

## 11. Structure du dépôt GitHub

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
[drawio]:https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=architecture.drawio.png&dark=auto#R%3Cmxfile%20scale%3D%221%22%20border%3D%220%22%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22gnxjzYHBLIbORs9889Em%22%3E7Zxbc9soFIB%2FjWbah2R0t%2F3oSy6eSRqv3e52n3awhGVaWagIJU5%2F%2FQJCN1uS7daXtFUm05oDQgfOOR8nQKIYw9X6joBw%2BYhd6Cu66q4VY6ToumYaGvuPS14TSaenJwKPIFc2ygUz9B1KoSqlMXJhVGpIMfYpCstCBwcBdGhJBgjBL%2BVmC%2ByX3xoCD24JZg7wt6X%2FIJcuE2lX7%2BTye4i8Zfpmze4lNSuQNpYjiZbAxS8FkXGjGEOCMU0%2BrdZD6PPJS%2Bclee62pjZTjMCAVjzwKYLkaf6Fz4mu%2BmDO7CIaSe0gWQHkjgAFUtwZKLqt6AabeIN9VMW3%2FS3m6g1c3i4rKUa%2FVLvw8YuzBIS%2F6WGqWMMgfZ5%2FD%2FsTxRowaf7AEIQUxoRVPvY%2FG6qmMpVsn9fMCR%2BAbnu88O5%2BKrrg6szCJ%2F19qRPFYnqrV1e8SVE%2B1llBVddWp9w8aZv0zAqT6fjDcFNXKSxrezObGHzOPihDS%2BkZscsbEhQ4KAT%2BXio9%2FvXxI5PBKOQd3S4hmysCKFSEqqk4CrHeqPJ0Mq5WuHEaLF4jLOaw6OTvI4RPftObRuP%2B3T7TIPpzEfACHFHkVFtxhQMkzR0pQ0Pp9wiC27bcHNn44enj3jqEyMeUh3KlBg83o8yR5jimONjPlTbsNo8pe1Q71EZCVB7HFEThnNnhlQ8UsX%2FMSsUHBH%2BFIkwSRZIRfGBmvJrejH5kCGzwYczj9B0OeHGxeN8cJYkVtge06TD92f3mIEcgWs4xIG61UQLwjDwgHcON%2BcuGFWbJNRs2AIrhf4G8TUQFMUdm03PPkESIT0Ud2zS9qELeTydhaYbj0X%2Fo8fW22%2F821j890HXvk%2FPl%2B5WWYT7Dt1ynwDxdYNRtjku0R%2FQ1beQRHIfstYwaQZQ0HeA4cPnipjE5dBEds65l0cfOV%2BjeJQ%2BNuL6igwlwXRR4vFEyF%2FwtbAYoXBdeLPW9g3gFqfBQINdQLxPlywz7IMeWFgsLT%2BNCVLkIpPO7jf7isjWWk87G2%2BfLS7FuACI4y2duSVe%2BnJWXJcPQLAQOr3ph6QqTRZSHWLqy63wxQ74%2FxD4m4nljIb6yloUalgRY7AN7Age0Tn4LVsjnqc8UOjFztWcoK2Smo5m86zQz0LJCoT9VfGU1T4tFBOlnVmduyP4tyQZ%2BTKTxZSM2ckS5LnZm%2FMKc%2FQ38GP64ZRrjQN%2BOg6K%2F18dOKQhaU1abUsRUOm6NL%2FaJWjgmYn6WlLJkmY2Ekc3iAGb%2F8AbRtYex50MQoujawStR4USi6e0iGS0ff3G8ezNjWUiKuzJZfskTaM2SiajsxZAYfE3TaFOm8CdBT3NGV0camWu1rDkma%2FYwRSNajBYtfzJa7D3QoptltugnZUtlap8unjsS%2BjryiIS75c4xufPTZmqkktlS6U%2Bm0h4JT1ctU8nonjvh2d67yVL8mh2bOjyJ3aKWTyfPi37QYo2kslpStaQ6iFSabV0EVYUt3sztqzZ2a398E1uZLabOg6mDrNVIKLslVEuoRkJpuqWVkyn1lIQqnmtkvl19mlGbMfHjkhZFR0XRoWZphE6nhU4LnWboqJpdzovMk%2BZFhWsNVVSByVFYdiYrN6tTElZjBrpeVsSELrGHA%2BDf5NIB4aeM0JXuwWb1WRSEYSkgtM%2Bv2DBBgAPeHAZuKpnzQ8hEJN2ty0pf4lWYvhEQJ5VIf9SrXD1zwUI0FZ04c6gBcL56QuHC04742hUQVREE10h4uiY%2Fcw9Xry0xJGbVz3IaRCGv245pNk0epBNIEPMGSDgDkkNYcwfQNi3eCKzuNrC4dQsefwDB0jisa6dvke638CTzV%2FakEwM0eXeDTxjVVCXQB1R0VHDEKkKKR5nJQfHGQYgRU3oLoFn%2FP8nUA%2B5l1TFXcDajrtiob5l75EgxuueD7qEu0Qjl3jmhbLRQfnuudmkqm6elsux5wgV5amz2NjJja%2BMq8472XX2D%2BIkCx%2Bf%2Fzjuy%2B1E%2FOf9osX%2FkWLT1hlg0eydKthtdofm2p6q0uP%2B1cH90F7s074vHeZfjvTwh2pf3uto9E%2FBrLvTXYp4fGbXJ%2FZFDUC1nXJ1iCGrlEDS0k2b3Jfs3s73iKv%2Fp2G63bH%2BDjnVptl8kl%2B91yqy2S7n57ualleB8ZK%2F6Pac6yjOu59vmySWBlvJn3Oy09cNj8QDI17pCM%2FD1cwLfbIH%2F9nzs0rwvXnw5H%2B8b92J2NzfPxPu9aJ5cs%2FidYF7zY2yvwfWPvEG%2BDzsrfimnZedbMOlO5hTvvVwsx%2ByVtgN2Nte6vSNDh4nyv8uR9JD%2FdRPj5n8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E