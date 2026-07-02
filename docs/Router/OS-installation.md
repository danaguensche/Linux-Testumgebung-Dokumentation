## Installation des Betriebssystems

OS: IPFire

Choose Filesystem

Ext4 vs XFS

EXT4 → bietet solide Performance, Stabilität und wird als Standard-Dateisystem in vielen Linux-Distributionen verwende

XFS → zeichnet sich durch hohe Performance, Skalierbarkeit und effiziente Handhabung großer Dateien aus

Unsere Wahl EXT4, weit verbreiteter Standard und für Router-typische Lasten ist das Dateisystem normalerweise nicht der Flaschenhals; wichtiger sind Netzwerklast, Logs, Flash-Verschleiß und Konfiguration

EXT4 wird von der IPFire Community bevorzugt verwendet und empfohlen

Nach der Auswahl konnte die Installation erfolgreich abgeschlossen und das System neugestartet werden.

## Konfiguration

hostname: ipfire-router
domainname: schaumIT
root-password: test
ipfire-admin-password: test

Network Configuration Type

Green + Red + Orange 

| COLORCODE  | NETWORKTYPE  | DESCRIPTION  |
|---|---|---|
| RED  |WAN| The external network - the connection to an Internet Service Provider (ISP)  |
|  GREEN | LAN  |  The local network (LAN) - an internal private network |
|  ORANGE |  DMZ |  The DeMilitarized Zone - an unprotected network accessible from the internet |
|  BLUE |  WLAN | The wireless network - separate network for wireless clients  |