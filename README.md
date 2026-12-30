# HAMKAR – Enterprise Network
![HAMKAR Network Topology](01_Topologie/00_HAMKAR_Network_Topology.png)
## Projektübersicht
HAMKAR ist ein simuliertes Unternehmensnetzwerk, das mit Cisco Packet Tracer entwickelt wurde. Das Projekt demonstriert eine sichere, redundante und skalierbare Netzwerkarchitektur.

## Hauptfunktionen

- **Hohe Verfügbarkeit:** Redundante Gateways mit HSRP.
- **VLAN-Segmentierung:** Trennung verschiedener Abteilungen und Netzwerkdienste.
- **Netzwerksicherheit:** Zugriffskontrolle durch ACLs und Port Security.
- **Firewall-Schutz:** Cisco ASA Firewall mit NAT/PAT.
- **Sichere Verwaltung:** SSH-Zugriff nur für autorisierte IT-Clients.
- **Netzwerküberwachung:** SNMP Read-only-Abfragen.
- **Zeitsynchronisierung:** Zentraler NTP-Dienst.
- **DMZ-Schutz:** Kontrollierter externer Zugriff auf den Webserver.
- **Link-Aggregation:** LACP EtherChannel zwischen den Core-Switches.

## Netzwerkkomponenten
- Cisco 2911 Router (R1-HAMAKAR)
- Zwei Cisco 3560 Layer-3-Core-Switches
- Zwei Cisco 2960 Access-Switches
- ASA Firewall
- DHCP-, DNS- und NTP-Server
- FTP-Dateiserver
- DMZ-Webserver
- Clients verschiedener Abteilungen

## VLAN-Struktur

| VLAN | Name |
|---|---|
| 10 | ENGINEERING |
| 20 | SALES |
| 30 | FINANCE |
| 40 | IT |
| 50 | SERVERS |
| 60 | GUEST |
| 70 | CAD |
| 80 | HR |
| 90 | NETWORK-MGMT |
| 99 | CORE-TRANSIT |
| 999 | SINKHOLE |

## Redundanz
- Zwei Layer-3-Core-Switches
- HSRP für redundante Default Gateways
- Core-A mit Priorität 110
- Core-B mit Priorität 90
- LACP EtherChannel zwischen den Core-Switches

## Sicherheit
- VLAN-Segmentierung
- ACLs zur Zugriffskontrolle
- Isolierung des Guest-VLANs
- FTP-Zugriffsbeschränkung
- SSH-Verwaltung der Core-Switches nur durch autorisierte IT-Clients
- Port Security auf Access-A
- Unbenutzte Ports auf Access-A im VLAN 999 und administrativ deaktiviert
- ASA Firewall und NAT/PAT
- DMZ für den extern erreichbaren Webserver

## Serverdienste

| Server | IP-Adresse | Dienste |
|---|---|---|
| Main Server | 10.10.50.10 | DHCP, DNS, NTP |
| File Server | 10.10.50.20 | FTP |
| DMZ Webserver | Noch zu prüfen | HTTP, HTTPS |

## Management und Monitoring
- SSH-Zugriff auf beide Core-Switches
- SNMP Read-only-Abfragen auf Core-A und Core-B
- NTP-Zeitsynchronisierung mit dem Server 10.10.50.10

## Tests und Nachweise
Folgende Funktionen wurden getestet und dokumentiert:
- Netzwerkverbindung zwischen IT-Client und Server
- FTP-Zugriff aus autorisierten VLANs
- Blockierung des FTP-Zugriffs aus dem Guest-VLAN
- SSH-Zugriff durch autorisierte IT-Clients
- Blockierung des SSH-Zugriffs durch Nicht-IT-Clients
- HSRP-Status auf beiden Core-Switches
- SNMP-Abfragen auf Core-A und Core-B
- Externer HTTP/HTTPS-Zugriff auf den DMZ-Webserver
- NAT- und Routing-Funktion
- NTP-Synchronisierung

## Projektstruktur

```text
HAMKAR-Enterprise-Network/
│
├── HAMKAR_Enterprise_Network.pkt
├── README.md
│
├── 01 Topologie/
├── 02 Switch konfiguration/
├── 03 Router konfiguration/
├── 04 Vlan und Trunk/
├── 05 Server/
├── 06 Sicherheit/
└── 07 Tests und Nachweise/
```

## Verwendete Technologien
- Cisco Packet Tracer
- VLAN
- Inter-VLAN Routing
- HSRP
- LACP EtherChannel
- ACL
- SSH
- SNMP
- NTP
- DHCP und DNS
- NAT/PAT
- ASA Firewall

## Projektziel
Ziel dieses Projekts ist der Aufbau und die Dokumentation einer sicheren, redundanten und strukturierten Unternehmensnetzwerkumgebung.
