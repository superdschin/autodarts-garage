# Autodarts Garage

Ein Open-Source-Projekt in Entwicklung zur Verbindung eines Autodarts-Dartboard-Setups mit MQTT, WLED und Home Assistant.

Ziel ist es, einen praxisnahen und modularen Aufbau zu dokumentieren: Autodarts überwachen, lokale und Cloud-Ereignisse verarbeiten, die Beleuchtung des Boards steuern und relevante Spieldaten im Smart Home bereitstellen.

> [!WARNING]
> **In Entwicklung – noch nicht für Installation oder produktiven Einsatz geeignet.**
> Dieses Repository befindet sich in einer frühen Entwicklungsphase. Software, Konfiguration, Dokumentation und Installation sind noch nicht vollständig und können sich jederzeit ändern. Es gibt derzeit keine stabile Version. Bitte noch nicht installieren und nicht für einen zuverlässig laufenden Dartboard-Aufbau einsetzen.

## Projektumfang

- Anbindung der lokalen Autodarts-API und WebSocket-Schnittstelle
- Anbindung von Autodarts Cloud für Ereignisse und Spielstände
- MQTT-Statusmeldungen, Ereignisse und Telemetrie
- Steuerung der WLED-Beleuchtung
- Home-Assistant-Integration und Beispiele
- Geplante Weboberfläche zur Eingabe der individuellen Einstellungen
- Dokumentation zu Hardware, Verdrahtung, Installation und Fehlersuche

## Dokumentation

- [English documentation](README.md)
- [Deutsche Dokumentation](docs/de/README.md)

## Projektstatus

Das Projekt befindet sich aktiv in Entwicklung. Als Nächstes soll eine portable Konfiguration und eine einfache Weboberfläche entstehen. Darüber sollen Nutzer ihre eigenen MQTT-Broker-Daten, Netzwerkadressen, Autodarts-Cloud-Einstellungen und WLED-Geräte eintragen können.

Die vorhandenen funktionierenden Skripte werden noch weiterentwickelt und für unterschiedliche Installationen angepasst. Sie sind **noch keine fertige, allgemein nutzbare Veröffentlichung**. Konfigurationsverwaltung, Installation, Fehlerbehandlung, Dokumentation und Datenschutzprüfung müssen noch vervollständigt werden.

Es gibt noch keine stabile Version und keine unterstützte Installationsanleitung. Eine erste nutzbare Veröffentlichung wird ausdrücklich bekannt gegeben, sobald sie bereit ist.

## Datenschutz und Sicherheit

Bitte keine Zugangsdaten, Token-Dateien, MQTT-Zugangsdaten, persönlichen Spielprotokolle, Spielerdaten, privaten IP-Adressen oder eindeutig zuordenbaren Board-Daten veröffentlichen. Beispiele dürfen nur Platzhalter und erfundene Daten enthalten. Vor Beiträgen bitte [CONTRIBUTING.md](CONTRIBUTING.md) lesen.

## Lizenz

Es wurde noch keine Lizenz ausgewählt. Solange keine Lizenz hinzugefügt wurde, erteilt dieses Repository keine Open-Source-Nutzungsrechte am Quellcode.
