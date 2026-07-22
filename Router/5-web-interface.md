## DNS Konfiguration

Der Status der Namensauflösung wird oben links angezeigt.
In unserem Fall war der DNS Status broken, es muss noch ein funktionierender DNS hinzugefügt werden, Beispielsweise die 8.8.8.8 und später der DNS des Domaincontrollers. 

<img src="./img/dns_servers_v2.webp" alt="img" width="40%">

Wir haben in die obere Zeile des Formulars (IP Address) die 8.8.8.8 eingetragen und die restlichen Felder frei gelassen.

<img src="./img/dns_add_new_entry.webp" alt="img" width="40%">

---

Nachdem wir einen DNS hinzugefügt haben, konnten wir Updates über das Terminal des Routers installieren.

``` 
pakfire update
```
``` 
pakfire upgrade
```

