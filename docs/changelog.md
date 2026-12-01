# Changelog

## 2026-12-01

- portainer: Doppelbetrieb beendet. `portainer` (Compose, `/opt/compose/portainer/`) und der alte Einzelcontainer `portainer-vor-compose` nutzten dasselbe Volume `portainer_data` und dieselben Ports; nach jedem Docker-Neustart sperrte einer die Datenbank, der andere lief in einer Neustartschleife (`failed opening store: timeout`). Seit 2026-11-30 war die Oberfläche gar nicht erreichbar.
  - `portainer-vor-compose`: `restart=no`, gestoppt (nicht gelöscht). Rückweg: `docker stop portainer && docker update --restart=always portainer-vor-compose && docker start portainer-vor-compose`
  - Sicherung `portainer_data` → `/home/pi/backup/portainer_data-2026-12-01.tar.gz` (Nutzer)
  - `portainer` gestartet: Port 9000 HTTP 200, keine Neustarts, keine Fehler im Log
- doku: CLAUDE.md §2 korrigiert (Pi-hole = Stack 8, Homebridge = Stack 1, Portainer = Compose, Ports 8000/9000).

## 2026-11-30

- doku: Benutzer auf dem Pi (`pi`) in CLAUDE.md eingetragen.
- pakete: Unterbrochenen dpkg-Lauf vom 05.09.2026 repariert, `apt upgrade` nachgeholt, `dnsutils` installiert (Nutzer).
  - Ursache: `docker-ce`-Postinst startete Docker neu; die alte Unit hatte `Requires=docker.service` und wurde dadurch mitten im dpkg gestoppt (SIGTERM). Seitdem scheiterte die alte Wartung jede Woche (Exitcode 100).
  - zurückgehalten: Kernel-Pakete `linux-image/headers-rpi-{2712,v8}` 6.12.115 (brauchen `full-upgrade`, §5).
- wartung: Alte Routine `pi-weekly-maintenance` (Skript + Service + Timer) 1:1 nach `system/` gesichert. Versand über `mail` → sendmail → msmtp-Standardkonto, daher `MAIL_COMMAND="auto"` unverändert.
- repo: Deploy-Key (nur lesend) und Clone `~/homelab` auf dem Pi (Nutzer).
- wartung: `pi-maintenance` v2.1.1 installiert. Dry-Run und Testmail OK (Absender andreas.stauber@gmail.com), echter Lauf 09:52 OK (`cifs-utils` aktualisiert).
  - `pi-weekly-maintenance.timer` deaktiviert, Fehlerstatus zurückgesetzt; `pi-maintenance.timer` aktiviert (nächster Lauf Sa 05.12.2026 04:00).

## 2026-11-14

- repo: Struktur nach CLAUDE.md angelegt (CLAUDE.md, scripts/, system/, services/, docs/).
- wartung: Neues Wartungsskript `scripts/pi-maintenance.sh` v2.0.0 mit systemd-Timer (Sa 04:00).
  - repariert unterbrochene dpkg-Läufe selbst (Auslöser: Lauf vom 14.11.2026 mit „dpkg was interrupted“)
  - apt upgrade automatisch, Container-Updates nur gemeldet (statt automatisch, Fehler vom 22.08.2026 mit `/data/compose/1/docker-compose.yml` entfällt)
  - Gesundheitscheck (Speicher, RAM, Temperatur, Unterspannung, fehlgeschlagene Units, Container-Status), Status pro Schritt, Exitcode 1 bei Fehler
  - v2.1.0: Mail an dieselbe Adresse wie bisher, Versand automatisch über msmtp/sendmail; fehlgeschlagener Versand = Exitcode 1
  - v2.1.1 (30.11.): Warten auf laufendes apt/dpkg repariert – `pgrep` mit Muster über 15 Zeichen fand nie etwas (procps-ng 4); jetzt Prüfung je Prozessname
  - installiert und aktiv seit 2026-11-30, siehe dort
