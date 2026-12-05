# Architekturentscheidungen

Dieses Dokument hält die zentralen Entscheidungen für Lares mit kurzer Begründung fest.

## Inhaltsverzeichnis

- [ADR-001: Projektname "Lares"](#adr-001-projektname-lares)
- [ADR-002: Funktionsorientierte Subdomains](#adr-002-funktionsorientierte-subdomains)
- [ADR-003: MQTT als Integrationsbus](#adr-003-mqtt-als-integrationsbus)
- [ADR-004: modbus-proxy vor Sungrow](#adr-004-modbus-proxy-vor-sungrow)
- [ADR-005: InfluxDB nur auf NAS](#adr-005-influxdb-nur-auf-nas)
- [ADR-006: Custom Code für Vallox, WeeWX und Meross](#adr-006-custom-code-für-vallox-weewx-und-meross)
- [ADR-007: Externe Erreichbarkeit strikt minimieren](#adr-007-externe-erreichbarkeit-strikt-minimieren)
- [ADR-008: Authentik für alle internet-erreichbaren Oberflächen](#adr-008-authentik-für-alle-internet-erreichbaren-oberflächen)
- [ADR-009: Blink als akzeptierte Cloud-Ausnahme](#adr-009-blink-als-akzeptierte-cloud-ausnahme)
- [ADR-010: Wetterdaten mit WeeWX an mehrere Dienste veröffentlichen](#adr-010-wetterdaten-mit-weewx-an-mehrere-dienste-veröffentlichen)
- [ADR-011: Hybride Meross-Integration (HA-Kontrolle + Cloud-MQTT-Metriken)](#adr-011-hybride-meross-integration-ha-kontrolle--cloud-mqtt-metriken)
- [ADR-015: DNS-Interception für Meross via dnsmasq (abgelöst)](#adr-015-dns-interception-für-meross-via-dnsmasq)
- [ADR-012: Energieflüsse doppelt visualisieren (HA + Grafana Sankey)](#adr-012-energieflüsse-doppelt-visualisieren-ha--grafana-sankey)
- [ADR-013: Sungrow-Integration als off-the-shelf Image](#adr-013-sungrow-integration-als-off-the-shelf-image)
- [ADR-014: NAS-zentrierte Service-Verteilung](#adr-014-nas-zentrierte-service-verteilung)
- [ADR-018: Exakte Image-Versionierung und Release-gesteuertes Bridge-Build](#adr-018-exakte-image-versionierung-und-release-gesteuertes-bridge-build)
- [ADR-019: Störungsüberwachung mit Pushover und Alerta-Posteingang](#adr-019-störungsüberwachung-mit-pushover-und-alerta-posteingang)
- [ADR-021: Automatische SemVer-Releases mit release-please (Pilot grafana-config)](#adr-021-automatische-semver-releases-mit-release-please-pilot-grafana-config)

## ADR-001: Projektname "Lares"

- Status: Angenommen
- Kontext: Gewünscht war ein prägnanter, nicht zu technischer Name mit Augenzwinkern.
- Entscheidung: Projektname ist `Lares`.
- Begründung: Historische Referenz auf die römischen Schutzgottheiten des Hauses; passt zur Funktion als stille, dauerhafte Heimzentrale.

## ADR-002: Funktionsorientierte Subdomains

- Status: Angenommen
- Kontext: Subdomains sollen auf Funktion statt Tool-Namen verweisen.
- Entscheidung:
  - `home.schubs.net` für Home Assistant
  - `cockpit.schubs.net` für Grafana
- Begründung: Höhere semantische Stabilität bei späterem Toolwechsel; bessere Verständlichkeit für Nutzer.

## ADR-003: MQTT als Integrationsbus

- Status: Angenommen
- Kontext: Heterogene Feldprotokolle (Modbus, Luxtronik, proprietär, HTTP-Push) sollen vereinheitlicht werden.
- Entscheidung: MQTT ist zentraler Transport- und Integrationskanal.
- Begründung: lose Kopplung, gute Beobachtbarkeit, standardisierte Weiterverarbeitung in Home Assistant.

## ADR-004: modbus-proxy vor Sungrow

- Status: Angenommen
- Kontext: Sungrow-Modbus-Verbindung zeigte in der Vergangenheit Empfindlichkeit.
- Entscheidung: `modbus-proxy` wird zwischen Inverter und Client(s) geschaltet.
- Begründung: Serialisierung und Stabilisierung von Modbus-Zugriffen; Schutz vor Konkurrenzzugriffen.

## ADR-005: InfluxDB nur auf NAS

- Status: Angenommen
- Kontext: Ursprünglich standen zwei InfluxDB-Instanzen (Pi + NAS) zur Diskussion.
- Entscheidung: Eine produktive InfluxDB auf dem NAS; direkte Writes/Reads über LAN.
- Begründung: geringere Komplexität, keine Replikationsverwaltung, klarer Datenspeicherort.
- Trade-off: Bei NAS-Ausfall pausiert Zeitreihenaufnahme temporär.

## ADR-006: Custom Code für Vallox, WeeWX und Meross

- Status: Angenommen
- Kontext: Für Vallox, WeeWX und Meross sind Anpassungen erforderlich, die nicht durch Standard-Images abgedeckt sind.
- Entscheidung:
  - Vallox: Eigene schlanke Python-Bridge (`vallox2mqtt`) mit Dockerfile
  - WeeWX: Custom Image basierend auf `felddy/weewx:latest` mit vorgeinstalliertem `gettext-base` und `weewx-mqtt-subscribe` sowie custom entrypoint für `envsubst`-Templating
  - Meross: Custom Image basierend auf [meross2homie](https://github.com/Depau/meross2homie)
    mit eigenem entrypoint.sh (auto-Discovery beim Start) und discover.py
    (einmaliger Cloud-Login zur UUID/Key-Ermittlung)
- Erweiterungen:
  - `vallox2mqtt`: Publiziert zusätzlich `active_alarm_count` (Integer, ≥ 0) via `get_alarms(skip_solved=True)` der Vallox-API; bei API-Fehler wird das Feld weggelassen (kein Default-Override)
  - `luxtronik2mqtt`: Publiziert zusätzlich `temperature_hot_water_setpoint` (°C float, aus Holdings `hot_water_setpoint`) und `backup_heater_active` (0/1, aus SHI-Input `heatpump_zwe1_status`, ZWE1-Status, FW ≥ 3.90.1)
- Begründung:
  - Vallox: Kein etabliertes Standard-Image für Vallox->MQTT in dieser Zielarchitektur; einheitliche Datenführung über MQTT, volle Kontrolle über Topics und Polling; `active_alarm_count` ermöglicht Grafana-Alerting ohne String-Felder
  - Luxtronik: `temperature_hot_water_setpoint` ermöglicht dynamischen Warm­wasser-Alert (Ist minus Soll), der automatisch mit Controllereinstellungen mitzieht; `backup_heater_active` direkt aus SHI-Interface, kein Operating-Mode-Integer-Mapping nötig
  - WeeWX: MQTT-Subscribe-Erweiterung nicht über PyPI verfügbar, muss aus GitHub installiert werden; envsubst-Templating vereinfacht Konfiguration; Custom Image reduziert Container-Startzeit durch vorgeinstallierte Abhängigkeiten
  - Meross: meross2homie bietet Homie-konforme MQTT-Topics; custom entrypoint ermöglicht automatische UUID/Key-Discovery beim ersten Start ohne manuelle Konfiguration

## ADR-007: Externe Erreichbarkeit strikt minimieren

- Status: Angenommen
- Kontext: Sicherheit und Datenschutz haben hohe Priorität.
- Entscheidung: Nur funktional notwendige UIs werden über Traefik publiziert; interne Integrationsdienste bleiben intern.
- Begründung: kleinere Angriffsoberfläche, klare Trennung von Datenebene und Zugriffsebene.

## ADR-008: Authentik für alle internet-erreichbaren Oberflächen

- Status: Angenommen
- Kontext: Einheitliches SSO und Zugriffsmanagement bereits im Einsatz.
- Entscheidung: `home.schubs.net` und `cockpit.schubs.net` hinter Authentik.
- Begründung: konsistente Sicherheitspolitik, zentrale Identitätsverwaltung.

## ADR-009: Blink als akzeptierte Cloud-Ausnahme

- Status: Angenommen
- Kontext: Blink bietet keine vollwertige lokale API.
- Entscheidung: Einbindung über Home Assistant Blink-Integration trotz Cloud-Abhängigkeit.
- Begründung: vorhandene Hardware soll weitergenutzt werden; Cloud-Anteil ist auf diesen Teilbereich begrenzt und transparent dokumentiert.

## ADR-010: Wetterdaten mit WeeWX an mehrere Dienste veröffentlichen

- Status: Angenommen
- Kontext: Wetterdaten aus Ecowitt sollen kostenlos und vertrauenswürdig geteilt werden, mit besonderem Fokus auf den deutschsprachigen Raum.
- Entscheidung: WeeWX wird als Weiterleitungs-Hub eingesetzt; Zielplattformen sind AWEKAS, Windy.com, Weather Underground, CWOP/APRS und OpenWeatherMap.
- Begründung: Entkopplung zwischen lokalem Smart-Home-Pfad und externer Veröffentlichung, flexible Mehrfach-Uploads, etablierte Open-Source-Komponente.

## ADR-011: Hybride Meross-Integration (HA-Kontrolle + Cloud-MQTT-Metriken)

- Status: Angenommen (aktualisiert: Cloud-Anbindung statt lokaler DNS-Interception)
- Kontext: Vier Meross-Einzelsteckdosen (2x MSS310, 2x MSS315) sollen in die Energieauswertung einfließen. Ziel ist direkter Metrik-Flow zu InfluxDB ohne HA als Middleman, während HA die Steuerung behält. DNS-Interception (ADR-015) wurde verworfen, da sie die Meross App (Remote-Steuerung, Firmware-Updates) blockiert und dnsmasq als Single-Point-of-Failure fuer das gesamte Heimnetz fungiert.
- Entscheidung: Dual-Path-Integration:
  - Steuerung/Automatisierung: `meross_lan` in Home Assistant
  - Energiemetriken: `meross2mqtt` (Cloud-Anbindung via `meross_iot.MerossManager`) → Mosquitto → Telegraf → InfluxDB
- Anbindung: `meross2mqtt` verbindet sich dauerhaft zur Meross Cloud und liest Energiemetriken (Spannung, Strom, Leistung, Tages- und Gesamtverbrauch) per Polling. Die Bridge ist rein lesend; Steuerung erfolgt ausschliesslich ueber `meross_lan` in HA.
- Begründung: Kein Eingriff in die Netzwerkinfrastruktur (kein dnsmasq, kein TLS-Trick). Meross App bleibt vollstaendig nutzbar (Remote-Steuerung, Firmware-Updates). Metriken fliessen weiterhin direkt NAS → InfluxDB ohne HA als Middleman. Einziger Trade-off: Metrik-Pfad haengt von Meross Cloud-Verfuegbarkeit ab.

## ADR-012: Energieflüsse doppelt visualisieren (HA + Grafana Sankey)

- Status: Angenommen
- Kontext: Gewünscht ist eine grafische Darstellung der Energieflüsse aller relevanten Geräte und Sensordaten.
- Entscheidung: Home Assistant Energy Dashboard für operative Sicht und Grafana Sankey-Diagramm für detaillierte Flussvisualisierung.
- Begründung: Kombination aus einfacher Tagesansicht und tiefer Analyse, ohne auf ein einziges Frontend beschränkt zu sein.

## ADR-013: Sungrow-Integration als off-the-shelf Image

- Status: Angenommen
- Kontext: Für Sungrow SH8.0RT existiert ein etabliertes Community-Image `bohdan0/sungrow2mqtt`. Eine custom Bridge wurde prototypisch entwickelt und getestet.
- Entscheidung: Verwendet wird das off-the-shelf Image `bohdan0/sungrow2mqtt`. Die custom Bridge in `bridges/sungrow2mqtt/` wird archiviert für potenzielle spätere Verwendung.
- Begründung: ADR-006 beschränkt custom Code auf vallox2mqtt. Für Sungrow steht ein funktionierendes Standard-Image zur Verfügung, das Wartungsaufwand minimiert und Community-Support bietet. Die custom Bridge bleibt als Referenz verfügbar.

## ADR-014: NAS-zentrierte Service-Verteilung

- Status: Angenommen
- Kontext: Ugreen NAS (Intel N100, 8GB RAM) bietet deutlich mehr Rechenleistung als Raspberry Pi 4. Alle Geräte befinden sich im selben LAN mit statischen IPs.
- Entscheidung:
  - **NAS (192.168.178.163)**: Mosquitto, alle MQTT-Bridges, WeeWX, Telegraf, InfluxDB
  - **Pi (192.168.178.69, Coolify)**: Home Assistant, Grafana, Traefik, Authentik (nur öffentlich zugängliche Dienste)
- Begründung:
  - NAS-Hardware leistungsstärker für Integrationsdienste und Datensammlung
  - Zentralisierung von MQTT-Bus und Zeitreihen-Verarbeitung auf NAS reduziert Netzwerkverkehr
  - Pi wird zu leichtem Reverse-Proxy-Host für öffentliche Exposition
  - Home Assistant auf Pi kommuniziert über LAN mit MQTT-Broker auf NAS
  - Trennung von Datenebene (NAS) und Zugriffsebene (Pi) bleibt gewahrt
- Trade-off:
  - Bei NAS-Ausfall fallen alle Integrationsdienste aus (MQTT, Bridges, Telegraf)
  - Home Assistant bleibt lokal bedienbar, verliert aber MQTT-Daten-Feed
  - Erhöhte Netzwerklatenz zwischen HA (Pi) und MQTT (NAS) im Vergleich zu lokaler Deployment-Option

## ADR-015: DNS-Interception für Meross via dnsmasq

- Status: Abgelöst durch ADR-011 (Cloud-Anbindung)
- Kontext: Urspruenglich sollte dnsmasq iot.meross.com auf den NAS umleiten, damit Meross-Geraete den lokalen Mosquitto-Broker nutzen.
- Grund fuer Abloesung:
  - FritzBox 7590 AX unterstuetzt nur einen einzigen DNS-Server (kein Sekundaer-DNS-Fallback moeglich).
  - Globaler DNS-Override blockiert die Meross App vollstaendig (kein Remote-Zugriff, keine Firmware-Updates).
  - dnsmasq als Single-Point-of-Failure fuer das gesamte Heimnetz ist nicht akzeptabel.
- Nachfolger: ADR-011 (aktualisiert) — Cloud-Anbindung via `meross_iot.MerossManager`.

## ADR-016: Cloud-abhängige Skoda Enyaq Integration (skoda2mqtt)

- Status: Angenommen
- Kontext: Der Skoda Enyaq bietet kein lokales LAN-API. Fahrzeugdaten (Ladestatus, SoC, Reichweite) und Steuerkommandos (Start/Stop, Ladelimit) sind ausschließlich über die mySkoda Cloud API erreichbar. Das Fahrzeug wird mit dem Original-ICCB-Ladekabel an einer CEE-Steckdose geladen (keine Smart-Wallbox).
- Entscheidung: Eigene Python-Bridge `skoda2mqtt` (analog zu `luxtronik2mqtt` und `vallox2mqtt`):
  - Liest alle 60 Sekunden via `myskoda`-Bibliothek (community reverse-engineered OAuth2/OIDC) den Fahrzeugzustand
  - Publiziert als JSON-Blob auf `ev/skoda/state` (retain=True) → Telegraf → InfluxDB
  - Abonniert `ev/skoda/command` für Steuerkommandos (start_charging, stop_charging, set_charge_limit)
  - Benötigt Python 3.13 (myskoda-Anforderung, abweichend von anderen Bridges mit 3.12)
- Begründung:
  - Einheitliches Muster: gleicher Bridge-Ansatz wie alle anderen lares-Integrationen
  - EVCC als Alternative verworfen: erfordert Smart-Wallbox für Steuerung, kein Mehrwert ohne diese
  - Cloud-Abhängigkeit ist bewusste Ausnahme, analog zu ADR-009 (Blink) und ADR-011 (Meross)
- Einschränkungen (ICCB ohne Smart-Wallbox):
  - Keine Ladestromregelung (kW-Drosselung) möglich
  - Kein PV-Überschuss-Laden möglich
  - Start/Stop und Ladelimit (SoC%) funktionieren vollständig
- Erweiterbarkeit: Ein Shelly EM an der CEE-Steckdose kann als separater Telegraf-Consumer (`ev/charger/power_w`) ergänzt werden ohne Code-Änderung an der Bridge.
- **Nachtrag — Auth-Resilienz und Lockout-Prävention:** Skodas Identity-Backend sperrt Accounts bei wiederholten fehlgeschlagenen Logins (community-gemeldete Rate-Limits und Account-Locks). Die Bridge unterscheidet Auth-Fehler (`AuthorizationFailedError`, `AuthorizationError`, `CSRFError`, `TermsAndConditionsError`, `MarketingConsentError`, `TokenExpiredError`) von transienten Verbindungsfehlern und behandelt sie mit einem zweistufigen Backoff: Fast-Tier (bis zu `AUTH_MAX_RETRIES` schnelle Wiederholungen mit exponentiellem Backoff bis 300s), dann Cooldown-Tier (beginnend bei `AUTH_COOLDOWN_BASE` Sekunden, verdoppelnd bis `AUTH_COOLDOWN_MAX`). Mit `AUTH_COOLDOWN_MAX_RETRIES=0` (Standard) läuft der Cooldown-Tier unbegrenzt; ein positiver Wert stoppt die Bridge dauerhaft nach N Cooldown-Fehlern — der Prozess bleibt jedoch aktiv (kein Exit), damit `restart: unless-stopped` die Zähler nicht zurücksetzt. Auth-Status wird retained auf `ev/skoda/status` publiziert (`ok`, `auth_retry`, `auth_error`, bei finalem Stop zusätzlich `final: true`) und fließt wie alle anderen Messwerte über MQTT → Telegraf → InfluxDB → Grafana.

## ADR-017: FRITZ!Smart Energy 250 Integration via fritz2mqtt

- Status: Angenommen
- Kontext: Der FRITZ!Smart Energy 250 ist am digitalen Haushaltsstromzähler befestigt und misst bidirektional Netzbezug und Einspeisung. Die Daten sollen in InfluxDB persistiert und in Grafana visualisiert werden. Eine Abhängigkeit von Home Assistant soll vermieden werden.
- Entscheidung: Eigene Python-Bridge `fritz2mqtt` (analog zu `luxtronik2mqtt`):
  - Pollt alle 60 Sekunden die lokale FritzBox AHA-HTTP-API via `pyfritzhome`
  - AVM exponiert eine physische Device-Entity (mit Batteriestand) und zwei virtuelle Powermeter-Entities (Bezug, Einspeisung) — die Bridge erkennt diese capability-basiert ohne Namens-Hardcoding
  - Publiziert JSON-Blob auf `energy/fritz/state` (retain=True) → Telegraf → InfluxDB
  - Grafana-Alert bei Batteriestand < 20% via Pushover
  - Der 250 liefert nur kumulative kWh (Zählerstand), keinen Momentanwert; Leistung wird per `derivative()` in Flux berechnet
- Begründung:
  - Einheitliches Bridge-Muster, keine HA-Abhängigkeit
  - Lokale AHA-API (kein Cloud-Zwang), FritzBox 7590 AX bereits im Netz
  - `pyfritzhome` ist aktiv gewartet und wird intern auch von der HA fritzbox-Integration genutzt
  - Spike hat Kompatibilität mit FritzOS 8.25 bestätigt

## ADR-018: Exakte Image-Versionierung und Release-gesteuertes Bridge-Build

- Status: Angenommen (für `grafana-config` teilweise abgelöst durch ADR-021)
- Kontext: Alle `docker-compose.yml`- und `docker-compose.pi.yml`-Einträge referenzierten bisher entweder floating Tags (`telegraf:latest`, `influxdb:2`, `eclipse-mosquitto:2.0`) oder gar kein explizites Tag (`= latest`). Das bedeutete: ein `docker compose pull` konnte jederzeit unabsichtlich eine neue, nicht getestete Image-Version einziehen. Custom Bridge-Images wurden nach jedem Push auf `main` neu gebaut und als `latest` in die Registry geschrieben; Compose referenzierte `latest` implizit, sodass ein `pull` auf dem NAS eine laufende Produktionsänderung war.
- Entscheidung:
  - **Off-the-shelf Images** werden auf die zum Zeitpunkt der Pinning-Änderung aktuellen stabilen Tags festgeschrieben: `eclipse-mosquitto:2.0.22`, `telegraf:1.40.2`, `influxdb:2.9.1`, `tiagocoutinho/modbus-proxy-py:0.8.0`, `bachya/ecowitt2mqtt:2026.01.0`.
  - **Custom Bridge Images** tragen explizite Semver-Tags (`ghcr.io/tschuba/lares/<name>:X.Y.Z`) in den Compose-Dateien.
  - **Neue Semver-Tags** werden ausschließlich durch ein GitHub Release erzeugt (Trigger `release: types: [published]`). Der Release-Tag folgt dem Schema `<image-name>-vX.Y.Z` (z. B. `vallox2mqtt-v1.2.6`). Die bestehenden `main`-Push-Builds (publizieren `latest` und `<sha>`) bleiben erhalten für manuelle Tests vor einem Release.
  - Kein Versions-Bumping-Tooling (release-please, semantic-release) — manuelles GitHub-Release ist ausreichend für ein 8-Bridge-Homelab.
- Begründung:
  - Reproduzierbarkeit und Stabilität: keine unabsichtlichen Updates mehr durch `docker compose up -d`.
  - Änderungen an Bridge-Versionen in Produktion sind explizit und nachvollziehbar (GitHub-Release-History).
  - Kein neues Root-Tooling erforderlich — passt zur minimalen Toolchain-Philosophie des Repos.
- Einschränkungen:
  - Neue Upstream-Patches werden nicht automatisch eingespielt; manuelle Version-Bumps sind erforderlich.
  - Dockerfile-Base-Images (`FROM python:3.x-slim`, `felddy/weewx:latest`) sind noch nicht gepinnt — mögliches Follow-up.

## ADR-019: Störungsüberwachung mit Pushover und Alerta-Posteingang

- Status: Angenommen
- Kontext: Ausfälle blieben unbemerkt. Beispiele: Die Wärmepumpe stand über drei Wochen (Verdichterzähler eingefroren, keine Fehlermeldung), ein Sungrow-Ausfall und ein BMS-Kommunikationsfehler fielen nicht auf. Ursachen: (1) kritische Alarme gingen an ntfy, das nicht auf das iPhone zugestellt wurde; (2) die Regeln für Vallox-Alarme und Wärmepumpen-Fehler waren blind, weil `active_alarm_count` (Bridge-Bug: synchrone Bibliotheksmethode wurde mit `await` am falschen Objekt aufgerufen) und `error_code` (Luxtronik liefert Text statt Zahl) nie in InfluxDB ankamen; (3) es gab keinen Ort, an dem offene Störungen gesammelt und quittiert werden. Ausfall von NAS oder Pi selbst ist bewusst kein Meldeszenario.
- Entscheidung:
  - **Auswertung** bleibt Grafana-Alerting (Pi) auf InfluxDB-Daten; Regeln als Provisioning in `config/grafana/provisioning/alerting/`. Drei Klassen: Gerät meldet Fehler (Wechselrichter-Zustand, Vallox-Alarme, Wärmepumpen-Fehlerspeicher), Gerät schweigt (Heartbeats, 5 min), Gerät verhält sich falsch (BMS-Spannung 0 V, Verdichter ohne Start seit 24 h bei < 12 °C, Heizstab 12 h durchgehend).
  - **Push** ausschließlich über Pushover. ntfy entfällt. Kritische Alarme (`severity = critical`) mit Priorität 2 (Wiederholung alle 60 s bis zur Bestätigung in der App, durchbricht "Nicht stören"), übrige mit Priorität 0.
  - **Posteingang** mit Quittieren und Verlauf: Alerta 9.1 mit Postgres 16 auf dem Pi (in `docker-compose.pi.yml`), nur im Heimnetz (Port 8085, keine Subdomain). Grafana sendet jeden Alarm per Webhook an `/api/webhooks/prometheus` (Alertmanager-Schema). Alarme laufen nicht ab und werden 90 Tage aufbewahrt.
  - **Statusansicht** im Grafana-Dashboard `status.json`: Letztes Lebenszeichen je Gerät, aktueller Zustand, Alarmliste, Verlaufs-Timelines.
- Begründung:
  - Pushover ist bereits im Einsatz, iOS-tauglich und von Grafana nativ unterstützt; keine eingehende Verbindung nötig.
  - Grafana hat keinen Gelesen-Status und Home Assistant wird nicht genutzt; Alerta ist ein Standard-Image mit Quittieren (`ack`), Deduplizierung und Auflösung ohne eigenen Code.
  - Kein neuer öffentlicher Dienst, damit konform zu ADR-007.
- Einschränkungen:
  - Pushover ist eine Cloud-Ausnahme (nur Alarmtext verlässt das Haus), analog ADR-009.
  - Alerta ist ein Ein-Personen-Projekt (Release 9.1.0 im März 2026, davor 18 Monate ohne Release); der Austausch ist günstig, da nur der Webhook-Empfänger betroffen ist. Das ARM64-Image existiert erst seit März 2026.
  - Quittieren ist nur im Heimnetz möglich; unterwegs kommt nur der Push.
  - Alerta kennt "offen/bestätigt/geschlossen", kein "ungelesen".
  - Der Wärmepumpen-Fehleralarm erkennt nur neue Einträge im Fehlerspeicher (`error_count`); ein bereits gespeicherter, noch aktiver Fehler wird nicht erneut gemeldet.
  - Grafana-Alarme feuern auch, wenn Alerta ausfällt; der Push bleibt davon unberührt.
  - Abweichung von ADR-014: Alerta ist ein Integrationsdienst (nur LAN), läuft aber auf dem Pi und nicht auf dem NAS. Grund: Fällt das NAS aus, sollen die Heartbeat-Alarme weiter im Posteingang landen; Grafana wertet die Regeln ebenfalls auf dem Pi aus. Postgres schreibt dafür auf den Pi.

## ADR-020: Grafana-Ressourcen als eigenes Config-Image

- Status: Vorgeschlagen
- Kontext: Dashboards und Provisioning (`config/grafana/`) sollen auf dem Pi ohne Git-Checkout und mit pinnbarer Version deployt werden.
- Entscheidung: Zwei Images in einem Compose-Projekt (`docker-compose.grafana.yml`): `ghcr.io/tschuba/lares/grafana-config` (busybox, enthält `dashboards/` und `provisioning/`) kopiert beim Start per Init-Container in zwei Named Volumes; das unveränderte Upstream-Image `grafana/grafana` mountet sie read-only. Zustand (`grafana-data`) bleibt getrennt. Build und Release wie ADR-018 (Release-Tag `grafana-config-vX.Y.Z`).
- Begründung: Grafana-Updates und Config-Releases sind unabhängig; Rollback per Tag; Dev-Compose nutzt dieselben Zielpfade per Bind-Mount.
- Einschränkungen:
  - Jede Dashboard-Änderung braucht Build/Release; Alerting-Provisioning wirkt erst nach Grafana-Neustart.
  - Nicht gegen Coolify getestet (`service_completed_successfully`).

## ADR-021: Automatische SemVer-Releases mit release-please (Pilot grafana-config)

- Status: Angenommen (ändert ADR-018 teilweise)
- Kontext: ADR-018 verzichtet auf Versions-Tooling; Versionen werden von Hand im Compose-File angehoben und das Release manuell angelegt. Das ist fehleranfällig und liefert keine SemVer-Logik.
- Entscheidung:
  - `grafana-config` wird als Pilot mit [release-please](https://github.com/googleapis/release-please) versioniert (Pfad `config/grafana`, Tag `grafana-config-vX.Y.Z`). Die übrigen Images bleiben bei ADR-018 (`tag-release.yml` legt Tag und Draft an).
  - Conventional Commits sind Pflicht (lokaler `commit-msg`-Hook, Check `PR Title`, Squash-Merge): `fix` → Patch, `feat` → Minor, `!`/`BREAKING CHANGE` → Major.
  - release-please hält einen Release-PR offen, der Changelog und den Pin in `docker-compose.grafana.yml` anhebt. Das Mergen veröffentlicht das Release; `build-bridges.yml` baut daraufhin das Image `X.Y.Z`.
  - Der Release wird mit einem PAT (`RELEASE_TOKEN`) erstellt, weil Releases mit `GITHUB_TOKEN` keine Folge-Workflows auslösen.
- Begründung: SemVer ergibt sich aus den Commits, Freigabe ist das Mergen des Release-PRs, Pin und Tag können nicht mehr auseinanderlaufen.
- Einschränkungen:
  - Ohne Conventional Commits entsteht kein Release.
  - Pilot: Bei Erfolg die weiteren Images in `release-please-config.json` ergänzen und `tag-release.yml` ablösen.
  - Der Startwert `release-as: 1.0.0` in `release-please-config.json` ist nach dem ersten Release zu entfernen.

### Einrichtung `RELEASE_TOKEN` (ADR-021)

1. GitHub → Profilbild → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. **Token name:** `lares-release-please`; **Expiration:** max. 1 Jahr (Ablaufdatum im Kalender notieren); **Resource owner:** `tschuba`.
3. **Repository access:** *Only select repositories* → `tschuba/lares`.
4. **Repository permissions:** `Contents: Read and write`, `Pull requests: Read and write`; `Metadata: Read-only` wird automatisch gesetzt. Alles andere bleibt auf *No access*.
5. **Generate token** und den Wert sofort kopieren (wird nur einmal angezeigt).
6. Im Repo **Settings** → **Secrets and variables** → **Actions** → **New repository secret**: Name `RELEASE_TOKEN`, Wert einfügen.
7. Test: Workflow *Release Please* in der Actions-Ansicht prüfen; nach einem `feat:`/`fix:`-Merge auf `main` erscheint der Release-PR.

Bei Ablauf oder Verdacht auf Kompromittierung: neues Token erzeugen und das Secret ersetzen. Ohne gültiges Token schlägt der Workflow fehl oder löst den Image-Build nicht aus.

## ADR-022: Zigbee über zigbee2mqtt und SLZB-06MU

- Status: Angenommen
- Kontext: Der Moes ZHT-NV-GA (Zigbee-Heizkörperthermostat) soll lokal eingebunden werden; Zigbee-Geräte sind bisher nicht im Einsatz.
- Entscheidung: `zigbee2mqtt` läuft auf dem NAS (Profil `zigbee`) und spricht den Koordinator SLZB-06MU per LAN-Socket (`tcp://<SLZB_IP>:6638`, Adapter `ember`) an. Die Geräte erscheinen unter `zigbee2mqtt/<name>` im Mosquitto; MQTT Discovery für Home Assistant ist aktiviert.
- Begründung:
  - Konform zu ADR-003 (MQTT als Bus) und ADR-014 (Integrationsdienste auf dem NAS); keine Cloud, kein USB-Passthrough.
  - Der Koordinator kann per LAN günstig platziert werden (Funkreichweite), unabhängig vom NAS-Standort.
  - Off-the-shelf-Image, kein eigener Code.
- Einschränkungen:
  - Das Frontend (8080) hat keine Authentifizierung und ist nur im LAN erreichbar, nicht öffentlich (ADR-007).
  - `data/zigbee2mqtt` enthält den Netzwerkschlüssel; ein Verlust erzwingt neues Anlernen aller Geräte. Verzeichnis sichern.
  - Der Zigbee-Kanal (25) muss zu den WLAN-Kanälen passen; ein Wechsel erfordert Neuanlernen.
  - Die Steuerung des Thermostats erfolgt über Home Assistant per MQTT Discovery; der Pi benötigt Zugriff auf den NAS-Broker.
