# Offene Punkte

Stand 2026-11-30. Erledigtes nach `docs/changelog.md` verschieben.

- [ ] Ist-Aufnahme (`docs/runbooks/ist-aufnahme.md`), CLAUDE.md §1/§2 vervollständigen
- [ ] Home Assistant nach `services/homeassistant/` übernehmen, festen Image-Tag setzen
- [ ] Pi-hole aus Portainer nach `services/pihole/` übernehmen (vorher Daten sichern)
- [ ] Backup-Ziel für Daten-Volumes festlegen (CLAUDE.md §10), Restore testen
- [ ] UniFi: DHCP-Reservierung für den Pi, Pi-hole als DNS verteilen, Ausfallsicherung überlegen
- [ ] `portainer-vor-compose` löschen (gestoppt seit 2026-12-01, `restart=no`) – nach einigen Wochen ohne Probleme, nur nach OK
- [ ] Compose-Dateien der Portainer-Stacks `pihole` (8) und `homebridge-stack` (1) fehlen – vor der Übernahme nach `services/` aus `docker inspect` rekonstruieren
- [ ] Alter Pi-hole-Datenordner `/data/compose/6/` (02/2025) – prüfen, ob noch gebraucht
- [ ] Backup `/home/pi/backup/portainer_data-2026-12-01.tar.gz` ist für alle lesbar (0644) und enthält private Schlüssel → `sudo chmod 600`
- [ ] Altlasten prüfen: `homeassistant-vor-compose` (beendet seit 08/2026), Compose-Dateien `/data/compose/8/` und `/opt/compose/portainer/` (aus alter Wartung) in die Ist-Aufnahme
- [ ] sudo: CLAUDE.md §7 nennt `/etc/sudoers.d/claude` (eingeschränkt), tatsächlich gilt `010_pi-nopasswd` = `NOPASSWD: ALL`. Entscheiden: einschränken oder §7 anpassen
- [ ] Zurückgehaltene Kernel-Pakete `linux-image/headers-rpi-{2712,v8}` 6.12.115 (`full-upgrade` + Neustart, nur nach OK, §5)
- [ ] Container-Updates für alle Services (gleitende Tags) – erst nach Übernahme ins Repo mit festen Tags
