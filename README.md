# Autodarts Garage

An open-source project in development that connects an Autodarts dartboard setup with MQTT, WLED and Home Assistant.

The goal is to document a practical, modular setup for monitoring Autodarts, processing local and cloud events, controlling board lighting and exposing useful match information to a smart home.

> [!WARNING]
> **Work in progress – not ready for installation or productive use.**
> This repository is an early development workspace. The software, configuration, documentation and installation process are incomplete and may change at any time. There is currently no stable release. Please do not install or rely on this project for a working dartboard setup yet.

## Project scope

- Autodarts local API and WebSocket integration
- Autodarts Cloud event and match-state integration
- MQTT status, events and telemetry
- WLED lighting control
- Home Assistant integration and examples
- A planned web interface for entering installation-specific settings
- Hardware, wiring, installation and troubleshooting documentation

## Documentation

- [English documentation](docs/en/README.md)
- [Deutsche Dokumentation](README.de.md)

## Project status

Development is ongoing. The current priority is to design a portable configuration system and a simple web interface so each user can enter their own MQTT broker, network addresses, Autodarts Cloud settings and WLED device details.

The existing working scripts are still being developed and adapted. They are **not yet a finished, general-purpose release**. Configuration handling, installation, error handling, documentation and privacy checks still need work.

There is no stable version or supported installation procedure yet. A first usable release will be announced explicitly when it is ready.

## Safety and privacy

Do not commit secrets, token files, broker credentials, personal match logs, player data, private IP addresses or identifying board information. Examples must use placeholders and fictitious data only. See [CONTRIBUTING.md](CONTRIBUTING.md) before contributing.

## License

No license has been selected yet. Until a license is added, the source code is not granted an open-source license by this repository.
