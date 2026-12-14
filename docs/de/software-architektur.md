# Software-Architektur

Der vorgesehene Datenfluss:

1. Die lokale Autodarts-API und der WebSocket liefern Board-Status und lokale Ereignisse mit geringer Verzögerung.
2. Die optionale Autodarts-Cloud-Anbindung liefert Cloud-Ereignisse und den maßgeblichen Spielstand.
3. Die Integration normalisiert relevante Informationen und veröffentlicht sie per MQTT.
4. WLED reagiert auf ausgewählte Board- und Spielereignisse.
5. Home Assistant verwendet MQTT-Daten für Dashboards und Automationen.

Die öffentliche Implementierung und ihre Schnittstellen werden nach der Code-Bereinigung hier dokumentiert. Diese Übersicht beschreibt das Architekturziel und bedeutet nicht, dass bereits alle Komponenten in diesem Repository verfügbar sind.
