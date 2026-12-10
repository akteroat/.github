<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/akteroat/.github/main/profile/aktero-logo-dark.png">
  <img src="https://raw.githubusercontent.com/akteroat/.github/main/profile/aktero-logo-light.png" alt="aktero" height="36">
</picture>

# aktero

Rein lesender **MCP-Server** und **REST-API** für **BMD NTCS** in österreichischen und deutschen Steuerkanzleien.

Mit aktero verbinden Kanzleien ihre bestehende BMD-NTCS-Datenbank (On-Premise am Kanzleiserver oder beim IT-Dienstleister) direkt mit **Langdock**, **Microsoft Copilot Studio**, **Claude**, **n8n** oder eigenen Skripten, ohne die Buchhaltung in eine Cloud zu verschieben.

## Wie es technisch funktioniert

Am BMD-Server läuft ein kleiner Windows-Dienst (`NT SERVICE\aktero`, ohne Adminrechte, Installation per MSI). Er liest über ein eigenes MS-SQL-Lesekonto (`db_datareader`) ausschließlich fest definierte Abfragen aus BMD NTCS aus und verbindet sich nur ausgehend über **Port 443 (`wss://`)** mit dem Gateway in **Wien (Österreich, netcup GmbH)**.

- **Kein offener Port, kein VPN:** Die Kanzlei-Firewall bleibt eingehend komplett geschlossen. System-Proxy und eigene Stammzertifikate aus dem Windows-Speicher werden berücksichtigt, jede Nachricht ist mit JWS (ES256) signiert.
- **Rein lesend, keine Lohn-Daten:** Keine Schreibbefehle, kein freies SQL und kein Zugriff auf Lohnverrechnungs- oder Gehaltsdaten.
- **Keine dauerhafte Speicherung:** Buchhaltungszahlen laufen am Gateway nur im Arbeitsspeicher durch. Dauerhaft protokolliert wird nur, wer wann welches Werkzeug genutzt hat (inkl. JSON-Export und Windows-Ereignisprotokoll).
- **Optionale lokale Pseudonymisierung:** Mandanten- und Partnernamen lassen sich für KI-Abfragen (MCP) noch direkt am Kanzleiserver durch Kürzel ersetzen (Pseudonymisierung, keine DSGVO-Anonymisierung).
- **DSGVO & Berufsrecht:** AVV nach Art. 28 DSGVO inkl. Anlage 4 zur Verschwiegenheit nach § 80 Abs 5 WTBG 2017 und § 6 DSG.

## Schnittstellen

- **Remote-MCP (OAuth 2.1):** `https://api.aktero.at/mcp` für Langdock, Microsoft Copilot Studio, Claude und n8n.
- **Verfügbare Leseabfragen:** `liste_klienten`, `saldenliste`, `offene_posten` (in Vorbereitung: `wirtschaftsjahre`, `kontenstamm`, `journal`).
- **REST-API (`/v1`):** Dieselben lesenden Abfragen für interne Auswertungen und eigene Workflows, z. B. `GET /v1/connections/{anschluss}/clients/{klient}/balances`.

*Hinweis zu BMD Cloud: aktero setzt voraus, dass der Dienst auf dem Server mit BMD NTCS installiert werden darf (eigener Kanzleiserver oder IT-Partner). In der BMD Cloud ist das nach heutigem Stand nicht möglich.*

## Links

- Website: [aktero.at](https://aktero.at)
- BMD MCP-Server erklärt: [aktero.at/bmd-mcp-server](https://aktero.at/bmd-mcp-server)
- BMD-Schnittstelle & API-Vergleich: [aktero.at/bmd-schnittstelle](https://aktero.at/bmd-schnittstelle)
- Funktionen & REST-API: [aktero.at/funktionen](https://aktero.at/funktionen)
- Integrationen (Langdock, Copilot, n8n): [aktero.at/integrationen](https://aktero.at/integrationen)
- Sicherheit, DSGVO & § 80 WTBG: [aktero.at/sicherheit](https://aktero.at/sicherheit)
- Setup & Betrieb für IT-Betreuer: [aktero.at/it-betreuer](https://aktero.at/it-betreuer)
- Praxis-Guide (PDF): [aktero.at/guide](https://aktero.at/guide)
- Systemstatus: [status.aktero.at](https://status.aktero.at)
- Kontakt: [hello@aktero.at](mailto:hello@aktero.at) / [aktero.at/kontakt](https://aktero.at/kontakt)

<sub>Markus Wallner, Thalgau (Österreich). Der Quellcode ist nicht öffentlich.</sub>
