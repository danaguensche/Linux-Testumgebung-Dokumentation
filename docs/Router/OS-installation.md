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

<img src="./img/bootsplash_v2.webp" alt="Alternativtext" width="40%">


### Dateisystem auswählen  

Ext4 vs XFS

EXT4 → bietet solide Performance, Stabilität und wird als Standard-Dateisystem in vielen Linux-Distributionen verwendet

XFS → zeichnet sich durch hohe Performance, Skalierbarkeit und effiziente Handhabung großer Dateien aus

Unsere Wahl EXT4, weit verbreiteter Standard und für Router-typische Lasten ist das Dateisystem normalerweise nicht der Flaschenhals; wichtiger sind Netzwerklast, Logs, Flash-Verschleiß und Konfiguration

EXT4 wird von der IPFire Community bevorzugt verwendet und empfohlen

Nach der Auswahl konnte die Installation erfolgreich abgeschlossen und das System neugestartet werden.

## Konfiguration

hostname: ipfire-router  
domainname: schaumIT  


#### Login als Root-Admin für die Konsole 
root-user: root  
root-password: test  

---

#### Login für WebUI
admin-user: admin  
ipfire-admin-password: test

---


### Network Configuration Type

| COLORCODE  | NETWORKTYPE  | DESCRIPTION  |
|---|---|---|
| RED  |WAN| The external network - the connection to an Internet Service Provider (ISP)  |
|  GREEN | LAN  |  The local network (LAN) - an internal private network |
|  ORANGE |  DMZ |  The DeMilitarized Zone - an unprotected network accessible from the internet |
|  BLUE |  WLAN | The wireless network - separate network for wireless clients  |

Wir haben uns für RED + GREEN entschieden, da wir nur 2 Netzwerkadapter zur Verfügung haben, und jede Zone einen eigenen Adapter benötigt.

### DRIVERS AND CARD ASSIGNMENT

Im nächsten Schritt haben wir die Netzwerkadapter für RED und GREEN ausgewählt  

CONTROLLER NAME: RTL8125  
MAC-ADRESSE GREEN: 10:5a:96:20:f6:27  

MAC-ADRESSE RED:   10:ff:e0:c3:1a:14  
CONTROLLER NAME: RTL8111  


### Address Settings

GREEN ADAPTER

IP address: 192.168.0.1  
Network Mask: 255.255.255.0  

RED ADAPTER 

Addresse über DHCP beziehen (mit Leertaste bestätigen)  

### DHCP Server Configuration

Start Address: 192.168.0.64  
End Address: 192.168.0.128  
Primary DNS: 192.168.0.1  
Secondary DNS:  
Default lease (mins): 64  
Max lease (mins): 128  
Domain Name Suffix: schaumIT  

Als nächsten Schritt testen wir ob wir mit einem Client auf die Weboberfläche von IPFire zugreifen können

https://192.168.0.1:444 auf einem Client im Browser öffnen