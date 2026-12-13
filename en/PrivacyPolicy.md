# ZBX Tool Privacy Policy

## Scope

ZBX Tool is an independent client for Zabbix servers. It has no app account, advertising, analytics, or tracking. The app does not send your monitoring data or API token to the developer.

## Servers and network requests

You choose the Zabbix server and enter its API token. The app sends the token and API requests directly to that server. Host groups, host details, metrics and alerts are loaded from that server. If you acknowledge an alert or submit a note, the app sends that change to the same server. Your server administrator controls its logs, permissions and retention.

The app asks for local network access when needed to reach a Zabbix server on your network. You can change this permission in iOS Settings. Non-local connections require HTTPS. Local HTTP transmits the token and monitoring data without encryption. Use HTTPS when possible.

## Storage and deletion

API tokens are saved in the device Keychain. Server settings and favorites are saved in the app, and snapshots of hosts, groups and alerts are cached for offline viewing. Removing a server removes its saved settings, Keychain token, associated favorites and cached snapshots from the app. Clear Cache in the profile removes local monitoring snapshots. While a server remains configured, a successful refresh can cache new snapshots. Changes already submitted to a Zabbix server are managed on that server.

## Offline demo

The demo uses sample data on your device. Demo acknowledgements, notes and favorites are discarded when you exit the demo.

## Contact

For privacy or support questions, contact 火星小刘 using WeChat (AngryMars) or the QQ group (523870446). These details are also available under About in the app. If you use a third-party messaging service, it handles that conversation under its own policies.
