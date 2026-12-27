# Anamnet

### [⬇ Anamnet für Windows herunterladen](https://github.com/Oliver-von-Damm/anamnet/releases)

Auf der Downloadseite unter „Assets“ auf `anamnet.exe` klicken. Kostenlos, ohne Installation, Windows 10 oder 11 (64 Bit).

Anamnet erfasst die Topologie eines Netzwerks für eine Erstaufnahme: Geräte, Verbindungen, Netze und VLANs, Spanning Tree, Active Directory und Wege ins Internet.

Anamnet ist kostenlose Freeware für Windows und ein privates Projekt. Der Quellcode ist nicht öffentlich. Dieses Repository enthält Downloads, Dokumentation und die Issues.

> **Vorabversion:** Anamnet hat Version 1.0 noch nicht erreicht. Prüfe Ergebnisse, bevor du dich auf sie stützt.

![Infrastrukturdiagramm eines erfundenen Netzes: Router, Switche, Access Points, Speicher und Server mit ihren Verbindungen](bilder/infrastruktur.png)

*Infrastrukturdiagramm eines erfundenen Netzes*

## Funktionen

- Aktiver und passiver Scan
- Diagramme: Infrastruktur, Layer 2 (Spanning Tree, WLAN, Fabrics), Layer 3, Layer 4, Umgebungen
- Hostliste, Netzwerkliste und Inventar
- Auffälligkeiten, eingeteilt in Befund, Feststellung und Info
- Einzelansicht je Gerät und Gesamtbericht
- Werkzeuge: IP-Rechner, DNS, Echo/Traceroute, Signalverfolgung, SNMP, SNMP-Walk
- Export je nach Ansicht als PDF/A, SVG, draw.io, Markdown, MediaWiki, HTML, Text, PNG oder JSON

## Voraussetzungen

- Windows 10 oder 11, 64 Bit
- Eine IP-Adresse im zu untersuchenden Netz
- Für Ports, VLANs, Routen und Spanning Tree: SNMP-Zugangsdaten der Geräte
- Optional [Npcap](https://npcap.com) für den passiven Scan. Es ist nicht enthalten und hat eigene Lizenzbedingungen, auch für den kommerziellen Einsatz. Getestet mit Npcap 1.90.

Adminrechte sind normalerweise nicht nötig. Ausnahmen sind die Prüfung weiterer Internetausgänge ohne Npcap und ein Npcap, das nur für Administratoren eingerichtet ist.

## Download und erster Start

1. Lade `anamnet.exe` unter [Releases](https://github.com/Oliver-von-Damm/anamnet/releases) herunter.
2. Vergleiche die Prüfsumme mit der Angabe beim Release:
   ```powershell
   Get-FileHash .\anamnet.exe -Algorithm SHA256
   ```
3. Lege die Datei in einen eigenen, beschreibbaren Ordner und starte sie. Eine Installation gibt es nicht.
4. Wähle „Neue Datei …“ und lege unter „Konfiguration“ Scope und Methoden fest.
5. Trage die Zugangsdaten ein.
6. Wähle in der „Zentrale“ Geräte oder Netze und starte den aktiven oder passiven Scan.

Die EXE ist nicht digital signiert, Windows kann deshalb beim Start warnen. Starte sie nur, wenn sie von hier stammt und die Prüfsumme stimmt.

## Vor dem Scan lesen

**Untersuche nur Netze, für die du eine Erlaubnis hast.**

- Anamnet fragt Geräte nur lesend und gedrosselt ab. Es rät keine Passwörter und meldet sich nicht an Weboberflächen an.
- Die Abfragen können trotzdem Alarme auslösen, etwa in einem IDS. Stimme den Scan vorher ab, besonders in Netzen mit Steuerungs-, Gebäude- oder Medizintechnik.
- Allgemeine SNMP-Communities (v1/v2c) gehen im Klartext an alle Geräte im Scope. Nutze möglichst SNMPv3.
- Ein aktiver Scan startet erst, wenn du Geräte oder Netze angegeben hast. Was Geräte per SNMP melden, gehört zu jedem Scan. Die übrigen Methoden sind einzeln abwählbar.
- Die Anfragen eines Scans stehen im Anfrageprotokoll der Aufzeichnung. Die Werkzeuge unter „Tools“ schreiben kein solches Protokoll.

## Internet und Datenschutz

Anamnet enthält keine Telemetrie, keine Updateprüfung und keinen Versand von Absturzberichten. Verbindungen ins Internet entstehen so:

| Anlass | Ziel |
|---|---|
| Programmstart, höchstens alle 30 Tage | Herstellerliste der IEEE und Portregister der IANA |
| Scan | Traceroute zu einem festen Ziel, voreingestellt ein DNS-Root-Server, änderbar |
| DNS-Werkzeug, nur nach Auswahl | Öffentlicher DNS-Resolver |

Gespeichert wird lokal:

| Ort | Inhalt |
|---|---|
| Aufzeichnung `.anamnet` | Adressen, MACs, Gerätenamen, Konfigurationsstände, Anfrageprotokoll. **Nicht verschlüsselt**, kann personenbezogene Daten enthalten |
| `anamnet.config` neben der EXE | Einstellungen |
| KeePass-Datei `.kdbx` | Zugangsdaten |
| `%LOCALAPPDATA%\Anamnet\Ergebnisse` | Zwischenspeicher, höchstens zehn Ergebnisse, 30 Tage |
| `%TEMP%` | Arbeitskopien und Protokolle |

**Wichtig:** Zur automatisch angelegten `anamnet.kdbx` steht der Schlüssel lesbar in `anamnet.config`. Wer beide Dateien hat, kommt an die Zugangsdaten. Schütze den Ordner entsprechend.

## Grenzen

- Ohne SNMP-Zugang siehst du nur Adressen und Namen.
- Der passive Scan sieht nur das eigene Segment.
- Scope, Ausschlüsse und Geräteabfragen sind auf IPv4 ausgelegt. IPv6-Adressen kommen aus Nachbartabellen.
- Anamnet ist kein Schwachstellenscanner.
- Die Oberfläche gibt es nur auf Deutsch.

## Fehler und Wünsche

Melde beides über die [Issues](https://github.com/Oliver-von-Damm/anamnet/issues/new/choose). **Issues sind öffentlich:** Lade keine Aufzeichnungen, Berichte, `anamnet.config` oder `.kdbx`-Dateien hoch und schwärze Adressen, Namen und Zugangsdaten.

Sicherheitslücken bitte nur [vertraulich melden](SECURITY.md). Anamnet entsteht in der Freizeit, einen Anspruch auf Support oder Updates gibt es nicht.

## Nutzungsbedingungen

Anamnet ist privat und kommerziell kostenlos nutzbar. Es gelten die [Nutzungsbedingungen](NUTZUNGSBEDINGUNGEN.md). Die Lizenzen der enthaltenen Bibliotheken stehen im Programm unter „Lizenzhinweise“.

© 2026 Oliver von Damm
