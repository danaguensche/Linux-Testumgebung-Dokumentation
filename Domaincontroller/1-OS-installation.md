## Linux Ubuntu Server 

 

### Systemvoraussetzungen 


- Root Zugriff auf die Linux Distribution 

- Zugriff auf die Windows-Domäne/Domänencontroller (muss im Netzwerk erreichbar sein) 

- FQDN des Servers (vollständiger DNS-Name z.B. Server01.ausbildung.test) 

### Betriebssystem installieren 

1. „Try or install Ubuntu Server“ auswählen 

2.  Sprache und Tastaturlayout auswählen 

3. Ubuntu Server (minimized) auswählen -> Installiert die Minimalversion von Ubuntu ohne GUI 

4. Network Configuration 

IPv4 Methode  

-> Automatisch (DHCP) wenn IP Adresse über den DHCP Server bezogen sein soll  

-> Manuell wenn IP Adresse statisch sein soll  

Manuelle Konfiguration 

<img src="./img/1.png" alt="img" width="40%">


Subnetz -> Wird im xxx.xxx.xxx.xxx/xx Format eingetragen  

Adresse -> die IP-Adresse die der Server haben soll (hierbei darauf achten, dass diese Adresse im Netzwerk noch nicht vergeben wurde) 

Gateway -> typischerweise die erste Adresse im Adressbereich des Netzwerkes    

Nameserver -> der DNS Server der verwendet werden soll  
die IP-Adresse des Servers auf dem sich das DNS im Netzwerk befindet, falls keiner existiert kann auch die 8.8.8.8 verwendet werden, das ist der DNS Server von Google, bzw. können auch beide Adressen mit einem Komma separiert verwendet werden um bei einem Ausfall vom eigenen DNS Server eine alternative zu haben
Suchdomänen -> z.B. ausbildung.test  (Muss als Suchdomäne konfiguriert werden, kann freigelassen werden, Suchdomänen sind dazu da um unvollständige Hostnamen automatisch zu ergänzen)  

Proxy-Adresse:  
Kann freigelassen werden  

Mirror Adresse:  
Warten bis es fertig ist, falls es fehlschlägt überspringen  

Speicherplatzkonfiguration:  
Sollte bereits richtig voreingestellt werden insofern keine besondere Anforderung erfüllt werden soll -> erledigt  

### Profile Configuration

<img src="./img/2.png" alt="img" width="40%">

---

Ubuntu Pro Setup -> skip  

OpenSSH-Server installieren -> JA  
	
SSH ist wichtig um später einen Fernzugriff zu ermöglichen  

### Keine Internetverbindung?

```
Ping –c 4 8.8.8.8 
```
-> schickt 4 Pakete an den Googleserver  

```
Ping –c 4 192.168.1.10 
```

-> PC im Netzwerk pingen (in diesem Beispiel DNS Server)  

```
Ping –c 4 google.com 
```
-> testen ob DNS funktioniert  

#### Netzwerkstatus anzeigen

```
Ip a 
```
-> zeigt IP Adressen und aktive Schnittstellen an  
Nmcli device status -> zeigt an ob die Schnittstellen verbunden sind  

```
Sudo nano /etc/netplan*.yaml 
```
->Netplan konfigurieren  
Für eine statische IP könnte die Konfiguration ungefähr so aussehen  

```
network:
  version: 2
  ethernets:
    enp2s0: 		#Schnittstellenname anpassen
      dhcp4: no
      addresses:
        - 192.168.0.5/24
        nameservers:
          addresses:
            - 8.8.8.8
        routes:
          - to: default
            via: 192.168.0.1
```

DANACH  

```
Sudo netplan apply  
```

```
sudo netplan try 
```

-> Wenn es einen YAML Fehler gibt, wird Netplan apply eine Meldung anzeigen, dann könnte dieser Befehl nützliche Informationen liefern  

AUF EINRÜCKUNGEN ACHTEN!  

