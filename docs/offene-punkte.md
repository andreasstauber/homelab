# Offene Punkte

Stand 2026-11-30. Erledigtes nach `docs/changelog.md` verschieben.

- [ ] Ist-Aufnahme (`docs/runbooks/ist-aufnahme.md`), CLAUDE.md §1/§2 vervollständigen
- [ ] Home Assistant nach `services/homeassistant/` übernehmen, festen Image-Tag setzen
- [ ] Pi-hole aus Portainer nach `services/pihole/` übernehmen (vorher Daten sichern)
- [ ] Backup-Ziel für Daten-Volumes festlegen (CLAUDE.md §10), Restore testen
- [ ] UniFi: DHCP-Reservierung für den Pi, Pi-hole als DNS verteilen, Ausfallsicherung überlegen
- [ ] Portainer: `portainer` und `portainer-vor-compose` sperren sich gegenseitig die Datenbank (`failed opening store: timeout`), nach jedem Docker-Neustart läuft ein anderer. Einen davon stilllegen (vorher Daten sichern).
- [ ] Altlasten prüfen: `homeassistant-vor-compose` (beendet seit 08/2026), Compose-Dateien `/data/compose/8/` und `/opt/compose/portainer/` (aus alter Wartung) in die Ist-Aufnahme
- [ ] sudo: CLAUDE.md §7 nennt `/etc/sudoers.d/claude` (eingeschränkt), tatsächlich gilt `010_pi-nopasswd` = `NOPASSWD: ALL`. Entscheiden: einschränken oder §7 anpassen
- [ ] Zurückgehaltene Kernel-Pakete `linux-image/headers-rpi-{2712,v8}` 6.12.115 (`full-upgrade` + Neustart, nur nach OK, §5)
- [ ] Container-Updates für alle Services (gleitende Tags) – erst nach Übernahme ins Repo mit festen Tags
