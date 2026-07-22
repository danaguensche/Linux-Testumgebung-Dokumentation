## Installation des Betriebssystems

OS: IPFire

Dokumentation: https://www.ipfire.org/docs/installation

### Hardware Anforderungen 

| Processor | x86_64 or ARM64 CPU with 1 GHz or better or a supported ARM SBC |
|------------|--------------------|
| Memory    | 1GB oder mehr |
| Storage   | min. 4GB Festplattenspeicher |
| Network   | min. 2 Netzwerkadapter 


### Installation

Nachdem man ein Bootmedium erstellt hat, kann man das Betriebssystem von diesem Medium aus auf eine Hardware installieren. 

<img src="./img/bootsplash_v2.webp" alt="img" width="40%">


### Dateisystem auswählen  

Ext4 vs XFS

EXT4 → bietet solide Performance, Stabilität und wird als Standard-Dateisystem in vielen Linux-Distributionen verwendet

XFS → zeichnet sich durch hohe Performance, Skalierbarkeit und effiziente Handhabung großer Dateien aus

Unsere Wahl EXT4, weit verbreiteter Standard und für Router-typische Lasten ist das Dateisystem normalerweise nicht der Flaschenhals; wichtiger sind Netzwerklast, Logs, Flash-Verschleiß und Konfiguration

EXT4 wird von der IPFire Community bevorzugt verwendet und empfohlen

Nach der Auswahl konnte die Installation erfolgreich abgeschlossen und das System neugestartet werden.


### Installation beenden

Bei der Installation wird noch nach der Auswahl der Festplattenpartition, Sprache etc. gefragt.
Nachdem diese Schritte abgeschlossen sind, sollte dieses Fenster zu sehen sein.

<img src="./img/installing_the_system.webp" alt="img" width="40%">

Nachdem die Installationen abgeschlossen sind, ist ein Neustart erforderlich.

<img src="./img/congrats.webp" alt="img" width="40%">

