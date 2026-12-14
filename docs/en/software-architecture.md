# Software architecture

The intended data flow is:

1. The local Autodarts API and WebSocket provide board status and low-latency local events.
2. The optional Autodarts Cloud connection provides cloud match events and authoritative match state.
3. The integration normalizes relevant information and publishes it to MQTT.
4. WLED reacts to selected board and match events.
5. Home Assistant consumes MQTT state for dashboards and automations.

The public implementation and its interfaces will be documented here after code review. This overview is architectural intent, not a guarantee that every component is already available in this repository.
