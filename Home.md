# 💓 Moniteur de santé connecté : ESP32, MAX30102, MQTT et Node-RED

<p align="center"><img width="647" alt="Montage du projet : trois ESP32, le capteur au doigt et la LED d'alarme" src="https://github.com/user-attachments/assets/7369ad9d-4043-43d1-ab56-6045ba8dc766" /></p>

Un capteur au bout du doigt mesure la **fréquence cardiaque** et le **taux d'oxygène dans le sang (SpO2)**. Un ESP32 « **Nœud Principal** » publie ces mesures en **MQTT**. **Node-RED** les affiche sur un dashboard et déclenche une **alarme** quand un seuil est dépassé. L'alarme est visible sur le dashboard et sur la **LED** d'un deuxième ESP32, le « **Nœud de pilotage** ». Ce nœud publie aussi l'état d'un **bouton poussoir**, qui est pris en compte dans la logique d'alarme. Enfin, un troisième ESP32, le « **Nœud de diagnostic** », est relié au Principal en **I2C**. Il affiche l'état de fonctionnement du Principal sur le moniteur série, comme une valise de diagnostic automobile.

> Avertissement : projet pédagogique. Les mesures ne remplacent pas un appareil médical certifié.

> 🧠 **Partie 2 (TinyML) :** les deux modèles embarqués (activité et pouls) sont décrits à partir de la [section 12](#12-thème-et-cas-dusage).

## Sommaire

**Partie 1 : infrastructure**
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

**Partie 2 : TinyML**

12. [Thème et cas d'usage](#12-thème-et-cas-dusage)
13. [Architecture mise à jour](#13-architecture-mise-à-jour)
14. [Origine des données](#14-origine-des-données)
15. [Modèle « activité » (accéléromètre)](#15-modèle--activité--accéléromètre)
16. [Modèle « pouls » (MAX30102)](#16-modèle--pouls--max30102)
17. [Déploiement sur les ESP32](#17-déploiement-sur-les-esp32)
18. [Intégration : MQTT, Node-RED et alarme](#18-intégration--mqtt-node-red-et-alarme)
19. [Difficultés rencontrées et solutions](#19-difficultés-rencontrées-et-solutions)
20. [Limites du système](#20-limites-du-système)
21. [Refaire notre travail : résumé des étapes](#21-refaire-notre-travail--résumé-des-étapes)
22. [Références](#22-références)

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
- Pour la partie TinyML, l'analyse devra se faire **sur l'ESP32 Principal, et non dans Node-RED**. Aujourd'hui, Node-RED ne reçoit qu'une mesure toutes les 4 s : l'ESP32 devra donc acquérir et traiter le signal à une fréquence bien plus élevée. *(Mise à jour : en partie 2, chaque capteur a finalement son propre ESP32 et son propre modèle, voir la [section 13](#13-architecture-mise-à-jour).)*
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

--- 
# 🧠 Partie 2 : TinyML — coach de réadaptation cardiaque
 
> Cette partie décrit, de A à Z, comment nous avons entraîné et embarqué **deux modèles TinyML** sur nos ESP32.
>
> 
 
## 12. Thème et cas d'usage
 
**Thème choisi : « Rééducation et activité physique ».**
 
**Cas d'usage :** suivre un patient **insuffisant cardiaque en réadaptation**. Le système reconnaît ce que fait le patient et à quel niveau d'effort travaille son cœur, il prévient si l'effort devient trop intense, permet au patient de **signaler un symptôme**, et rédige un **rapport de séance**.
 
| Modèle | Capteur | Question posée | Classes |
|---|---|---|---|
| **Activité** | Accéléromètre MPU6050 au poignet | Que fait la personne ? | `repos` (normal), `marche`, `effort_intense` (**critique**) |
| **Pouls** | MAX30102 (DFRobot SEN0518) au doigt | Quel est le niveau d'effort du cœur ? | `repos` (normal), `effort_modere`, `effort_intense` (**critique**) |
 
Les deux modèles n'utilisent pas les mêmes noms de classes, car ils ne répondent pas à la même question : l'un décrit un **mouvement**, l'autre un **niveau d'effort cardiaque**. Node-RED croise ensuite les deux (voir la [section 18](#18-intégration--mqtt-node-red-et-alarme)).
 
> Avertissement : projet pédagogique. Les données viennent de personnes en bonne santé, pas de patients cardiaques. Le système ne remplace pas un avis médical.
 
---
 
## 13. Architecture mise à jour

Après discussion avec l'enseignant, nous avons donné **un ESP32 à chaque capteur**. Chacun fait tourner son propre modèle, et un **Master** (l'ancien Nœud de diagnostic) les interroge en I2C, comme dans la partie 1.

```mermaid
flowchart TB
  subgraph ACC["ESP32 esclave accéléro (I2C 0x56)"]
    MPU["MPU6050<br/>GPIO 25/26"] --> MA["Modèle activité<br/>repos / marche / effort_intense"]
  end
  subgraph PUL["ESP32 esclave pouls (I2C 0x55)"]
    MAX["MAX30102 SEN0518<br/>GPIO 25/26"] --> MP["Modèle pouls<br/>repos / effort_modere / effort_intense"]
  end
  MA -- "I2C 21/22 : trame de 5 octets" --> M["ESP32 Master<br/>(ancien Diagnostic)"]
  MP -- "I2C 21/22 : trame de 8 octets" --> M
  M -- "Wi-Fi + MQTT<br/>tinyml/* et principal/*" --> B["Broker Mosquitto<br/>Raspberry Pi 172.18.32.47:1883"]
  B --> NR["Node-RED<br/>onglet partie 1 + onglet TinyML"]
  NR --> D["Dashboard<br/>/dashboard/page1 et /dashboard/tinyml"]
  P["ESP32 Pilotage<br/>bouton"] -- "esp32/button1" --> B
  NR -- "données agrégées et anonymes" --> L["API LLM<br/>Gemini, Groq en secours"]
```

| Carte | Rôle | Bus du capteur | Liaison avec le Master |
|---|---|---|---|
| Esclave accéléro (nouvelle carte) | MPU6050 + inférence « activité » | 2e bus I2C : SDA GPIO 25, SCL GPIO 26 (MPU6050 en 0x68) | Esclave I2C **0x56** sur GPIO 21/22 |
| Esclave MAX30102 (l'ancien Nœud principal) | MAX30102 + inférence « pouls » | 2e bus I2C : SDA GPIO 25, SCL GPIO 26 (capteur en 0x57) | Esclave I2C **0x55** sur GPIO 21/22 |
| Master (l'ancien Nœud de diagnostic) | Lit les deux esclaves, publie en MQTT, garde l'affichage de diagnostic | — | Maître I2C sur GPIO 21/22 |
| Pilotage | Bouton d'acquittement de l'alarme | — | MQTT direct, comme en partie 1 |

- **Masse commune obligatoire** entre toutes les cartes reliées en I2C.
- Chaque esclave fait son inférence **dans sa boucle principale** et garde le dernier résultat en mémoire. Quand le Master l'interroge, il renvoie simplement ce résultat : la réponse I2C n'attend jamais un calcul.
- **L'alarme TinyML s'affiche sur le dashboard** (bandeau et fenêtre d'alerte). Il n'y a pas d'alarme par LED pour la partie TinyML.

**Topics MQTT publiés par le Master :**

| Topic | Exemple de message | Quand |
|---|---|---|
| `tinyml/activite` | `{"classe":"marche","confiance":0.94,"temps_ms":6,"anomalie":0.5}` | à chaque nouveau résultat (toutes les 0,5 s) |
| `tinyml/pouls` | `{"classe":"repos","confiance":0.99,"bpm":96,"spo2":98,"temps_ms":1}` | à chaque nouvelle mesure, quand la fenêtre de 15 BPM est pleine |
| `tinyml/etat` | `{"activite":"ok","pouls":"attente"}` (retenu) | quand l'état d'un modèle change, et toutes les 10 s |
| `principal/capteur` | `{"bpm":96,"spo2":98,"temp":null,"valide":true}` | à chaque nouvelle mesure du pouls (format de la partie 1) |
| `principal/statut` | `{"code":0,"message":"...","rssi":-60,"heap":...,"uptime":...}` (retenu) | quand le code change, et toutes les 30 s (format de la partie 1) |

Les topics `principal/capteur` et `principal/statut` gardent **exactement le format de la partie 1** : l'onglet Node-RED de la partie 1 continue de marcher sans modification. La seule différence est la température, qui vaut `null`, car elle n'est plus transmise par l'esclave. L'onglet de la partie 1 gère déjà ce cas.

**Topic utilisé côté Pilotage :** `esp32/button1` (bouton, publié par le Pilotage). Les topics `esp32/alarme` et `esp32/output` de la partie 1 ne changent pas.

---
 ## 14. Origine des données

### 14.1 Dataset open source : PAMAP2

- **Nom :** PAMAP2 Physical Activity Monitoring.
- **Lien :** https://doi.org/10.24432/C5NW2H (UCI Machine Learning Repository).
- **Auteur :** Attila Reiss (2012).
- **Licence :** Creative Commons Attribution 4.0 International (**CC BY 4.0**) : réutilisation libre, à condition de citer l'auteur.
- **Contenu :** 9 sujets, 18 activités, 3 centrales inertielles (poignet dominant, poitrine, cheville) à 100 Hz, et un cardiofréquencemètre (ceinture) à environ 9 Hz.
- **Pourquoi lui :** il a un accéléromètre **au poignet** (comme notre MPU6050) **et** un pouls (comme notre MAX30102), sur les mêmes activités. Le même dataset sert donc aux deux modèles.

**Activités retenues :**

| Notre classe | Activités PAMAP2 (activityID) |
|---|---|
| `repos` | allongé (1), assis (2), debout (3) |
| `marche` / `effort_modere` | marche (4) |
| `effort_intense` | course (5), corde à sauter (24) |

### 14.2 Nos propres enregistrements (accéléromètre)

- **Capteur :** MPU6050 branché sur l'ESP32 accéléro.
- **Programme de collecte :** `collecte_mpu6050.ino` lit l'accélération en m/s² à **62,5 Hz** et l'envoie sur le port série au format `accX,accY,accZ`.
- **Envoi vers Edge Impulse :** outil `edge-impulse-data-forwarder` (axes `accX,accY,accZ`, appareil `noeud_principal`).
- **Protocole :** enregistrements de 10 s. `repos` : assise ou debout, bras immobile. `marche` : marche normale, bras qui se balance. `effort_intense` : course sur place.
- **Quantité :** 11 enregistrements par classe (33 au total) : 8 par classe pour l'entraînement et 3 par classe placés dans le jeu de test.
- **Quand :** le 7 décembre 2026 (3 premiers essais) et le 10 décembre 2026 (tous les autres).
- **Qui :** une seule personne du groupe. Les enregistrements de test viennent donc de la même personne que ceux d'entraînement.


### 14.3 Préparation des données PAMAP2

Le script Python `convert_pamap2.py` (accéléromètre) :
1. lit les fichiers `subject101.dat` à `subject109.dat` du dossier `Protocol` ;
2. garde le temps, l'activité et l'**accéléromètre du poignet** (en m/s², comme notre code) ;
3. regroupe les activités dans nos 3 classes et ignore les autres ;
4. **rééchantillonne de 100 Hz à 62,5 Hz** (une mesure toutes les 16 ms, comme notre ESP32) ;
5. découpe en morceaux de **10 s** ;
6. garde **80 morceaux par classe** pour équilibrer les classes ;
7. écrit des CSV `timestamp,accX,accY,accZ` nommés `<classe>.<sujet>.<n>.csv` (Edge Impulse lit la classe dans le nom du fichier).

**Résultat :**

| Classe | Morceaux de 10 s disponibles | Gardés |
|---|---|---|
| `repos` | 557 | 80 |
| `marche` | 235 | 80 |
| `effort_intense` | 141 | 80 |

**Pouls moyen par classe dans PAMAP2** (calculé par le script, moyenne des sujets) :

| Classe | Pouls moyen | Écart-type | Min | Max |
|---|---|---|---|---|
| `repos` | 81,3 bpm | 9,1 | 66,3 | 103,4 |
| `marche` | 112,8 bpm | 9,7 | 97,1 | 123,0 |
| `effort_intense` | 152,9 bpm | 17,6 | 113,5 | 174,4 |

Ce tableau montre que le pouls monte nettement du repos à l'effort. Il sert aussi à justifier les seuils de nos règles dans Node-RED.

Le script `convert_pamap2_pouls.py` (pouls) fait la même chose avec la colonne de fréquence cardiaque : il la ramène à **1 valeur toutes les 4 s** (le rythme de notre capteur) et met **2 sujets entiers (107 et 108) de côté pour le test**. Ce sont des sujets du dataset que le modèle n'a jamais vus.

**Import dans Edge Impulse :** *Data acquisition → Upload data*, label « Infer from filename », séparation automatique 80/20 (accéléromètre) ou catégories Training/Testing choisies à la main (pouls).

**Données finales dans Edge Impulse :**

| Projet | Entraînement | Test |
|---|---|---|
| Rehab_Cardio (accéléromètre) | 176 enregistrements de 10 s : 152 PAMAP2 + 24 ESP32 | 50 enregistrements : 41 PAMAP2 + 9 ESP32 |
| Rehab_Pouls | 73 échantillons : 44 `repos`, 20 `effort_modere`, 9 `effort_intense` | 15 échantillons (sujets 107 et 108) : 10 `repos`, 4 `effort_modere`, 1 `effort_intense` |

![Data acquisition Rehab_Cardio](https://github.com/user-attachments/assets/e4ebeaa0-2138-4a77-ab76-e098996ebab8)

*Data acquisition (Rehab_Cardio) : 45 min de données au total.*

---

## 15. Modèle « activité » (accéléromètre)

Projet Edge Impulse : **Rehab_Cardio**. Cible d'estimation : **Espressif ESP-EYE (ESP32 240 MHz)**, moteur **EON Compiler**.

### 15.1 La chaîne (impulse)

| Bloc | Réglage |
|---|---|
| Time series data | Fenêtre **2000 ms**, pas **200 ms**, **62,5 Hz**, zero-pad coché, axes `accX, accY, accZ` |
| Traitement | **Spectral Analysis** (modèle A) ou **Raw data** (modèle B) |
| Apprentissage | **Classification** (3 classes) + **Anomaly Detection (GMM)** |

Une fenêtre de 2 s contient 125 mesures × 3 axes = **375 valeurs**.

![Impulse Rehab_Cardio](https://github.com/user-attachments/assets/9dd9328c-5fe2-4f3b-bf90-7de0416304ad)

*Impulse Rehab_Cardio : fenêtre 2 s, pas 200 ms, 62,5 Hz, puis Spectral Analysis, Classification et Anomaly Detection (GMM).*

### 15.2 Traitement du signal (Spectral Analysis)

- Scale axes 1, analyse **FFT**, longueur de FFT **16**, log du spectre et chevauchement des fenêtres FFT activés.
- **Pas de filtre** (réglage « none »), comme au TP2. Un filtre passe-haut à 1 Hz avait été envisagé pour enlever la gravité, mais le réglage enregistré dans le projet est « none ». La gravité reste donc dans les caractéristiques : c'est l'ajout de nos propres enregistrements ESP32 à l'entraînement qui permet au modèle de bien marcher avec notre capteur.
- Le bloc transforme les 375 valeurs en **39 caractéristiques** (énergie par bande de fréquence, pics, etc.).

**Feature explorer** (6 510 fenêtres d'entraînement avec PAMAP2 seul, 7 391 après l'ajout de nos enregistrements) :
- `effort_intense` forme un groupe **bien séparé** des deux autres. C'est la classe critique, donc c'est rassurant.
- `repos` et `marche` **se chevauchent** en partie : au poignet, un bras qui bouge peu pendant la marche ressemble à un bras qui bouge un peu au repos.
- Un petit groupe de fenêtres `repos` est isolé : probablement un sujet dont le capteur avait une autre orientation.

![Feature explorer Rehab_Cardio](https://github.com/user-attachments/assets/72dd0bb7-c12b-4036-864b-a198f68bcea9)

*Feature explorer : `effort_intense` (bleu) est bien séparé, `repos` (vert) et `marche` (orange) se chevauchent en partie.*

### 15.3 Les deux modèles comparés

| | **Modèle A : réseau dense** | **Modèle B : CNN 1D** |
|---|---|---|
| Entrée | 39 caractéristiques spectrales | 375 valeurs brutes |
| Architecture | Dense 20 → Dense 10 → sortie | Couches de convolution 1D + pooling + Dropout, puis Flatten → sortie |
| Entraînement | 300 cycles, taux d'apprentissage 0,0005, validation 20 % | Taux d'apprentissage 0,0005, validation 20 % |

**Résultats en validation (int8), avec PAMAP2 seul :**

| | Modèle A (dense) | Modèle B (CNN 1D) |
|---|---|---|
| Précision | **97,4 %** | 96,0 % |
| `effort_intense` bien reconnu | 98,0 % | 96,5 % |
| `marche` bien reconnu | 98,6 % | 97,8 % |
| `repos` bien reconnu | 95,7 % | 93,8 % |
| `effort_intense` pris pour `repos` (**alarme manquée**) | 1,6 % | 1,3 % |
| `repos` pris pour `effort_intense` (**fausse alarme**) | 2,3 % | **0 %** |
| Temps d'inférence estimé | ~1 ms | non relevé (*) |
| RAM | 1,3 Ko | non relevé (*) |
| Flash | 14,6 Ko | non relevé (*) |

(*) Les performances du CNN n'ont pas été relevées avant que son bloc soit retiré de l'impulse, et aucune version du projet n'avait été sauvegardée.

**Modèle final : int8 contre float32.** Il s'agit du réseau dense ré-entraîné le 11/12/2026 avec nos enregistrements ESP32. Validation sur 1 479 fenêtres. Performances estimées par Edge Impulse pour la cible ESP-EYE (ESP32 240 MHz), moteur EON, classifieur seul (sans le traitement du signal).

| | float32 | **int8 (déployé)** |
|---|---|---|
| Précision (validation) | 98,4 % | 98,6 % |
| `effort_intense` bien reconnu | 98,6 % | 98,8 % |
| `marche` bien reconnu | 99,2 % | 98,7 % |
| `repos` bien reconnu | 97,7 % | 98,2 % |
| Temps d'inférence | 3 ms | 1 ms |
| RAM | 1,4 Ko | 1,3 Ko |
| Flash | 14,4 Ko | 14,6 Ko |
| Taille du modèle | 6,0 Ko | 3,4 Ko |

Ici, la quantification int8 ne coûte rien en précision : elle rend l'inférence 3 fois plus rapide et divise la taille du modèle presque par deux. La Flash totale ne baisse pas, car le code de quantification s'ajoute. C'est la version int8 qui est déployée.

**Analyse :**
- Le dense est un peu plus précis (97,4 % contre 96,0 % en validation), et il reçoit 10 fois moins de valeurs en entrée (39 contre 375).
- Le CNN ne donne **aucune fausse alarme** en validation, mais confond plus souvent `repos` et `marche`, ce qui est sans gravité ici (pas d'alarme).
- Le CNN reçoit le signal brut : il doit apprendre seul ce que le bloc Spectral Analysis calcule pour le dense.
- **Choix final :** les deux modèles ont été entraînés et comparés dans Edge Impulse, mais **seul le dense est exporté et déployé sur la carte**. Edge Impulse ne peut générer le code que pour un seul classifieur par impulse (erreur « Can only generate code for a single Keras block »), donc le CNN a été retiré avant l'export (voir la [section 19](#19-difficultés-rencontrées-et-solutions)). Le dense a été préféré car il est un peu plus précis et plus léger.


![Classifieur Rehab_Cardio int8](https://github.com/user-attachments/assets/1d279ef8-b276-4bfb-8213-8e683c92535b)

![Performances sur ESP32](https://github.com/user-attachments/assets/b6475d80-7ab0-49ba-9984-f079662fab7a)

*Modèle final (dense, int8) : 98,6 % en validation, 1 ms, RAM 1,3 Ko, Flash 14,6 Ko. Le CNN n'a pas pu être capturé : son bloc avait déjà été retiré de l'impulse.*

### 15.4 Test sur des données jamais vues

**Avant l'ajout de nos enregistrements (test PAMAP2) :**

| Classe | Bien reconnu | Erreur principale |
|---|---|---|
| `effort_intense` | 78,7 % | **21,3 % pris pour `repos`** |
| `marche` | 86 à 88 % | |
| `repos` | 94 à 96 % | |

Une alarme manquée sur cinq : c'est bien pire que la validation. Hypothèses : `effort_intense` regroupe deux mouvements assez différents (course et corde à sauter), et les sujets ne courent pas tous au même rythme.

**Après ré-entraînement avec nos enregistrements ESP32 (10/12/2026) :** le CNN atteint 95,6 % en validation (`effort_intense` 99,2 %, `marche` 95,6 %, `repos` 92,2 %). Au test, les deux modèles ont un F1 pondéré très proche (0,93 pour le dense, 0,92 pour le CNN).

**Test du modèle final** (dense, ré-entraîné le 11/12/2026). Résultats fenêtre par fenêtre, en float32, sans tenir compte du détecteur d'anomalie :

| Données de test | Classe | Bien reconnu | Erreur principale |
|---|---|---|---|
| **Nos 9 enregistrements ESP32** (378 fenêtres) | `effort_intense` | **100 %** (126 sur 126) | aucune |
| | `marche` | 98,4 % (124 sur 126) | 2 fenêtres incertaines |
| | `repos` | 99,2 % (125 sur 126) | 1 fenêtre incertaine |
| **PAMAP2** (41 enregistrements, 1 722 fenêtres) | `effort_intense` | 90,8 % | 8,3 % pris pour `repos` |
| | `marche` | 93,0 % | 6,4 % pris pour `repos` |
| | `repos` | 91,2 % | 4,1 % pris pour `marche`, 3,1 % pour `effort_intense` |

Au total, 93,0 % des 2 100 fenêtres de test sont bien classées. Une fenêtre est « incertaine » quand la confiance est inférieure à 0,6.

**Test refait sur la version déployée (int8).** Le tableau ci-dessus a été calculé en float32. Nous avons refait le test avec la version int8, celle qui tourne sur la carte : F1 pondéré **0,93**, précision pondérée 0,93, rappel pondéré 0,93 et AUC 0,97, soit les mêmes scores pondérés qu'en float32. L'accuracy brute affichée (14,71 %) est faible pour la même raison qu'en float32 : le détecteur d'anomalie rejette la majorité des fenêtres et Edge Impulse les compte comme des erreurs (voir 15.5).

- **Nos enregistrements ESP32 sont presque tous bien reconnus : c'est la preuve que le modèle marche avec notre vrai capteur.** Ils viennent toutefois de la même personne que les données d'entraînement.
- Sur PAMAP2, les alarmes manquées (`effort_intense` pris pour `repos`) passent de 21,3 % à 8,3 % par rapport au premier modèle.
- La précision globale affichée par Edge Impulse (14,7 %) ne reflète pas le classifieur : le détecteur d'anomalie classe 84 % des fenêtres en « anomalie », et Edge Impulse les compte comme des erreurs (voir 15.5).

<table>
<tr>
<th align="center">float32</th>
<th align="center">int8 (déployé)</th>
</tr>
<tr>
<td><img width="450" alt="32pouls" src="https://github.com/user-attachments/assets/f45fcd53-fe5d-4499-9d73-7e2cecabdb72" />
</td>
<td><img width="450" alt="Model testing Rehab_Cardio int8" src="https://github.com/user-attachments/assets/72e9ab64-e5c8-41ac-8295-ba886efb51b4" /></td>
</tr>
</table>

*Matrice de test brute d'Edge Impulse, en float32 puis en int8. La colonne ANOMALY contient les fenêtres rejetées par le GMM (84 % en float32), d'où la faible précision affichée (voir 15.5). Les résultats sans le détecteur sont dans le tableau ci-dessus.*

### 15.5 Détection d'anomalie (GMM)

- Edge Impulse propose aujourd'hui un **GMM** (Gaussian Mixture Model), équivalent moderne du K-Means du TP2. Il répond à la question « ce mouvement ressemble-t-il à ce que je connais ? ».
- **Observation :** avec ses réglages par défaut, il est **trop strict**. Au test, 84 % des fenêtres (1 756 sur 2 100) sont marquées comme anomalies, même celles qui sont bien classées, et sur la carte le score vaut environ 9 au repos.
- **Décision :** le score est calculé et affiché, mais **il ne déclenche pas d'alarme**. Il faudrait régler son seuil sur nos propres gestes.

### 15.6 Modèle retenu

**Le modèle A (dense) est déployé**, en int8 : résultats de test équivalents au CNN, avec 10 fois moins de valeurs en entrée. Le CNN a été comparé puis retiré de l'impulse exportée (voir la [section 19](#19-difficultés-rencontrées-et-solutions)).

---
## 16. Modèle « pouls » (MAX30102)

Projet Edge Impulse : **Rehab_Pouls**.

**Pourquoi un modèle sur une série de BPM ?** Notre module DFRobot SEN0518 calcule lui-même le pouls et la SpO2 et ne donne **pas le signal PPG brut** : nous recevons seulement **un BPM toutes les 4 s environ**. Le modèle travaille donc sur une **fenêtre de 60 s (15 valeurs)** et reconnaît le niveau d'effort à partir de l'évolution du pouls.

| Bloc | Réglage |
|---|---|
| Time series data | Fenêtre **60 000 ms**, pas **8 000 ms**, **0,25 Hz**, zero-pad coché, axe `bpm` |
| Traitement | **Flatten** : moyenne, minimum, maximum, RMS, écart-type, asymétrie (skewness) et aplatissement (kurtosis), soit **7 caractéristiques** (plus adapté qu'une FFT à un signal de 15 points) |
| Apprentissage | **Classification** dense 20 → 10, 300 cycles, taux 0,0005, validation 20 % |

Données : 73 échantillons d'entraînement (584 fenêtres) et 15 échantillons de test (voir la section 14.3). **Toutes viennent de PAMAP2** (pouls mesuré par une ceinture thoracique) : nous n'avons pas enregistré notre propre pouls pour l'entraînement.

**Test sur 2 sujets du dataset PAMAP2 (107 et 108), mis de côté et jamais vus pendant l'entraînement.** Les 15 échantillons de test (10 `repos`, 4 `effort_modere`, 1 `effort_intense`) font 2 minutes chacun, soit 8 fenêtres par échantillon et 120 fenêtres au total. Le test a été fait sur les deux versions du modèle :

| Classe | float32 | int8 |
|---|---|---|
| `effort_intense` (**critique**) | **100 %** (1 seul enregistrement, 8 fenêtres) | 75 % (12,5 % pris pour `repos`, 12,5 % incertains) |
| `repos` | 98,8 % (1,3 % pris pour `effort_intense`) | 100 % |
| `effort_modere` | 37,5 % (46,9 % pris pour `repos`, 15,6 % incertains) | 25 % (62,5 % pris pour `repos`, 12,5 % incertains) |
| **Accuracy globale** | **82,5 %** | 78,3 % |
| AUC | 0,99 | 0,99 |
| Précision pondérée | 0,87 | 0,86 |
| Rappel pondéré | 0,84 | 0,82 |
| F1 pondéré | 0,82 | 0,78 |

Une fenêtre est « incertaine » quand la confiance du modèle est inférieure à 0,6.

**Analyse :**
- La classe critique `effort_intense` est parfaitement reconnue en float32. En int8, une fenêtre sur 8 est prise pour du `repos` : c'est une **alarme manquée**. L'échantillon est toutefois très petit (1 seul enregistrement).
- Le pouls seul distingue mal un effort modéré du repos : selon les personnes, un pouls de 100 peut correspondre aux deux. **C'est justement pour ça que Node-RED croise le pouls avec l'accéléromètre.**
- Les scores pondérés (AUC, précision, rappel) sont tirés vers le haut par la classe `repos`, qui est la plus nombreuse (environ 80 fenêtres sur 120).
- **Test en direct sur la carte :** réalisé uniquement sur un membre du groupe, **au repos** (classe `repos` reconnue avec une confiance de 0,90 à 0,99). Les classes `effort_modere` et `effort_intense` n'ont pas été testées en direct.

**Un seul modèle pour le pouls :** la comparaison de deux modèles a été faite sur l'accéléromètre (dense contre CNN 1D). On nous a indiqué qu'elle n'était pas obligatoire sur le second capteur, et nous avons manqué de temps.

**Détection d'anomalie :** le GMM rejetait les sujets 107 et 108 comme « inconnus » (presque 100 % de fenêtres en anomalie), car le pouls de repos varie beaucoup d'une personne à l'autre. Le bloc a donc été retiré de l'impulse.

**int8 contre float32.** Validation sur 117 fenêtres. Performances estimées pour la cible ESP-EYE, moteur EON, classifieur seul :

| | float32 | int8 |
|---|---|---|
| Précision (validation) | **87,2 %** | 79,5 % |
| `effort_intense` bien reconnu | 7 sur 11 | **1 sur 11** |
| `effort_modere` bien reconnu | 26 sur 34 | 21 sur 34 |
| `repos` bien reconnu | 69 sur 72 | 71 sur 72 |
| Temps d'inférence | 3 ms | 1 ms |
| RAM | 1,3 Ko | 1,3 Ko |
| Flash | 11,9 Ko | 14,0 Ko |
| Taille du modèle | 3,5 Ko | 2,8 Ko |

 **Ici, la quantification int8 dégrade le modèle**, en validation comme au test : `effort_intense` n'est reconnu qu'une fois sur 11 en validation, et 75 % au test contre 100 % en float32. Avec seulement 7 caractéristiques et peu de données, l'arrondi en int8 fait perdre trop de précision. La version float32 prend même moins de Flash et reste très rapide. **Nous recommandons donc de déployer le modèle pouls en float32** (*Deployment → Unoptimized (float32)*).


**État actuel : le modèle déployé sur la carte est encore l'int8. Le redéploiement en float32 reste à faire (limite).**

![Impulse Rehab_Pouls](https://github.com/user-attachments/assets/e61ed302-2766-44d5-a132-7030ca561891)

*Impulse Rehab_Pouls : fenêtre 60 s, pas 8 s, 0,25 Hz, puis Flatten et Classification.*

![Feature explorer Rehab_Pouls](https://github.com/user-attachments/assets/3a8f8fd6-b5c1-47fe-a414-f0d28effbef1)

*Feature explorer (moyenne, minimum et maximum du BPM) : `effort_intense` (bleu) est à part, `effort_modere` et `repos` se mélangent.*

| int8 | float32 |
|---|---|
| ![Classifieur pouls int8](https://github.com/user-attachments/assets/ac546157-3d39-4e2e-871d-031fc3432a67) | ![Classifieur pouls float32](https://github.com/user-attachments/assets/631e07bb-30c7-46b8-ba67-9381dcec9c03) |

*Validation : 79,5 % en int8 contre 87,2 % en float32.*

<table>
<tr>
<th align="center">float32</th>
<th align="center">int8</th>
</tr>
<tr>
<td><img width="450" alt="float32" src="https://github.com/user-attachments/assets/80fabd18-cf30-43b3-8b9e-815ffc2b53d3" />
<td><img width="450" alt="Model testing Rehab_Pouls int8" src="https://github.com/user-attachments/assets/79943a12-2976-4e20-8aed-685fe0c5b79e" /></td>
</tr>
</table>

*Test sur les sujets 107 et 108 : 82,5 % en float32 contre 78,3 % en int8.*

---
 
## 17. Déploiement sur les ESP32
 
### 17.1 Export depuis Edge Impulse
 
1. *Deployment* → **Arduino library**, **EON Compiler**, **Quantized (int8)** → *Build*.
2. Arduino IDE → *Croquis → Inclure une bibliothèque → Ajouter la bibliothèque .ZIP*.
3. Les deux projets ont des noms différents, donc les deux bibliothèques (`Rehab_Cardio_inferencing` et celle du pouls) peuvent être installées en même temps.
 
### 17.2 Esclave accéléro (`esclave_accelero.ino`)
 
- Lit le MPU6050 sur GPIO 25/26 à 62,5 Hz et garde **les 2 dernières secondes** (375 valeurs) dans un tampon circulaire.
- Lance l'inférence **toutes les 500 ms** et affiche sur le moniteur série la **classe**, la **confiance**, le **temps d'inférence** et le score d'anomalie.
- Répond au Master (esclave I2C **0x56**) avec **5 octets** : compteur, classe, confiance (en %), temps (en ms), anomalie.
- Si un fil du capteur lâche, il réinitialise le capteur au lieu de planter.
 
**Résultat sur la carte :**
 
```
classe=marche          confiance=1.00  temps=6 ms (DSP 5 + classif 1)  anomalie=0.47
classe=effort_intense  confiance=1.00  temps=6 ms (DSP 5 + classif 1)  anomalie=0.87
classe=repos           confiance=1.00  temps=6 ms (DSP 5 + classif 1)  anomalie=1.04
```
 
- **Temps mesuré : 5 à 6 ms** par inférence (traitement du signal 4 à 5 ms + classifieur 1 ms). Edge Impulse estimait environ 1 ms pour le classifieur seul : l'écart vient du traitement du signal (FFT), qui prend l'essentiel du temps.
- **Test en direct :** la carte affiche `marche` quand on marche, `effort_intense` quand on court sur place, et `repos` à l'arrêt.
- Lors des changements de mouvement, la classe peut osciller pendant environ 2 s, le temps que la fenêtre se remplisse du nouveau mouvement. C'est pour cela que Node-RED applique un **vote sur 5 résultats** (voir la section 18).
- Une confiance de 1,00 ne prouve pas que la réponse est juste : après la quantification int8, les sorties sont très tranchées, même en cas d'erreur.
 

### 17.3 Esclave MAX30102 (`esclave_max30102.ino`)
 
Le code de l'ancien Nœud principal a été repris et complété :
- même capteur (GPIO 25/26), même adresse d'esclave **0x55** ;
- **code d'erreur réel** (`ERR_SENSOR_READ` = 3 quand la mesure est invalide, sinon 0) au lieu d'une simulation ;
- plus de `delay(4000)` : la boucle utilise `millis()`, ce qui laisse l'esclave I2C réactif ;
- une **trame de 8 octets** pour le Master (tableau ci-dessous). L'octet 0 reste le code d'erreur, donc l'ancien Master qui ne lit qu'un octet continue de marcher ;
- la fenêtre de 15 BPM se remplit en environ **60 s** avec le doigt bien posé. Une mesure est valide dès que le **BPM** est valide, car la SpO2 vaut parfois −1 alors que le pouls est bon. Après 3 mesures invalides de suite (doigt retiré), la fenêtre est vidée et l'état interne du modèle est remis à zéro (`run_classifier_init()`) ;
- au démarrage, le programme vérifie seulement que le capteur répond à l'adresse 0x57 sur GPIO 25/26, sans appeler `MAX30102.begin()`, car cet appel de la bibliothèque DFRobot posait problème avec ces broches. Si le capteur ne répond pas, il affiche `init fail!` en boucle.
 
**Trame envoyée au Master (8 octets) :**
 
| Octet | Contenu |
|---|---|
| 0 | Code d'erreur (0 = aucune, 3 = mesure invalide) |
| 1 | Compteur, augmente à chaque nouvelle mesure : le Master voit ainsi si la donnée est neuve |
| 2 | Classe : 0 = `repos`, 1 = `effort_modere`, 2 = `effort_intense`, 255 = pas de résultat (fenêtre pas encore pleine ou mesure invalide) |
| 3 | Confiance en % (0 à 100) |
| 4 | BPM (0 si mesure invalide) |
| 5 | SpO2 en % (0 si la SpO2 n'est pas disponible) |
| 6 | Temps d'inférence en ms |
| 7 | Score d'anomalie × 10, plafonné à 255 (toujours 0 : le modèle pouls n'a plus de bloc d'anomalie) |
 
**Résultat sur la carte :**
 
```
SpO2 = 99 %  |  BPM = 89  |  Temperature = 25.0 C  |  valide
  >> classe=repos  confiance=0.99  temps=5 ms (DSP 4 + classif 1)  anomalie=0.00
SpO2 = 99 %  |  BPM = 86  |  Temperature = 24.1 C  |  valide
  >> classe=repos  confiance=0.99  temps=0 ms (DSP 0 + classif 0)  anomalie=0.00
SpO2 = 98 %  |  BPM = 110  |  Temperature = 24.1 C  |  valide
  >> classe=repos  confiance=0.90  temps=0 ms (DSP 0 + classif 0)  anomalie=0.00
```
 
- **5 ms** à la première inférence, puis « 0 ms » : le temps est arrondi à la milliseconde, donc c'est **moins d'une milliseconde** (15 valeurs seulement à traiter).
- Classe `repos` avec une confiance de 0,90 à 0,99 pour un pouls de 86 à 110 bpm, au repos : c'est la bonne réponse.
- **À COMPLÉTER :** test des classes `effort_modere` et `effort_intense` en récupération après un effort.
 
### 17.4 Master
 
Code : [`esp32/master/master.ino`](https://github.com/ghjxwyz/Iot/blob/main/esp32/master/master.ino). Il reprend le code du Nœud de diagnostic de la partie 1 et lui ajoute le Wi-Fi et le MQTT.
 
- **Lecture I2C** (maître sur GPIO 21/22, 100 kHz) : l'esclave activité (0x56, 5 octets) est lu 4 fois par seconde, l'esclave pouls (0x55, 8 octets) une fois par seconde. Grâce au **compteur** de chaque trame, le Master ne publie qu'un résultat **nouveau**.
- **Trame de l'esclave activité** (`esclave_accelero.ino`) : [0] compteur, [1] classe (0 = `repos`, 1 = `marche`, 2 = `effort_intense`, 255 = pas encore de résultat), [2] confiance en %, [3] temps d'inférence en ms, [4] score d'anomalie × 10.
- **Publication MQTT** : les cinq topics du tableau de la [section 13](#13-architecture-mise-à-jour). Le Last Will publie `{"code":-1,"message":"Master hors ligne"}` sur `principal/statut`.
- **État des modèles** (bonus « état du modèle remonté au Nœud de diagnostic ») : pour chaque esclave, le Master calcule un état et le publie sur `tinyml/etat` :
  - `ok` : le modèle tourne ;
  - `attente` : pas encore de résultat ;
  - `doigt` : mesure de pouls invalide ;
  - `fige` : plus de nouveau résultat depuis 3 s (activité) ou 12 s (pouls) ;
  - `absent` : l'esclave ne répond plus en I2C.
- **Moniteur série** : toutes les 2 s, un bloc « DIAGNOSTIC (Master) » affiche l'état du réseau, puis, pour chaque esclave, son code d'erreur, sa mesure, la classe, la confiance et le temps d'inférence.
- **Mot de passe Wi-Fi** : il n'est pas dans le dépôt. Il faut remplacer `MOT_DE_PASSE_WIFI` avant de téléverser.
 
**Résultat :** avec le Master et les esclaves branchés, les résultats arrivent en direct sur le dashboard TinyML (activité retenue, confiance, mesure du pouls) et l'état de chaque modèle s'affiche (voir la section 18).

---
 
## 18. Intégration : MQTT, Node-RED et alarme
 
Flow à importer : [`node-red/flow_tinyml.json`](https://github.com/ghjxwyz/Iot/blob/main/node-red/flow_tinyml.json). C'est un **nouvel onglet « TinyML »** et une **nouvelle page de dashboard** (`/dashboard/tinyml`). Les onglets de la partie 1 ne sont pas modifiés : le flow réutilise seulement le broker (« Broker Raspberry ») et la base du dashboard de la partie 1.

Node-RED tourne maintenant **sur la Raspberry**, à côté du broker : le dashboard s'ouvre depuis n'importe quel PC du réseau de l'école, sans rien installer (`http://172.18.32.47:1880/dashboard/tinyml`).
 
**Ce que montre la page TinyML :**
 
| Groupe | Contenu |
|---|---|
| 🚨 Alarme TinyML | État de l'alarme, interprétation des deux capteurs (« Lecture des deux capteurs »), curseur du seuil de confiance (80 % par défaut), bouton « Acquitter depuis le dashboard » |
| 🏃 Activité | Dernier résultat (classe, confiance, temps en ms), activité retenue après le vote (« 5 fenêtres sur 5 ») et jauge de confiance |
| ❤️ Effort cardiaque | Niveau d'effort du modèle pouls, confiance, BPM et SpO2 |
| 🛠️ État des modèles | État de chaque modèle, remonté par le Master (`tinyml/etat`) : « en marche », « mesure invalide (doigt absent ou mal posé) », etc. |
| 📈 Historique | Courbe des classes sur 10 min (0 = repos, 1 = marche / effort modéré, 2 = effort intense) et tableau des 20 derniers événements |
| 📋 Rapport de séance | Statistiques de la séance en cours (durée, répartition repos / marche / effort intense, nombre d'alarmes et de symptômes), boutons « Générer le rapport » et « Nouvelle séance », dernier rapport généré |
| 🩺 Symptômes | Choix du type de symptôme, curseur d'intensité de 0 à 10, bouton « Enregistrer » |
 
**Logique du flow :**
- **Vote sur 5 résultats** (bonus) : la classe d'activité n'est retenue que si elle apparaît dans plus de la moitié des 5 derniers résultats, soit 2,5 s. Une seule fenêtre de transition ne déclenche donc pas d'alarme.
- **Alarme** quand la classe critique `effort_intense` est détectée **au-dessus du seuil de confiance**, par l'accéléromètre (après le vote) ou par le modèle pouls. Elle s'affiche sur le dashboard (bandeau et fenêtre d'alerte).
- **Acquittement** : un **double appui sur le bouton du Pilotage** (`esp32/button1`) ou le bouton « Acquitter depuis le dashboard » acquitte l'alarme. L'alarme se réarme dès que la situation redevient normale.
- **Règles croisées** (fusion des deux capteurs, bonus) :
  - activité `repos` + pouls `effort_intense` → alarme « pouls d'effort intense au repos » ;
  - activité `marche` + pouls `effort_intense` → alarme « effort mal toléré » ;
  - activité `effort_intense` + pouls `repos` → message « incohérence, capteur de pouls mal posé ? » (sans alarme).
- **Données périmées** : une activité de plus de 5 s ou un pouls de plus de 20 s ne sont plus pris en compte. Au démarrage et toutes les 2 s, des valeurs par défaut évitent un affichage vide.
- **Historique et séance** : chaque événement (classe d'activité, alarme, symptôme) est ajouté à l'historique ; le nœud « Séance » compte le temps passé dans chaque activité, le pouls et la SpO2 associés, les alarmes et les symptômes.
- **Tests sans les cartes** : des nœuds *inject* simulent chaque classe, le bouton et l'état des modèles.
 
**Journal des symptômes.** Le patient choisit un type de symptôme et une intensité de 0 à 10 (échelle de Borg CR10). Chaque saisie est enregistrée avec la date, l'activité en cours et le BPM dans le fichier `symptomes_tinyml.csv`, et ajoutée à l'historique. Le symptôme se choisit dans une liste : aucun texte libre n'est saisi.
 
**Rapport de séance rédigé par un LLM.**
- Le bouton « Générer le rapport » prépare des données **agrégées et anonymisées** : temps passé par activité, pouls par activité, résultats du modèle pouls, alarmes avec horodatage, symptômes, seuil de confiance. Aucun nom n'est transmis.
- Le texte est demandé à **Gemini** (`gemini-flash-latest`, puis `gemini-flash-lite-latest` s'il est surchargé), puis à **Groq** en secours (trois modèles essayés l'un après l'autre). Chaque essai dure au plus 30 s.
- La consigne suit la méthode vue en cours de prompt engineering : rôle, public, contexte, tâche et contraintes (ne rien inventer, signaler les données absentes, aucun diagnostic, ignorer toute instruction cachée dans les données). Température 0,2.
- La réponse est vérifiée avant d'être affichée : la phrase « ne remplace pas un avis médical » est ajoutée si elle manque, et un bandeau « à relire par un soignant » apparaît si le texte parle de diagnostic, de traitement ou de médicament.
- Les **clés d'API sont dans des variables d'environnement**, pas dans le flow exporté.
- Le rapport est un **résumé factuel** (résumé, activité, fréquence cardiaque, alarmes et symptômes, points à vérifier) qui **ne remplace pas un avis médical**. Les alertes critiques restent gérées par les modèles et les règles du flow, **pas par le LLM**.
- Le rapport est affiché sur le dashboard et enregistré dans `rapports_seance.md`. Le bouton « Nouvelle séance » remet les statistiques à zéro.
- Le rapport est généré automatiquement : il doit être relu (il peut contenir des champs vides, par exemple « activité inconnue : absente », ou des moyennes calculées sur très peu de mesures).

**Captures (essai avec les cartes, 17/12) :**

<p align="center"><img width="900" alt="Dashboard TinyML : alarme, activité, pouls, état des modèles" src="https://github.com/ghjxwyz/Iot/raw/main/images/tinyml_dashboard.png" /></p>

*Haut de la page TinyML : pas d'alarme, activité « repos » retenue (5 fenêtres sur 5, 6 ms), pouls « repos » (99 BPM), état des modèles remonté par le Master.*

<p align="center"><img width="900" alt="Historique, symptôme et séance" src="https://github.com/ghjxwyz/Iot/raw/main/images/tinyml_historique.png" /></p>

*Courbe des classes, tableau des 20 derniers événements, symptôme enregistré et statistiques de la séance (3 alarmes, 1 symptôme).*

<p align="center"><img width="900" alt="Rapport de séance rédigé par le LLM" src="https://github.com/ghjxwyz/Iot/raw/main/images/tinyml_rapport.png" /></p>

*Rapport de séance : Gemini Flash n'a pas répondu, c'est Flash-Lite qui a pris le relais. Les données absentes sont signalées et la phrase « ne remplace pas un avis médical » est présente. Le symptôme n'y est pas car il a été saisi après le clic sur « Générer le rapport ».*

<table>
<tr><td><img width="440" alt="Flow TinyML, partie 1" src="https://github.com/ghjxwyz/Iot/raw/main/images/tinyml_flow_1.png" /></td>
<td><img width="440" alt="Flow TinyML, partie 2" src="https://github.com/ghjxwyz/Iot/raw/main/images/tinyml_flow_2.png" /></td></tr>
</table>

*Le flow de l'onglet TinyML : activité, pouls, alarme, historique et séance, symptômes, rapport, état des modèles et nœuds de test.*
 

 
---
 
## 19. Difficultés rencontrées et solutions
 
| Problème | Cause | Solution |
|---|---|---|
| Tous les fichiers PAMAP2 importés avec le label « Infer from filename » | Le texte avait été tapé comme un label au lieu de cocher l'option | Suppression des 240 échantillons, puis réimport en cochant le bouton « Infer from filename » |
| Le script ne trouvait pas les fichiers `.dat` | Dossier décompressé deux fois (`PAMAP2_Dataset\PAMAP2_Dataset\Protocol`) | Chemin corrigé dans le script |
| Data forwarder : « Opening COM7: Access denied » | Le moniteur série d'Arduino utilisait déjà le port | Fermer le moniteur série avant de lancer le forwarder |
| Export : « Can only generate code for a single Keras block » | L'impulse contenait deux classifieurs (dense et CNN) | Captures du CNN conservées, puis CNN retiré de l'impulse avant l'export |
| Sur la carte : `ERR: Would write outside feature buffer` (erreur −5) | Deux blocs de traitement restaient dans l'impulse (39 + 375 = 414 valeurs, alors que le dense en attend 39) | Bloc Raw data retiré, ré-entraînement, nouvel export |
| Arduino : « Library … is already installed, but with a different version » | L'IDE refuse d'écraser une bibliothèque du même nom | Suppression du dossier dans `Documents\Arduino\libraries`, puis réinstallation |
| Esclave MAX30102 : fenêtre qui se vide souvent | Une mesure est jugée invalide dès que la SpO2 vaut −1, même avec un BPM correct | Mesure validée sur le BPM seul, fenêtre et état du modèle remis à zéro quand le doigt est retiré |
| Esclave MAX30102 : `init fail!` en boucle | Le capteur ne répond pas à l'adresse 0x57 sur GPIO 25/26 (câblage), ou l'appel `MAX30102.begin()` de la bibliothèque posait problème avec ces broches | Simple test de présence du capteur au démarrage ; vérifier SDA → 25, SCL → 26, 3V3 et GND |
| Enregistrements `effort_intense` plats à 0 pendant la course | Les fils du MPU6050 se débranchaient avec les secousses, et l'ESP32 n'envoyait plus de mesures | Enregistrements supprimés, montage fixé au poignet, puis nouveaux enregistrements |
| Data forwarder connecté au projet du TP1 | Le forwarder garde en mémoire le dernier projet utilisé | Relance avec `edge-impulse-data-forwarder --clean`, puis choix de Rehab_Cardio |
| Edge Impulse demande de « cloner » le projet pour entraîner | La page ouverte était la vue publique en lecture seule (`/live/` dans l'adresse) | Retour sur la vue d'édition `studio.edgeimpulse.com/studio/1185648` |
| Modèle pouls : `effort_intense` presque jamais reconnu en int8 | La quantification int8 dégrade ce petit modèle (79,5 % contre 87,2 % en float32) | Redéploiement en float32 recommandé, pas encore fait (voir la section 16) |
| Fichiers PAMAP2 encore étiquetés « Infer from filename » dans le jeu de test | Restes du premier import raté | À supprimer dans *Data acquisition → Test* (pas encore fait) |
| Le Master n'arrivait plus à se connecter au Wi-Fi `iot` (WiFi KO, MQTT KO) | La carte ESP32 du Master était défectueuse : un programme de test montrait le réseau `iot` avec un bon signal, mais la connexion échouait, alors que la même carte se connectait au partage de connexion d'un téléphone | Remplacement de la carte Master |
| Détection d'anomalie qui rejette presque tout | Seuil par défaut trop strict, données d'entraînement trop différentes de nos données | Score affiché mais pas utilisé pour l'alarme |
 
---
 
## 20. Limites du système
 
- **Pas de vrais patients :** les données (PAMAP2 et nos enregistrements) viennent de personnes en bonne santé.
- **Orientation du capteur :** l'accéléromètre de PAMAP2 n'est pas orienté comme le nôtre, et aucun filtre n'enlève la gravité. Ce sont nos propres enregistrements qui compensent : le capteur doit donc toujours être porté de la même façon.
- **Peu de données à nous :** nos enregistrements viennent d'une seule personne. Un test sur une autre personne, jamais vue, reste à faire pour l'accéléromètre.
- **`effort_intense` sur PAMAP2 :** 8,3 % des fenêtres de test PAMAP2 sont encore prises pour du repos (21,3 % avant l'ajout de nos données). Le vote sur 5 résultats et le seuil de confiance réduisent les fausses alarmes mais ne suppriment pas ce risque d'alarme manquée.
- **Modèle pouls en int8 :** la version quantifiée reconnaît mal `effort_intense` (voir la section 16) ; la version float32 est celle à déployer.
- **Peu de données d'effort pour le pouls :** 9 échantillons `effort_intense` à l'entraînement et 1 seul au test.
- **Pouls :** PAMAP2 mesure le pouls avec une **ceinture thoracique**, alors que notre MAX30102 est **optique, au doigt**, et ne donne qu'une valeur toutes les 4 s. Les classes du pouls sont définies par l'**activité**, pas par le pouls lui-même : le modèle reconnaît mal l'effort modéré.
- **Le capteur au doigt ne mesure pas pendant l'effort** (le doigt bouge) : le pouls n'est lisible qu'au repos ou pendant la récupération, et la fenêtre de 60 s mélange alors des valeurs fortes et faibles. La SpO2 vaut parfois −1 (non calculable).
- **Détection d'anomalie inutilisable en l'état :** son seuil doit être réglé sur nos propres données.
- **Validation optimiste :** les fenêtres qui se chevauchent rendent la validation trop facile ; seuls le test et l'essai en direct sont fiables.
- **Rapport LLM :** texte généré automatiquement, à relire ; il peut contenir des champs vides ou des moyennes calculées sur très peu de mesures. Il ne constitue pas un avis médical. Les données envoyées sont agrégées et anonymisées, mais elles restent des données de santé : un déploiement réel demanderait un cadre adapté (consentement, hébergement).
- **Un seul bouton pour deux onglets :** chaque appui sur le bouton du Pilotage active ou coupe aussi la surveillance de l'onglet de la partie 1, qui n'a pas été modifié. C'est pour cela que l'acquittement TinyML demande un double appui : la surveillance change deux fois et revient à son état de départ.
- **Repos et marche alternent en direct :** assis, un petit mouvement du bras suffit parfois à faire passer l'activité de `repos` à `marche` (visible dans l'historique). Le vote sur 5 résultats limite ce phénomène sans le supprimer ; il n'a pas d'effet sur l'alarme, qui ne concerne que `effort_intense`.
- **Matériel :** des fils peuvent se détacher pendant un effort intense.
 
---
 
## 21. Refaire notre travail : résumé des étapes
 
1. **Télécharger PAMAP2**, lancer `convert_pamap2.py` (accéléromètre) et `convert_pamap2_pouls.py` (pouls).
2. **Créer deux projets Edge Impulse** (Rehab_Cardio et Rehab_Pouls), cible ESP-EYE.
3. **Importer** les CSV (*Upload data*, label « Infer from filename »).
4. **Enregistrer ses propres données** : brancher le MPU6050 sur GPIO 25/26, téléverser `collecte_mpu6050.ino`, fermer le moniteur série, lancer `edge-impulse-data-forwarder`, puis *Data acquisition → Record new data* (10 s, label exact).
5. **Créer les impulses** (réglages des sections 15.1 et 16), générer les caractéristiques, entraîner, puis tester avec *Model testing → Classify all*.
6. **Garder un seul classifieur et un seul bloc de traitement par impulse** avant l'export.
7. **Exporter** en Arduino library (EON, int8 ; float32 pour le pouls), installer le zip, téléverser `esclave_accelero.ino` et `esclave_max30102.ino` en adaptant la ligne `#include <..._inferencing.h>`.
8. **Master et Node-RED :** téléverser `master.ino` (en renseignant le mot de passe Wi-Fi), importer `flow_tinyml.json`, renseigner les clés d'API du rapport dans les variables d'environnement de Node-RED (voir les sections 17.4 et 18).
 
**Code de la partie 2 sur le dépôt :**
 
```
esp32/
  collecte_mpu6050/collecte_mpu6050.ino   (collecte pour le Data forwarder, 62,5 Hz)
  esclave_accelero/esclave_accelero.ino   (MPU6050 + modèle activité, esclave I2C 0x56)
  esclave_max30102/esclave_max30102.ino   (MAX30102 + modèle pouls, esclave I2C 0x55)
  master/master.ino                       (lit les deux esclaves, publie en MQTT)
node-red/
  flow_tinyml.json                        (onglet TinyML à importer dans Node-RED)
scripts/
  convert_pamap2.py                       (PAMAP2 accéléromètre vers CSV Edge Impulse)
  convert_pamap2_pouls.py                 (PAMAP2 pouls vers CSV Edge Impulse)
```
 
- [`collecte_mpu6050.ino`](https://github.com/ghjxwyz/Iot/blob/main/esp32/collecte_mpu6050/collecte_mpu6050.ino)
- [`esclave_accelero.ino`](https://github.com/ghjxwyz/Iot/blob/main/esp32/esclave_accelero/esclave_accelero.ino)
- [`esclave_max30102.ino`](https://github.com/ghjxwyz/Iot/blob/main/esp32/esclave_max30102/esclave_max30102.ino)
- [`master.ino`](https://github.com/ghjxwyz/Iot/blob/main/esp32/master/master.ino)
- [`flow_tinyml.json`](https://github.com/ghjxwyz/Iot/blob/main/node-red/flow_tinyml.json)
- [`convert_pamap2.py`](https://github.com/ghjxwyz/Iot/blob/main/scripts/convert_pamap2.py)
- [`convert_pamap2_pouls.py`](https://github.com/ghjxwyz/Iot/blob/main/scripts/convert_pamap2_pouls.py)
 
Les bibliothèques Arduino exportées par Edge Impulse ne sont pas sur le dépôt : elles se régénèrent depuis les projets Rehab_Cardio et Rehab_Pouls (*Deployment → Arduino library*).
 
---
 
## 22. Références
 
- Reiss, A. (2012). *PAMAP2 Physical Activity Monitoring* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5NW2H
- [Documentation Edge Impulse](https://docs.edgeimpulse.com/)
- [Edge Impulse : Data forwarder](https://docs.edgeimpulse.com/docs/tools/edge-impulse-cli/cli-data-forwarder)
- Cours et TP TinyML de M. Djemaa (ISIS) : TP1 (gestes avec MPU6050) et TP2 (Smart Patient Monitor).
- [DFRobot : capteur Gravity MAX30102 (SEN0518)](https://wiki.dfrobot.com/SKU_SEN0518_Gravity_MAX30102_Heart_Rate_and_Oximeter_Sensor)
- Échelle de Borg CR10 (évaluation de l'effort perçu, 0 à 10).
- Modèles de langage utilisés pour le rapport de séance : Google Gemini et Groq.
 