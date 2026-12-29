# Nutzungsbedingungen für Anamnet

Stand: 27.12.2026. Rechteinhaber: Oliver von Damm.

Diese Bedingungen gelten für die Nutzung von Anamnet. Wer Anamnet startet, erkennt sie an. Die Lizenzen der Module Dritter stehen im Programm unter „Lizenzhinweise“.

## Nutzung

Die Nutzung ist kostenlos, privat wie kommerziell, auf beliebig vielen Geräten. Alle übrigen Rechte bleiben beim Rechteinhaber. Der Quellcode wird nicht bereitgestellt.

## Weitergabe

Ohne vorherige Zustimmung des Rechteinhabers ist es nicht erlaubt, Anamnet

- zu verkaufen, zu vermieten oder in kostenpflichtige Produkte einzubinden,
- zu verändern oder unter anderem Namen anzubieten,
- selbst zum Download anzubieten. Erlaubt ist der Verweis auf die offizielle Downloadseite: https://github.com/Oliver-von-Damm/anamnet/releases

Zwingende gesetzliche Rechte, etwa aus den §§ 69d und 69e UrhG, bleiben unberührt. Für die enthaltenen Module Dritter gelten deren eigene Lizenzen; diese Bedingungen schränken sie nicht ein. Npcap ist nicht enthalten und unterliegt eigenen Bedingungen.

## Einsatz nur mit Berechtigung

Anamnet fragt Geräte in Netzen ab (SNMP, ICMP, DNS, LDAP und weitere Methoden, siehe Hilfe unter „Scannen“) und liest im eigenen Segment passiv mit. Das ist nur zulässig, wenn der Nutzer dazu berechtigt ist:

- in eigenen Netzen oder
- mit Auftrag oder schriftlicher Zustimmung des Betreibers des Netzes und der abgefragten Geräte.

Der Nutzer legt Scope, Ausschlüsse und Startbedingungen so fest, dass nur berechtigte Netze und Geräte abgefragt werden. Für die Einhaltung der dafür geltenden Gesetze, Verträge und Richtlinien ist allein der Nutzer verantwortlich.

## Was Anamnet tut und was nicht

- Anamnet liest nur. Es ändert keine Konfiguration und meldet sich an keiner Weboberfläche an. Einige Geräte fragt es nach Angaben, die sie ohne Anmeldung nennen, zum Beispiel Statusseiten; welche, steht in der Hilfe unter „Scannen“. Am Messrechner ändert es nur eins: Mit Adminrechten setzt es für kurze Zeit eine Host-Route. Seine eigenen Dateien legt es neben der EXE oder dort ab, wo der Nutzer sie speichert.
- Active Directory liest Anamnet mit der Windows-Anmeldung des Nutzers, SNMP mit den hinterlegten Zugangsdaten.
- Anamnet ist kein Portscanner: Lauschende Ports, Verbindungen und Prozessnamen übernimmt es nur, wenn das Gerät sie per SNMP selbst meldet. Was ein Gerät per SNMP meldet, gehört zu jedem Scan und lässt sich nicht einzeln abwählen; abwählbar sind die Methoden neben SNMP. Anmeldungen per 802.1X liest es nicht mit.
- Anamnet begrenzt die Zahl gleichzeitiger Anfragen und hält die Anfragen eines Scans im Anfrageprotokoll der Aufzeichnung fest. Die Werkzeuge unter „Tools“ schreiben kein solches Protokoll.
- Auch lesende Abfragen erzeugen Last und können Überwachungssysteme (z. B. IDS) auslösen. Der Nutzer stimmt Zeitpunkt und Umfang mit dem Betreiber ab.

## Datenschutz

- Eine Aufzeichnung (.anamnet) kann Daten enthalten, die sich auf Personen beziehen lassen, z. B. Adressen, MAC-Adressen und Gerätenamen von Endgeräten. Für deren Erhebung, Speicherung, Weitergabe und Löschung ist der Nutzer verantwortlich.
- Mit den Dateitools gelöschte Funde sind aus der bearbeiteten Datei entfernt; Kopien der Datei (Sicherungen, frühere Exporte, zusammengefasste Dateien) bleiben davon unberührt.
- Zugangsdaten stehen in einer verschlüsselten KeePass-Datei, nie in einer Aufzeichnung. Legt Anamnet diese Datei selbst an (anamnet.kdbx neben der EXE), steht ihr Schlüssel lesbar in anamnet.config daneben: Wer beide Dateien hat, kann die Zugangsdaten lesen. Den Schlüssel einer selbst geladenen KeePass-Datei speichert Anamnet nicht.
- Der SNMP-Walk unter „Tools“ liest potenziell alle Daten aus, die ein Gerät per SNMP hergibt. Darunter können auch Daten mit Personenbezug sein, wenn das Gerät sie meldet. Anamnet speichert diese Daten nicht.

## Verbindungen ins Internet

Anamnet überträgt keine Erhebungsdaten an Dritte. Es gibt keine Telemetrie und keine Suche nach Updates. Verbindungen ins Internet entstehen nur so:

- Herstellerliste (IEEE) und Portregister (IANA): Abruf beim Start, höchstens alle 30 Tage, über die in der Konfiguration hinterlegten Links.
- Weg ins Internet: Der aktive Scan sendet ICMP-Anfragen, ohne Antwort auch UDP-Anfragen, in Richtung des eingestellten Traceroute-Ziels. Das lässt sich abschalten.
- DNS: Fragen des Scans gehen an die DNS-Server des Messrechners. Ob diese sie weiterleiten, bestimmt deren Betreiber.
- Werkzeuge unter „Tools“: nur auf Eingabe des Nutzers, zum Beispiel eine DNS-Frage an einen öffentlichen Server.

## Support und Kontakt

Anamnet ist ein privates Projekt und wird unentgeltlich überlassen. Einen Anspruch auf Support, Fehlerbehebung, Updates oder Weiterentwicklung gibt es nicht. Fehler, Wünsche und Fragen, auch zu einer Zustimmung nach diesen Bedingungen, nimmt der Rechteinhaber hier entgegen: https://github.com/Oliver-von-Damm/anamnet/issues. Die Einträge dort sind öffentlich. Sie dürfen deshalb keine Aufzeichnungen, Zugangsdaten oder echten Adressen und Namen enthalten.

## Haftung

Ergebnisse können unvollständig oder falsch sein und ersetzen keine fachliche Prüfung. Der Rechteinhaber haftet nur für Vorsatz und grobe Fahrlässigkeit sowie bei arglistig verschwiegenen Mängeln nach den gesetzlichen Vorschriften. Unberührt bleiben die Haftung für Schäden aus der Verletzung von Leben, Körper oder Gesundheit und die Haftung nach zwingenden Gesetzen, insbesondere dem Produkthaftungsrecht.

## Änderungen und Recht

Diese Bedingungen gelten in der Fassung, die der jeweiligen Version von Anamnet beiliegt. Spätere Versionen können andere Bedingungen haben. Es gilt deutsches Recht. Zwingende Verbraucherschutzvorschriften des Landes, in dem der Nutzer lebt, bleiben unberührt.
