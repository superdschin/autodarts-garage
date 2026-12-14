# MQTT topics

The integration is intended to publish topics below a configurable base topic. The current development setup uses the prefix `autodarts/wyse`.

Topic families include:

- device online state and heartbeat
- Autodarts service and board status
- board and visit events
- CPU and temperature telemetry
- cloud connection and match state
- dart events and normalized throw data

The final public topic reference, payload formats, retain behaviour and command topics will be added after the implementation is refactored. Do not treat this outline as a stable API.
