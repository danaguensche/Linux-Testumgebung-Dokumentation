## Auswahl einer geeigneten Linux Distribution

### Ziel

Ein physisches Gerät das innerhalb des Serverprojektes als Router agiert und optional noch als Firewall konfiguriert werden kann.

### IPFire

Ein kostenloses, auf Linux basierendes Betriebsystem, welches von einer Community gepflegt wird. 
Für Sicherheit sorgt eine unabhängige, dritte Instanz, dort wird jede Änderung an der Software geprüft und freigegeben.

Kompatibilität mit Geräten von allen Herstellern ist gegeben.

IPFire bietet eine über das lokale Netzwerk erreichbare Weboberfläche mit Echtzeit-Dashboards, Traffic-Diagrammen,
Live-Bedrohungs Feeds (Firewall). Konfiguration und Wartung sind ebenso über diese Weboberfläche möglich.

Die Einrichtung einer DMZ, isolierter Gastnetzwerke und klar voneinander getrennter Zonen ist sehr einfach möglich.

Die Firewall bietet stateful packet inspection, sie analysiert jeden Datenfluss auf Bedrohungen und führt eine echtzeit deep-packet-inspection durch. Die Einrichtung dieser Firewall ist über die Weboberfläche möglich und soll intuitiv und einfach funktionieren.

### OpenWrt 

Ein kostenloses, auf Linux basierendes Betriebssystem für Router und Embedded-Systems, das von einer aktiven Community gepflegt wird.

Durch die modulare Struktur lässt sich OpenWrt flexibel anpassen und auf vielen Geräten verschiedener Hersteller einsetzen.

Die Verwaltung erfolgt über eine Weboberfläche (LuCI) oder die Kommandozeile.
Grundlegende Einstellungen wie Netzwerk und Firewall können einfach konfiguriert werden.

Die Firewall basiert auf Linux-Technologien und ermöglicht eine gezielte Steuerung des Datenverkehrs sowie die Einrichtung getrennter Netzwerke.

Über das Paketmanagement können zusätzliche Funktionen wie VPN oder Monitoring nach Bedarf installiert werden.

### OPNsense

Ein kostenloses, auf FreeBSD (Unix-artig) basierendes Betriebssystem, das als Router und Firewall für kleine bis mittlere Netzwerke entwickelt wurde.

OPNsense wird aktiv gepflegt und liefert regelmäßige Sicherheitsupdates sowie eine gut strukturierte Weboberfläche zur Verwaltung.

Die Weboberfläche bietet übersichtliche Dashboards, detaillierte Firewall- und VPN-Konfigurationen sowie Reporting und Traffic-Statistiken.

OPNsense unterstützt ausgefeilte Firewall-Regeln (stateful inspection), Intrusion-Detection/Prevention-Module und flexible Netzwerkzonen (inkl. VLANs und DMZ).

Zusätzliche Funktionen wie VPN (IPsec/OpenVPN), Proxy, Traffic-Shaping und ein Paket-Plugin-System erlauben die Erweiterung für spezielle Anforderungen

## Fazit

Wir haben uns für IPFire entschieden, da dieses Betriebssystem für unsere Zwecke alle Funktionen bietet und diese leicht verständlich dokumentiert sind. Für zukünftige, professionelle Projekte würde sich je nach Anforderungen dennoch nochmal ein Blick auf die anderen Betriebssysteme lohnen.