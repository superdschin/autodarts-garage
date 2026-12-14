# Autodarts Cloud integration

The development implementation uses a device authorization flow and a WebSocket subscription for cloud events.

The public version must keep client configuration and tokens outside the repository. Tokens are local runtime data and must never be committed or shared.

Before publishing a working implementation, the authentication flow, endpoint usage, error handling and compatibility with Autodarts terms and APIs must be reviewed. This page will be updated with the supported setup and limitations.
