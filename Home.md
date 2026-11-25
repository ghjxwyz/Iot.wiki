
OUTPUT POUR LES ESP32:
@Mac ESP32: 24:dc:c3:14:36:a4
@Mac ESP32: 08:f9:e0:00:e2:60 
@MAC ESP32: ec:62:60:5a:78:b4 


@IPESP32: 172.18.32.101
@IPESP32: 172.18.32.132
@IPESP32: 172.18.32.124




username: syrine
password syrine123

**Moniteur de santé connecté : ESP32, MAX30102, MQTT et Node-RED**

**Aperçu du projet:**
Dans ce projet, un capteur de santé (fréquence cardiaque et SpO2) est lu par un ESP32 "Nœud Principal" qui publie les mesures en MQTT. Node-RED, hébergé sur une Raspberry Pi, les affiche sur un dashboard et déclenche une alarme visible sur le dashboard quand un seuil est dépassé. Un ESP32 "Nœud de pilotage" reçoit les ordres de Node-RED par MQTT pour allumer une LED d'alarme, et publie l'état d'un bouton poussoir qui est pris en compte dans la logique d'alarme. Enfin, un ESP32 "Nœud de diagnostic", relié au Nœud Principal en I2C, affiche l'état de fonctionnement de celui-ci sur le moniteur série, comme une valise de diagnostic automobile.

<img width="647" height="472" alt="WhatsApp Image 2026-11-25 at 21 08 20" src="https://github.com/user-attachments/assets/7369ad9d-4043-43d1-ab56-6045ba8dc766" />

> Avertissement : projet pédagogique. Les mesures ne remplacent pas un appareil médical certifié.
 
## Sommaire
1. Aperçu du projet
2. Prérequis
3. Composants nécessaires
4. Schémas électriques
5. Topics MQTT
6. Le code des ESP32
7. Le flow Node-RED et le dashboard
8. Démonstration
9. Critique et perspectives
10. Références
## 1. Aperçu du projet
 
Le système comporte trois ESP32 (FireBeetle), une Raspberry Pi 4 et un PC :
 
- **Raspberry Pi 4** : héberge le broker MQTT (Mosquitto) et Node-RED. **[À COMPLÉTER : confirmer l'IP du broker, 172.18.32.47 dans le code, et où tourne Node-RED]**
- **Nœud Principal** : lit le capteur MAX30102, publie en MQTT, et répond en I2C (esclave) au Diagnostic.
- **Nœud de pilotage** : une LED commandée par MQTT et un bouton poussoir dont l'état est publié.
- **Nœud de diagnostic** : relié au Principal en I2C, il affiche le code d'erreur et sa description sur le moniteur série.
- **PC** : accès à la Raspberry par SSH/HTTP pour opérer Node-RED.
<img width="1393" height="242" alt="architecture drawio" src="https://github.com/user-attachments/assets/b2029831-1d08-4059-ac5f-5acfa3448959" />


### Déroulement
1. Le Principal lit HR et SpO2 toutes les 4 s et les publie.
2. Node-RED compare aux seuils. Si un seuil est dépassé (et que l'état du bouton le permet), il envoie `on` sur `esp32/output` et affiche une alarme sur le dashboard.
3. Le Pilotage allume la LED. Le bouton peut aussi être utilisé depuis le dashboard comme commande manuelle de la LED.
4. En parallèle, le Principal envoie un code d'erreur au Diagnostic toutes les 2 s.
## 2. Prérequis
 
- Arduino IDE (ou PlatformIO) avec le support ESP32 : [Installer les cartes ESP32](https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0/)
- Librairies : `PubSubClient` (Nick O'Leary), `DFRobot_BloodOxygen_S` (DFRobot), `Wire` (incluse)
- Broker MQTT sur Raspberry Pi : [Installer Mosquitto](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/)
- Node-RED : [Installer Node-RED sur Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)
- Dashboard : palette `node-red-dashboard` (Menu → Manage palette)
- Comprendre MQTT : [Random Nerd Tutorials, ESP32 MQTT](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
## 3. Composants nécessaires
 
| Composant | Référence | Rôle |
|---|---|---|
| 3 × carte ESP32 | DFRobot FireBeetle ESP32| Principal, Pilotage, Diagnostic |
| Capteur de santé |  MAX30102 Heart Rate and Oximeter Sensor - DFRobot SEN0518 | Fréquence cardiaque, SpO2, température |
| Raspberry Pi 4 | | Broker MQTT + Node-RED |
| LED + résistance |  | Voyant d'alarme |
| Bouton poussoir | | Envoi de son état en MQTT |
| Breadboards, fils, câbles USB | | Montage |
 
## 4. Schémas électriques
 
![Schéma de câblage](images/02-schema.png)
*[À COMPLÉTER] Schéma réalisé avec [Cirkit Designer](https://app.cirkitdesigner.com/project) ou [Wokwi](https://wokwi.com/). Mets le lien du projet ET exporte une image, car le schéma n'est pas lisible dans le wiki sinon.*
 
| Liaison | Broches |
|---|---|
| Capteur MAX30102 ↔ Principal (I2C n°2) | SDA = 25, SCL = 26, alim + GND  |
| Principal ↔ Diagnostic (I2C) | SDA = 21, SCL = 22 par défaut, **GND commun obligatoire** |
| Bouton (Pilotage) | GPIO 25, `INPUT_PULLUP`, l'autre patte au GND |
| LED (Pilotage) | GPIO 26 → résistance → LED → GND |
 
Adresses I2C : capteur `0x57`, Principal en esclave `0x55`.
 
## 5. Topics MQTT
 
| Topic | Sens | Contenu |
|---|---|---|
| `esp32/heartrate` | Principal → Node-RED | BPM (entier) |
| `esp32/spo2` | Principal → Node-RED | SpO2 en % |
| `esp32/button1` | Pilotage → Node-RED | `down` ou `up` |
| `esp32/output` | Node-RED → Pilotage | `on` ou `off` (LED) |
 
## 6. Le code des ESP32
 
Le code complet est dans le dossier `firmware/`. Seules les parties essentielles sont expliquées ici.
 
### Nœud Principal : un code erreur réel
Le Principal est **esclave I2C** pour le Diagnostic et lui renvoie 1 octet : le code erreur. Chaque seconde, il teste la présence du capteur par un ping I2C, ce qui détecte un débranchement pendant le fonctionnement :
 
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
 
Les mesures ne sont publiées que si elles sont valides (pas de doigt = valeur ≤ 0), pour ne pas déclencher l'alarme sur une donnée invalide.
 
### Nœud de diagnostic
Il interroge le Principal toutes les 2 s (`Wire.requestFrom`) et traduit le code en texte avec `getErrorMessage()`.
 
| Code | Message affiché |
|---|---|
| 0 | Aucune erreur |
| 1 | Perte du Wifi |
| 3 | Erreur de lecture du capteur |
| 11 | Erreur de debranchement (capteur débranché) |
| *aucune réponse* | Liaison I2C avec le Principal perdue |
 
### Nœud de pilotage
Il s'abonne à `esp32/output` (`on`/`off` pilote la LED) et publie l'état du bouton (anti-rebond de 30 ms, publication uniquement sur changement).
 
## 7. Le flow Node-RED et le dashboard
 
![Screenshot du flow](images/03-flow-nodered.png)
*[À COMPLÉTER] Capture du flow. Le JSON est dans `node-red/flows.json`.*
 
Logique de l'alarme (nœud `function`) :
 
```javascript
const HR_MAX = 120;   // [À COMPLÉTER : seuil réel]
const SPO2_MIN = 92;  // [À COMPLÉTER : seuil réel]
const depasse = hr > HR_MAX || (spo2 > 0 && spo2 < SPO2_MIN);
const mute = flow.get('btn') === 'down';   // le bouton acquitte l'alarme
const alarme = depasse && !mute;
```
 
Le nœud `rbe` ne laisse passer que les changements, pour ne pas envoyer `on` en boucle.
 
Le dashboard contient :
- un **graphique** HR / SpO2 ;
- l'**état du bouton** du Pilotage ;
- un **interrupteur** qui commande la LED manuellement ;
- l'**état de l'alarme** (OK / ALARME / acquittée).
![Dashboard](images/04-dashboard.png)
 
## 8. Démonstration
 
1. Poser le doigt sur le capteur : le graphique évolue.
2. Dépasser le seuil : alarme sur le dashboard et LED allumée.
3. Appuyer sur le bouton : alarme acquittée.
4. Couper le WiFi : le Diagnostic affiche `Perte du Wifi`.
5. Débrancher le capteur : le Diagnostic affiche `Erreur de debranchement`.
## 9. Critique et perspectives
 
- Le MAX30102 est sensible aux mouvements et à la pression du doigt, donc les mesures peuvent être bruitées ou invalides.
- Le Principal fait un seul code erreur sur 1 octet : on pourrait envoyer un message plus riche (RSSI WiFi, uptime).
- Le seuil est fixe dans Node-RED : on pourrait le régler par un slider du dashboard.
- Pour le TinyML sur le Principal, l'analyse se fera sur l'ESP32, qui devra alors acquérir des données à plus haute fréquence que 1 mesure / 4 s.
- **[À COMPLÉTER]** Un paragraphe sur l'intégration dans le projet global (Home Trainer ?) avec une photo de l'emplacement des cartes.
## 10. Références
 
- [Random Nerd Tutorials : ESP32 MQTT](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
- DFRobot : wiki du capteur MAX30102 (SEN0344) **[À COMPLÉTER : lien]**
- [Documentation Node-RED](https://nodered.org/docs/) et [node-red-dashboard](https://flows.nodered.org/node/node-red-dashboard)
- [Documentation PubSubClient](https://pubsubclient.knolleary.net/)
## Structure du dépôt GitHub
 
```
README.md             (à ne pas laisser vide : titre, photo, 3 lignes de description, lien vers le wiki)
firmware/
  principal/principal.ino
  pilotage/pilotage.ino
  diagnostic/diagnostic.ino
node-red/flows.json
images/
```