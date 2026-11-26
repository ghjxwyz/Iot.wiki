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
9. [Critique et perspectives](#9-critique-et-perspectives)
10. [Références](#10-références)
11. [Structure du dépôt GitHub](#11-structure-du-dépôt-github)

---

## 1. Aperçu du projet


<img width="2041" height="234" alt="schemaa" src="https://github.com/user-attachments/assets/1989c2f4-ff8d-4491-af81-7aee7c6c4e8e" />

**Schéma interactif :**  [Ouvrir l'architecture dans draw.io][drawio]


Le premier schéma, fait au tableau en séance :

<p align="center"><img width="700" alt="Schéma de l'architecture dessiné au tableau" src="https://github.com/ghjxwyz/Iot/raw/main/images/schema_tableau.jpg" /></p>

> Au départ Node-RED devait tourner sur la Raspberry (accès en SSH/HTTP). Au final on l'a fait tourner sur le PC de l'école, et la Raspberry sert seulement de broker MQTT.

### Où tourne chaque élément ?

| Élément | Matériel | Emplacement physique | Adresse |
|---|---|---|---|
| Broker MQTT (Mosquitto) | Raspberry Pi 4 | Sur le réseau local `iot` | `172.18.32.47`, port 1883 |
| Node-RED + dashboard | PC de l'école (Windows) | À côté du montage | `http://127.0.0.1:1880/dashboard` |
| Nœud Principal | ESP32 FireBeetle + capteur MAX30102 | Le capteur est posé sur le doigt du patient ; la carte est sur la grande breadboard | MAC `ec:62:60:5a:78:b4` |
| Nœud de pilotage | ESP32 FireBeetle + LED + bouton | Sur une petite breadboard séparée, avec la LED rouge et le bouton | Adresse IP attribuée par le réseau `iot` |
| Nœud de diagnostic | ESP32 FireBeetle, relié en I2C au Principal | Sur une petite breadboard, câble USB vers le PC pour le moniteur série | Pas d'adresse IP utile : il communique uniquement en I2C |
| PC | PC de l'école | À côté du montage | Fait tourner Node-RED, et affiche le moniteur série du Diagnostic |

Adresses relevées sur le réseau avec les sketchs `MACADD.ino` et `IPADD.ino` :

| MAC | IP |
|---|---|
| `24:dc:c3:14:36:a4` | `172.18.32.101` |
| `08:f9:e0:00:e2:60` | `172.18.32.132` |
| `ec:62:60:5a:78:b4` | `172.18.32.124` |

### Déroulement d'une session
1. Le Principal lit la fréquence cardiaque et la SpO2 toutes les 4 s et les publie en MQTT (un message JSON).
2. Node-RED compare les mesures aux seuils. Si un seuil est dépassé et que la surveillance est activée (avec le bouton), il envoie `on` sur `esp32/alarme` et affiche une alarme sur le dashboard.
3. La LED du Pilotage clignote. Un interrupteur sur le dashboard permet aussi de commander la LED à la main.
4. En parallèle, le Diagnostic interroge le Principal en I2C toutes les 2 s et affiche son code d'erreur sur le moniteur série.

---

## 2. Prérequis

- Arduino IDE avec le support des cartes ESP32 : [Installer les cartes ESP32](https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0/)
- Librairies Arduino : `PubSubClient` (Nick O'Leary), `DFRobot_BloodOxygen_S` et `DFRobot_RTU` (DFRobot, sans la deuxième ça ne compile pas), `Wire` (incluse avec l'ESP32)
- Broker MQTT sur Raspberry Pi : [Installer Mosquitto](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/)
- Node-RED : [Installer Node-RED](https://nodered.org/docs/getting-started/local). Sur les PC de l'école on n'a pas les droits admin, donc on a pris Node.js en version portable (zip) pour l'installer dans le dossier utilisateur
- Dashboard : palette **`@flowfuse/node-red-dashboard`** (FlowFuse Dashboard 2.0), à installer par Menu → *Gérer la palette* — [documentation](https://dashboard.flowfuse.com/getting-started.html)
- Comprendre MQTT : [Random Nerd Tutorials, ESP32 MQTT](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)

---
## 3. Composants nécessaires

| Composant | Référence | Quantité | Rôle |
|---|---|---|---|
| Carte ESP32 | DFRobot FireBeetle ESP32 (DFR0478) | 3 | Nœud Principal, Nœud de pilotage, Nœud de diagnostic |
| Capteur de santé | DFRobot Gravity SEN0518, capteur de fréquence cardiaque et d'oxymétrie (MAX30102), interface I2C | 1 | Mesure de la fréquence cardiaque et de la SpO2 |
| Ordinateur monocarte | Raspberry Pi 4 Model B | 1 | Broker MQTT (Mosquitto) |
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
| `principal/capteur` | Nœud Principal → Node-RED | JSON : `{"bpm":78,"spo2":97,"temp":31.5,"valide":true}` |
| `principal/statut` | Nœud Principal → Node-RED | JSON : code d'erreur, message, RSSI du WiFi, RAM libre, uptime |
| `esp32/max30102/bpm` et `esp32/max30102/spo2` | Nœud Principal → Node-RED | Valeurs seules, gardées de la première version (le flow ne les utilise plus) |
| `esp32/button1` | Nœud de pilotage → Node-RED | État du bouton : `down` (appuyé) ou `up` (relâché) |
| `esp32/output` | Node-RED → Nœud de pilotage | `on` ou `off` : LED commandée à la main depuis le dashboard |
| `esp32/alarme` | Node-RED → Nœud de pilotage | `on` ou `off` : la LED clignote tant que l'alarme est active |

Tous les nœuds se connectent au même broker MQTT (Mosquitto, Raspberry Pi, `172.18.32.47`, port 1883). Les mesures partent en JSON dans un seul message, comme ça le BPM et la SpO2 arrivent toujours ensemble.

Le Principal se connecte avec un **Last Will** : s'il se coupe d'un coup (plus de WiFi ou plus de courant), le broker publie tout seul `{"code":-1}` sur `principal/statut` et le dashboard affiche « HORS LIGNE ».


## 6. Le code des ESP32

Le code final est dans le dossier `esp32/` du dépôt : `noeud_principal`, `noeud_diagnostic` et `noeud_pilotage`. Seules les parties essentielles sont expliquées ici.

### Nœud Principal : un code d'erreur réel
Le Principal est **esclave I2C** pour le Diagnostic. Chaque seconde, il vérifie que le capteur répond en I2C, ce qui permet de détecter un débranchement pendant le fonctionnement :

```cpp
bool sensorPresent() {
  I2C_2.beginTransmission(I2C_ADDRESS);
  return I2C_2.endTransmission() == 0;
}

// Priorité des erreurs, de la plus grave à la moins grave
uint8_t computeErrorCode() {
  if (!sensorOk)                       return ERR_SENSOR_DISCONNECT; // 2
  if (WiFi.status() != WL_CONNECTED)   return ERR_WIFI_LOST;         // 1
  if (!client.connected())             return ERR_MQTT_LOST;         // 11
  if (lastSpo2 <= 0 || lastBpm <= 0)   return ERR_SENSOR_READ;       // 3
  if (!isnan(lastTemp) && (lastTemp < TEMP_MIN || lastTemp > TEMP_MAX))
                                       return ERR_TEMP_LIMIT;        // 4
  if (ESP.getFreeHeap() < HEAP_MIN)    return ERR_LOW_MEMORY;        // 7
  return ERR_NONE;                                                   // 0
}
```

Quand on rebranche le capteur, il est réinitialisé tout seul, pas besoin de redémarrer l'ESP.

Quand le Diagnostic fait sa demande, le Principal lui renvoie **4 octets** :

| Octet | Contenu |
|---|---|
| 0 | Code d'erreur |
| 1 | SpO2 (0 si mesure invalide) |
| 2 | BPM (0 si mesure invalide) |
| 3 | Flags : bit 0 WiFi OK, bit 1 MQTT OK, bit 2 capteur présent, bit 3 mesure valide |

Sans doigt, le capteur renvoie `-1` : la mesure est marquée `"valide": false` et Node-RED ne s'en sert pas pour l'alarme.

### Nœud de diagnostic
Il interroge le Principal toutes les 2 s (`Wire.requestFrom(0x55, 4)`) et affiche sur le moniteur série (115200 bauds) l'état, le code, le WiFi, le MQTT, le capteur et la dernière mesure. Ça donne ça toutes les 2 s :

```
========== DIAGNOSTIC NOEUD PRINCIPAL ==========
Etat    : Fonctionnement nominal : acquisition capteur en cours
Code    : 0
WiFi    : OK
MQTT    : OK
Capteur : connecte
Mesure  : 78 BPM | SpO2 97 %
================================================
```

On a repris la table des codes du prof et ajouté le code 11 pour le broker MQTT :

| Code | Message affiché |
|---|---|
| 0 | Fonctionnement nominal : acquisition capteur en cours |
| 1 | Impossible de se connecter au WiFi |
| 2 | Probleme liaison capteur (capteur non connecte) |
| 3 | Mesure invalide (doigt absent ou mal place) |
| 4 | Temperature hors limites |
| 7 | Memoire insuffisante |
| 11 | Broker MQTT injoignable |
| *aucune réponse* | AUCUNE REPONSE du noeud principal (liaison I2C, alim ou plantage) |

### Nœud de pilotage
Il publie l'état du bouton avec un anti-rebond de 30 ms, seulement au moment où il change. Il s'abonne à deux topics : `esp32/output` (LED à la main) et `esp32/alarme`. L'alarme est prioritaire : tant qu'elle est active la LED clignote, et quand elle s'arrête la LED reprend l'état choisi sur le dashboard.

---

## 7. Le flow Node-RED et le dashboard

Le flow est dans `node-red/flow_iot.json` (Menu → *Importer*, puis *Déployer*).

<p align="center"><img width="900" alt="Flow Node-RED" src="https://github.com/ghjxwyz/Iot/raw/main/images/flow_nodered.png" /></p>

Logique de l'alarme (nœud `function`) :

```javascript
// Chaque nouvel appui sur le bouton inverse la surveillance ON/OFF
if (msg.topic === "esp32/button1") {
    const etat = String(msg.payload);
    const avant = flow.get("dernierEtatBouton") || "up";
    flow.set("dernierEtatBouton", etat);
    if (etat === "down" && avant === "up") {
        flow.set("surveillance", !(flow.get("surveillance") || false));
    }
}

const SEUIL_BPM  = flow.get("seuilBpm")  || 120;   // réglé avec un curseur
const SEUIL_SPO2 = flow.get("seuilSpo2") || 90;    // réglé avec un curseur

let raison = "";
if (aDesMesures && bpm > SEUIL_BPM)   raison = "pouls trop haut";
if (aDesMesures && spo2 < SEUIL_SPO2) raison = "oxygène trop bas";
const alarme = surveillance && raison !== "";
```

Le bouton marche donc comme un interrupteur : un appui active la surveillance, l'appui suivant la coupe. La fonction n'envoie `on` ou `off` à la LED que quand l'alarme change d'état, donc pas besoin de nœud `rbe`.

Le dashboard (FlowFuse Dashboard 2.0) est sur une seule page, en 6 parties :
- **Mesures en direct** : jauges du pouls, de la SpO2 et de la température du capteur ;
- **Alarme** : état de l'alarme, état de la surveillance, et les **curseurs** des seuils (BPM max, SpO2 min) ;
- **Pilotage** : l'**interrupteur** qui commande la LED à la main et l'**état du bouton** ;
- **Historique** : courbes du BPM et de la SpO2 sur 10 minutes ;
- **Diagnostic** : code d'état du Principal, WiFi, RAM, HORS LIGNE ;
- **Journal** : tableau des 20 dernières mesures, et tout l'historique enregistré dans `C:\Users\Public\journal_mesures.csv`.

Une notification apparaît aussi quand l'alarme se déclenche. Pour tester sans faire monter son pouls, il y a des boutons `inject` dans le flow : « TEST pouls trop haut » (130 BPM), « TEST SpO2 trop basse » (85 %)…

Mesures en direct, alarme (surveillance ON, seuils à 120 BPM et 90 %) et pilotage :

<p align="center"><img width="900" alt="Dashboard : mesures, alarme et pilotage" src="https://github.com/ghjxwyz/Iot/raw/main/images/dashboard_mesures.png" /></p>

Historique des courbes et diagnostic du nœud principal :

<p align="center"><img width="900" alt="Dashboard : historique et diagnostic" src="https://github.com/ghjxwyz/Iot/raw/main/images/dashboard_historique.png" /></p>

Journal des mesures :

<p align="center"><img width="900" alt="Dashboard : journal des mesures" src="https://github.com/ghjxwyz/Iot/raw/main/images/dashboard_journal.png" /></p>

---
## 8. Démonstration

1. Poser le doigt sur le capteur : le graphique de la fréquence cardiaque et de la SpO2 évolue sur le dashboard.
2. Appuyer sur le bouton : la surveillance passe à ON sur le dashboard. Un nouvel appui la coupe.
3. Surveillance ON et seuil dépassé (ou bouton « TEST pouls trop haut ») : l'alarme s'affiche sur le dashboard et la LED du nœud de pilotage clignote.
4. Couper le WiFi : le nœud de diagnostic affiche `Impossible de se connecter au WiFi`, et le dashboard passe à « HORS LIGNE ».
5. Débrancher le capteur : le nœud de diagnostic affiche `Probleme liaison capteur`. En le rebranchant, ça repart tout seul.
6. Débrancher les fils I2C : le nœud de diagnostic affiche `AUCUNE REPONSE du noeud principal`.
---


## 9. Critique et perspectives

- Le MAX30102 est sensible aux mouvements et à la pression du doigt : les mesures peuvent être bruitées ou invalides.
- Pour la partie TinyML, l'analyse devra se faire **sur l'ESP32 Principal, et non dans Node-RED**. Aujourd'hui, Node-RED ne reçoit qu'une mesure toutes les 4 s : l'ESP32 devra donc acquérir et traiter le signal à une fréquence bien plus élevée.
- Le broker n'a ni identifiant ni mot de passe : n'importe qui sur le réseau `iot` peut lire nos mesures et commander la LED. En dehors d'un TP, il faudrait le sécuriser.
- Node-RED tourne sur le PC : si on l'éteint, plus de dashboard. On pourrait le mettre sur la Raspberry comme prévu au départ.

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

```
esp32/
  noeud_principal/noeud_principal.ino     (capteur + MQTT + esclave I2C)
  noeud_diagnostic/noeud_diagnostic.ino   (maître I2C, moniteur série)
  noeud_pilotage/noeud_pilotage.ino       (LED + bouton)
node-red/
  flow_iot.json                           (flow à importer dans Node-RED)
images/
  schema_tableau.jpg
```

Les autres fichiers à la racine (`master.ino`, `slave.ino`, `Flux nodered`…) sont nos essais des premières séances, on les a gardés.

[drawio]: https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=schema.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%2289aqC6oDYvZXHwzcKkfq%22%3E7Zxbc5s4FIB%2FjWe6D%2FEgrvaj7Vxn2sQbp9vuo2xkTIsRK6B299evJAQGDDJusZ1syGQSc3TQ9eg7R0K4p03W2zsCg9UnbCOvpyr2tqdd91QVKJpC%2FzHJz0RiWELgENcWSjvBzP0XpXcKaezaKCwoRhh7kRsUhQvs%2B2gRFWSQELwpqi2xVyw1gA7aE8wW0NuXfnHtaJVIB6q1k98j11mlJQNzmKSsYaosWhKuoI03OZF209MmBOMo%2BbTeTpDHOi%2Ftl%2BS%2B25rUrGIE%2BVHFDZ9DRJ7m31ifqIoH53RcuJKoHSJr6NrXMIJCbI17qtlTNdrxGv2o8F%2Fzn5hVb2wzveyqp40KqUsPbxYrSFhJH597xsRP72e%2Fk9G0Z4ypdHfDBAYRiglN%2FDT6qilAoVUyPZYyJ6wBqumwiw%2F3zzwLVp1Z8KT%2BUcikZ9B6K1dXTCUvf1DphaJsDauonugmOdOL6fPD46RcsZvZVGPd89ibGL2hFttMkbj%2Bwg2gt1d6qaFJjlVV%2BvTnywuT8X5DYcDKuF3DrWj67TxY91itK%2FqgQjsMsCpt2vP0odywZxgGc0TIT1ZPl%2F7RK0sbE%2Fwd8XERNeZ9%2F0hn9dXzzXXlLcBS%2B2DQ19S%2Bbv16D2WDZmT9tKClsu4ihJmKrL3XD6O7JiPJ87Nd6Pg4jNzFodrybKsq%2B3k2zmq5xr4rbDnsTbTeaEhcJDe8PatjkgMd9%2FDx6aVxEwPXwxHjWuWk%2BsgGUozsHMcR9pvNq0ojnscRzQAcNsdie5iocRm0jkHM2PIB%2B%2BxyufxD3sFJZzUr8f7lZZqUCAYDRW5mo9l9eQyuYbiaY0js6r724Q%2FXgcI%2B7JiP%2Fn5vlwebT5F%2BuaYzWjpLp7krvNaluvav0mbuhBMJ06nHXLpOmep%2BzLyM7L4fiIQuG4k6dwDUfBV2%2BViJ%2B8k8mPMlcI3HTTgbmO4MBEHsb75cgcwzZh5PuHY4T32ysu%2F6hDcMo5%2BpkkNwHNBiIwL9MFEd49i3WTwAGFhtN3qgWYtLDy%2B%2BI%2Fsuuema1ZdnMIW27foOU0r6gpVCeyBC21zBor53CK9RxBkLRdjhZKKdZ2Y0T9qWXuZ8tdR3V%2FrNtH%2F3vWXe0z%2BITqftHTGPnE8bwxDNdj23itae6JXNisJtFsAFS9rQCI%2FKwog5iTQYUpn%2Fdz1vgj1M%2BP3akv9kmrkUGjcZ9AO9A%2FtRnfwWrl2PRYvPaBFTU%2FuBRIIIDoHOsk6DKZBd5PJT%2BE%2BW8rRchij6StP0kuzvgmzsxUQMvlCiLXcjVhczG%2Fxcn%2F0FvRj9%2BshI54G6Pw%2Fy9l4%2FdwqToBvK6qHkcyptN2D4T6qFY8L7ZxVFdH1BW0LJZjDi0j9MIew7GDsegoEb9hd4zRMWIVe9XSatZe3Pt7cxM1a5dcRArC82uzUHMETsLnJJV1bpwipd9JyEPPLAuA40It7rUNMmahoMhZQsWkeW90wWswFZVL2AFvOkaKlcmqau8%2BCCNFUsLEPreMSj445GbdLoVKMnRZjeIew9Iwwog4MMA7qpFiCmK%2BeOj8rbTXVUSvaZOiydOkiqHA8pZ4yOM%2B%2BZMw1CJQuAAmWActJYaTqppci0W2i1zJC0R6WIMDtEnHB4XhcPdONw2AGM4toJgLPvy5SfAWXbkFVPfmpxwh%2BidEQ5T1Ry1GhJeWR1PHrPIUuDfWMwGA4KiNJOujLKPyHNbLv6uWjtAok9eO1Q1CqKjh0WKXQGHXQ66BwHHWBYp6RO7hBYFVVQ8hQ8O90hHlSlJKzGDLKd7BKTaIUd7EPvZicdE3bAANnCPGiv%2FuAXfGAjSKIRO5BIBT72mTry7VQyZ%2BcPEpEwtwG9%2Bhavg7RESBapRNijWmXqmQnmZlPeiDODGsPFd4dXOHf3gv8cmhBVMwhtXW7pQHxmFq70Dd4kOqpfRTfwi13a%2Fpym3eSgaIqIS60BEcaA5PyFfgBo5RGXAmu4Dyw2ujmLP4Jg6Tys01P3SPe%2FsCT9LVvSiQGalC2xCa2aqgR5MOIZ5QyxipD8VjrkMH%2FYKMAurfQeQLP8f5OpjU%2BxpvFE3dnVOiJzCmdM5g%2FrOiK3PI%2B0gWQiaVa7TG7XYuTnBpVzIl3rkP4KTfHSUNdPC3WR85QJdpG1MSxuOIpg%2FLZG3UqD9WbqoHzM7JC%2BNjiqOkDX1d%2FTL7z0Qj8k%2Fde%2B9zv4hkIzr5Y87O3cWsssMYGEJfrwREsNqSnI3VXFOffOXb1qd9W6iV3aXeVPN5zNXelDs7gPpKhS4O%2Fpa%2FqZgH%2F4La864jPG77aWun2l9ucin2612wGgXdw3NAQ579Vz8t7oeP8KbezSvM8fVXnTe07pS6e1ETc7u9DtI7U8O5Ti4t3Kzw5QnB3aGbaRCkYgZ2%2FFGy%2BnY6%2FVsff1Wdel0XuRnSFgaqX3eOSh9p6%2BVdA%2FYajd%2BLX%2FOuJTxu8C7uTkWkf8Mz6BM9Xj5%2BTRxK81CDn9K14WOh399Y7%2Br8%2FSLk3%2F%2FJnM89F%2FYBVP3AwLGyeH9Qfn2mgpfQVLE8YnJwI7xLc88axz7qJXDbuc5BWvY3Ukf9Ukb92gLo3y%2FEnXywXyAJjHRfKqcq7HpHvfUlW7SXO%2Bkz42DFdZCruYwohals8NTlWSo8RbdiJa6ByYrELy5nFvyGanqVfOThnRq8dezvSK9%2BdOx3SzXaa%2FHbs6c%2Fz%2BC3Z1abBfZoemfJql9HSzwQ3KsGWwU9HuO2mTHHbf7Kvd%2FAc%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E