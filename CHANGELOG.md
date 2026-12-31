# Änderungsprotokoll

## 0.90.2 – 31.12.2026

- Netzwerkliste: weitere Netzrollen „VPN“, „RED“, „VoIP“, „HA“ und „AutoIP“, dazu Layer-2-Tunnel wie VXLAN und VPLS
- Neue Liste „QoS“ mit Voice-VLAN, Klassen, Warteschlangen und Sprachqualität, dazu passende Auffälligkeiten
- Traceroute führt auch über Router außerhalb des Scopes zu Netzen im Scope und liest MPLS-Labels (braucht Npcap)
- Hostliste, „Gegenstelle › Port“: Einträge wie „kein Link“, „LAG inaktiv“, „vSwitch“ oder das bereitgestellte WLAN statt leerer Felder
- Hostliste: „Host › Interface-Status“ ist anfangs eingeblendet und ergibt sich auch aus Antworten und der belegten Gegenstelle
- Hostliste: Portstatus von Speichersystemen (Huawei, NetApp) und von Server-Netzwerkkarten laut iDRAC und iBMC
- Layer-4-Diagramm zeigt ohne Auswahl auch Clients und offene Ports ohne gemessene Nutzer
- SNMP: neuer Versuch, wenn ein Gerät bei der ersten Abfrage einen Fehler meldet
- Mehrere falsche Gegenstellen, Standorte und Erreichbarkeiten berichtigt

## 0.90.1 – 29.12.2026

- IPv6: Scan, Listen, Layer-3-Diagramm, Signalverfolgung und Werkzeuge arbeiten auch mit IPv6
- Erreichbarkeit: Netz- und Hostliste zeigen, welche Netze der Messrechner erreicht, auch bei mehrfach vergebenen Netzen
- Netzwerkliste: Container-Netze je Wirtsystem, Speichernetze ohne Router, Netzrolle „SAN“
- Neue Liste „Routen“, Farben und Legenden für Listen
- Neue Auffälligkeiten: Netzmasken, HA-Verbund, Reserveleitungen, Einzelausfallstellen, Festplatten (SMART), USV, iDRAC und iLO, TCP-Wiederholungen, Topologieänderungen
- Auffälligkeiten: Verlauf für jeden Fehlerzähler, Tabellen statt langer Aufzählungen, Kabel mit den Ports beider Seiten
- Traceroute fragt per UDP nach, wenn ein Hop nicht auf ICMP antwortet (braucht Npcap, abschaltbar)
- Der Zwischenspeicher unter `%LOCALAPPDATA%` entfällt

## 0.90.0 – 27.12.2026

Erste öffentliche Vorabversion.

Das ausführliche Änderungsprotokoll ist im Programm eingebaut.
