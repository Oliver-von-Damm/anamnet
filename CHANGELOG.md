# Änderungsprotokoll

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
