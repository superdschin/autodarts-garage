# MQTT-Topics

Die Integration soll Topics unterhalb eines konfigurierbaren Basis-Topics veröffentlichen. In der bisherigen Entwicklung wird das Präfix `autodarts/wyse` verwendet.

Geplante Topic-Gruppen:

- Online-Status und Heartbeat des Geräts
- Status des Autodarts-Dienstes und Boards
- Board- und Aufnahmeereignisse
- CPU- und Temperaturdaten
- Cloud-Verbindung und Spielstand
- Dart-Ereignisse und normalisierte Wurfdaten

Die endgültige Topic-Referenz mit Payload-Formaten, Retain-Verhalten und Command-Topics folgt nach der Überarbeitung der Implementierung. Diese Übersicht ist noch keine stabile API-Spezifikation.
