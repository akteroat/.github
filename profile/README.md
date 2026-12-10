<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/akteroat/.github/main/profile/aktero-logo-dark.png">
  <img src="https://raw.githubusercontent.com/akteroat/.github/main/profile/aktero-logo-light.png" alt="aktero Logo" height="40">
</picture>

# aktero: MCP-Server und REST-API für BMD NTCS

**aktero** ist ein rein lesendes Gateway mit **MCP-Server (Model Context Protocol, OAuth 2.1)** und **REST-API (`/v1`)**, das **BMD NTCS** in österreichischen und deutschen Steuerkanzleien sicher mit KI-Werkzeugen wie **Langdock**, **Microsoft Copilot Studio**, **Claude** und **n8n** verbindet.

Gateway, Web-App und Verwaltungsdatenbank laufen in **Wien (Österreich)** bei der netcup GmbH. Die Buchhaltung bleibt vollständig am Kanzleiserver und wird nicht dauerhaft in der Cloud gespeichert.

[Website](https://aktero.at) | [BMD MCP-Server](https://aktero.at/bmd-mcp-server) | [Funktionen](https://aktero.at/funktionen) | [Sicherheit](https://aktero.at/sicherheit) | [Für IT-Betreuer](https://aktero.at/it-betreuer) | [Praxis-Guide (PDF)](https://aktero.at/guide)

---

## Architektur auf einen Blick

```text
Kanzleiserver (On-Premise / IT-Partner)           aktero Gateway (Wien, AT)           KI & Kanzlei-Werkzeuge
+------------------------------------------+      +-----------------------------+     +---------------------------+
| BMD NTCS (MS-SQL)                        |      | MCP-Server (OAuth 2.1)      |     | Langdock                  |
|   -> eigenes SQL-Lesekonto               |      |   https://api.aktero.at/mcp |<--->| Microsoft Copilot Studio  |
|      (db_datareader, keine Lohn-Daten)   |      | REST-API (/v1)              |     | Claude                    |
| Windows-Dienst (NT SERVICE\aktero)       | 443  | Freigaben je Person & App   |     | n8n                       |
|   -> feste, rein lesende Abfragen        |----->| Aktivitätsprotokoll (JSON)  |     | Eigene Kanzlei-Skripte    |
|   -> optionale lokale Pseudonymisierung  |wss://| Keine Buchhaltungsdaten     |     +---------------------------+
|   -> JWS ES256 signiert, kein Inbound    | raus | dauerhaft gespeichert       |
+------------------------------------------+      +-----------------------------+
```

Ein kompakter Windows-Dienst am Kanzleiserver baut ausschließlich eine **ausgehende TLS-Verbindung über Port 443 (`wss://`)** auf. Es wird kein eingehender Firewall-Port geöffnet und kein VPN benötigt.

---

## MCP-Werkzeuge und REST-API

Alle Abfragen sind fest im Windows-Dienst definiert und strikt **rein lesend**. Die KI sieht weder Datenbankstruktur noch Passwörter und kann keine freien SQL-Befehle oder Schreibzugriffe ausführen. Lohnverrechnungs- und Gehaltsdaten sind technisch vollständig ausgenommen.

| Werkzeug (MCP) | Daten aus BMD NTCS | Status |
| :--- | :--- | :--- |
| `liste_klienten` | Klienten mit Nummer, Name (optional lokal pseudonymisiert) und Wirtschaftsjahr | Lesend, verfügbar |
| `saldenliste` | Soll, Haben und Saldo je Konto für einen Klienten und Zeitraum | Lesend, verfügbar |
| `offene_posten` | Forderungen und Verbindlichkeiten zum Stichtag, Partnernamen pseudonymisierbar | Lesend, verfügbar |
| `wirtschaftsjahre` | Übersicht der angelegten Wirtschaftsjahre je Klient | Lesend, in Vorbereitung |
| `kontenstamm` | Kontenplan mit Kontonummer, Bezeichnung, Klasse und Art | Lesend, in Vorbereitung |
| `journal` | Einzelbuchungen, filterbar nach Zeitraum und Konto | Lesend, in Vorbereitung |

### Anbindung per MCP oder REST-API

**Remote-MCP (Langdock, Microsoft Copilot Studio, Claude, n8n):**

```text
Server-URL: https://api.aktero.at/mcp
Auth:       OAuth 2.1 / OAuth 2.0 im Browser mit eigenem aktero-Konto
```

**REST-API (`/v1`) für interne Dashboards, Skripte und Workflows:**

```http
GET /v1/connections/{anschluss}/clients/1042/balances?from=2026-10-01&to=2026-10-31
```

---

## Sicherheit, Betrieb und Berufsrecht

| Bereich | Technische und rechtliche Umsetzung |
| :--- | :--- |
| **Kanzleiserver & Rechte** | Virtuelles Dienstkonto `NT SERVICE\aktero` ohne Adminrechte, eigenes MS-SQL-Lesekonto (`db_datareader`), Geräteschlüssel nach Möglichkeit nicht exportierbar im TPM |
| **Netzwerk & Transport** | Nur ausgehend über TCP Port 443 (`wss://`), System-Proxy und Windows-Zertifikatsspeicher werden unterstützt, signierte kurzlebige Nachrichten (JWS ES256) mit Replay-Schutz |
| **IT-Betrieb & Deployment** | Stille Installation und Updates als MSI-Paket (`msiexec /i ... /qn`), Verbindungstest über `aktero preflight`, Windows-Ereignisprotokoll (Ereignis-IDs 1000 bis 1004), rückstandslose Deinstallation (`msiexec /x`) |
| **Freigaben & Audit-Log** | Klienten- und Endpunkt-Freigaben je Mitarbeiter und Werkzeug, eigene Rolle für IT-Betreuer ohne Dateneinsicht, verkettetes Aktivitätsprotokoll mit JSON-Export (ohne Buchhaltungsinhalte), sofortiger Widerruf |
| **Lokale Pseudonymisierung** | Für KI-Werkzeuge (MCP) lassen sich Mandanten- und Partnernamen direkt am Kanzleiserver ersetzen (`Debitor #1`, `Klient 10001`). Rechtlich handelt es sich um eine Pseudonymisierung, keine Anonymisierung im Sinne der DSGVO |
| **Hosting, DSGVO & WTBG** | Serverstandort **Wien (Österreich)** bei der netcup GmbH; keine dauerhafte Speicherung von Buchhaltungsdaten; AVV nach Art. 28 DSGVO inkl. Anlage 4 zur Verschwiegenheit nach § 80 Abs 5 WTBG 2017 und § 6 DSG |

---

## Häufige Fragen (FAQ)

**Wie verbindet man BMD NTCS sicher mit Langdock, Microsoft Copilot Studio oder n8n?**
Über den Remote-MCP-Server von aktero (`https://api.aktero.at/mcp`) mit persönlicher OAuth-Anmeldung im Browser. Am Kanzleiserver läuft ein kleiner Windows-Dienst, der nur vordefinierte Leseabfragen gegen BMD NTCS ausführt und ausschließlich ausgehend über Port 443 kommuniziert.

**Funktioniert aktero mit BMD NTCS On-Premise und in der BMD Cloud?**
aktero ist für BMD NTCS auf einem eigenen Kanzleiserver oder bei einem externen IT-Dienstleister ausgelegt, bei dem ein Windows-Dienst mitlaufen darf. In der BMD Cloud betreibt BMD den Server selbst; dort ist der Einsatz des lokalen Dienstes nach heutigem Stand nicht möglich.

**Kann eine KI über aktero Buchungen in BMD NTCS verändern oder Lohn-Daten auslesen?**
Nein. Der Zugriff erfolgt über ein reines SQL-Lesekonto (`db_datareader`) auf fest hinterlegte Leseabfragen. Schreibbefehle sowie Lohnverrechnungs- und Gehaltsdaten sind technisch ausgeschlossen.

**Welche Firewall-Änderungen braucht der IT-Betreuer?**
Keine eingehenden Ports und kein VPN. Es reicht eine normale ausgehende HTTPS/TLS-Verbindung über Port 443 zu einer festen Zieladresse. Technische Details stehen unter [aktero.at/it-betreuer](https://aktero.at/it-betreuer).

---

## Ressourcen

| Thema | Link |
| :--- | :--- |
| **Website & Überblick** | [aktero.at](https://aktero.at) |
| **BMD MCP-Server im Detail** | [aktero.at/bmd-mcp-server](https://aktero.at/bmd-mcp-server) |
| **BMD-Schnittstelle & API-Vergleich** | [aktero.at/bmd-schnittstelle](https://aktero.at/bmd-schnittstelle) |
| **Funktionen & REST-API** | [aktero.at/funktionen](https://aktero.at/funktionen) |
| **Integrationen (Langdock, Copilot, n8n)** | [aktero.at/integrationen](https://aktero.at/integrationen) |
| **Sicherheitsarchitektur, DSGVO & § 80 WTBG** | [aktero.at/sicherheit](https://aktero.at/sicherheit) |
| **Setup & Betrieb für IT-Betreuer** | [aktero.at/it-betreuer](https://aktero.at/it-betreuer) |
| **Praxis-Guide: BMD NTCS mit KI (PDF)** | [aktero.at/guide](https://aktero.at/guide) |
| **Häufige Fragen (FAQ)** | [aktero.at/faq](https://aktero.at/faq) |
| **Systemstatus** | [status.aktero.at](https://status.aktero.at) |
| **Kontakt & Erstgespräch** | [aktero.at/kontakt](https://aktero.at/kontakt) / [hello@aktero.at](mailto:hello@aktero.at) |

<sub>aktero | Markus Wallner, Thalgau (Salzburg, Österreich) | Der Quellcode ist nicht öffentlich.</sub>
