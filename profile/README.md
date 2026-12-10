<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/akteroat/.github/main/profile/aktero-logo-dark.png">
  <img src="https://raw.githubusercontent.com/akteroat/.github/main/profile/aktero-logo-light.png" alt="aktero Logo" height="40">
</picture>

# aktero: MCP-Server und REST-API für BMD NTCS

**aktero** verbindet **BMD NTCS** in österreichischen und deutschen Steuerkanzleien sicher und rein lesend mit KI-Werkzeugen wie **Langdock**, **Microsoft Copilot Studio**, **Claude** und **n8n**.

## Architektur auf einen Blick

Ein kompakter Windows-Dienst am Kanzleiserver liest über ein eigenes SQL-Lesekonto definierte Daten aus BMD NTCS und baut ausschließlich eine ausgehende TLS-Verbindung über **Port 443 (`wss://`)** auf. Es wird kein Firewall-Port geöffnet, kein VPN benötigt und kein Buchhaltungsbestand dauerhaft in der Cloud gespeichert.

| Bereich | Umsetzung |
| :--- | :--- |
| **Zugriff** | Rein lesend auf feste Abfragen (Klientenstammdaten, Saldenlisten, Offene Posten), kein Schreibzugriff, keine Lohnverrechnung |
| **Schnittstellen** | MCP-Server (OAuth 2.1) für Langdock, Copilot Studio, Claude und n8n sowie REST-API für eigene Kanzlei-Skripte und Workflows |
| **Rechte & Protokoll** | Klienten- und Endpunkt-Freigaben je Mitarbeiter, eigene Rolle für IT-Betreuer ohne Dateneinsicht, verkettetes Aktivitätsprotokoll mit JSON-Export |
| **Datenschutz lokal** | Optionale lokale Pseudonymisierung direkt am Kanzleiserver (Pseudonymisierung, keine Anonymisierung im Sinne der DSGVO) |
| **Hosting & Recht** | Serverstandort **Wien (Österreich)** bei der netcup GmbH, AVV nach Art. 28 DSGVO samt Anlage 4 zur Verschwiegenheit nach § 80 Abs 5 WTBG 2017 und § 6 DSG |

## Ressourcen

| Ressource | Link |
| :--- | :--- |
| **Website & Übersicht** | [aktero.at](https://aktero.at) |
| **Dokumentation & API-Referenz** | [docs.aktero.at](https://docs.aktero.at) |
| **Sicherheitsarchitektur** | [aktero.at/sicherheit](https://aktero.at/sicherheit) |
| **Praxis-Guide (PDF)** | [aktero.at/guide](https://aktero.at/guide) |
| **Systemstatus** | [status.aktero.at](https://status.aktero.at) |
| **Kontakt** | [hello@aktero.at](mailto:hello@aktero.at) |

<sub>aktero ist ein eigenständiges Produkt von Markus Wallner (Thalgau, Österreich) und steht in keiner Verbindung zur BMD Systemhaus GesmbH. Der Quellcode ist nicht öffentlich.</sub>
