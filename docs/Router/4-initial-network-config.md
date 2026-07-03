### Network Configuration Type

<img src="./img/network_configuration_menu.webp" alt="img" width="40%">


| COLORCODE  | NETWORKTYPE  | DESCRIPTION  |
|---|---|---|
| RED  |WAN| The external network - the connection to an Internet Service Provider (ISP)  |
|  GREEN | LAN  |  The local network (LAN) - an internal private network |
|  ORANGE |  DMZ |  The DeMilitarized Zone - an unprotected network accessible from the internet |
|  BLUE |  WLAN | The wireless network - separate network for wireless clients  |

Wir haben uns für RED + GREEN entschieden, da wir nur 2 Netzwerkadapter zur Verfügung haben, und jede Zone einen eigenen Adapter benötigt.

<img src="./img/drivers_card_assign.webp" alt="img" width="40%">

### DRIVERS AND CARD ASSIGNMENT

Im nächsten Schritt haben wir die Netzwerkadapter für RED und GREEN ausgewählt  

<img src="./img/assign_cards.webp" alt="img" width="40%">

CONTROLLER NAME: RTL8125  
MAC-ADRESSE GREEN: 10:5a:96:20:f6:27  

MAC-ADRESSE RED:   10:ff:e0:c3:1a:14  
CONTROLLER NAME: RTL8111  

<img src="./img/select_NIC.webp" alt="img" width="40%">


### Address Settings

<img src="./img/addr_settings.webp" alt="img" width="40%">


GREEN ADAPTER

IP address: 192.168.0.1  
Network Mask: 255.255.255.0  

<img src="./img/interface_greenV2.webp" alt="img" width="40%">


RED ADAPTER 

Addresse über DHCP beziehen (mit Leertaste bestätigen)  

<img src="./img/interface_red_dhcp_rapid_commitV2.webp" alt="img" width="40%">


### DHCP Server Configuration

Start Address: 192.168.0.64  
End Address: 192.168.0.128  
Primary DNS: 192.168.0.1  
Secondary DNS: 8.8.8.8
Default lease (mins): 64  
Max lease (mins): 128  
Domain Name Suffix: schaumIT  

<img src="./img/dhcp_server_green_v3.webp" alt="img" width="40%">


Als nächsten Schritt testen wir ob wir mit einem Client auf die Weboberfläche von IPFire zugreifen können

https://192.168.0.1:444 auf einem Client im Browser öffnen