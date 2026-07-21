## Installation

Zentyal läuft on top auf einer Ubuntu server edition und verwendet immer die LTS (Long Term Support) Versionen.

Zentyal sollte exklusiv auf einer physischen oder virtuellen Maschine installiert werden, d.h. es sollte nur eine Instanz der Distribution in einem Netzwerk vorhanden sein.

### Schritte

Diesen Befehl im Linux-Terminal eingeben um den Installationsscript herunterzuladen
```
wget https://raw.githubusercontent.com/zentyal/zentyal/master/extra/ubuntu_installers/zentyal_installer_8.1.sh
```

Ausführrechte auf die Datei geben

```
sudo chmod u+x zentyal_installer_8.1.sh
```

Den Skript ausführen

```
sudo ./zentyal_installer_8.1.sh
```

Auswählen ob man eine grafische Oberfläche installieren möchte oder nicht 

```
Do you want to install the Zentyal Graphical environment? (n|y) y
```

Wir haben die grafische Oberfläche mitinstalliert

```
Installation complete, you can access the Zentyal Web Interface at:

* https://<zentyal-ip-address>:8443/
```

Über diese URL ist das Webinterface nun im lokalen Netzwerk erreichbar, in unserem Fall wird als IP-Adresse die 192.168.0.5 eingesetzt, also die IP-Adresse die wir für den Ubuntu Server konfiguriert haben.

Im Login-Screen des Webinterfaces kann man sich nun mit dem Ubuntu System-User einloggen.
Jeder Benutzer der in der Sudo-Gruppe des Systems ist, kann sich dort anmelden.

Als nächster Schritt würde die Konfiguration erfolgen.