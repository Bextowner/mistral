# Home-Lab Umstellung – Dokumentenübersicht

## Aktuellste Versionen

| Dokument | Aktuelle Version | Datei |
|---|---|---|
| **Gesamtanleitung (PDF, zum Lesen)** | **v1.5.0** | `Home-Lab_Roadmap_Gesamt.pdf` |
| Gesamtanleitung (Markdown, Arbeits-/Quellversion) | **v1.5.0** | `Home-Lab_Roadmap_Befehle.md` |

> **Hinweis:** Beide Dateien haben denselben Inhalt – das PDF wird aus dem Markdown erzeugt (`md2pdf.py`). Das frühere, separat gepflegte Übersichts-PDF (`Home-Lab_Roadmap.pdf`, v1.0.0) wurde zugunsten des gemeinsamen Dokuments eingestellt.

> **Regel:** Jede inhaltliche Änderung erhöht die Versionsnummer
> (Semantik: MAJOR.MINOR.PATCH – neue Phase = MINOR, Korrekturen = PATCH)
> und erhält einen Eintrag im Changelog am Dokumentanfang sowie ein Git-Tag
> mit derselben Versionsnummer. Das jeweils aktuelle Dokument ist an der
> höchsten Versionsnummer im Changelog erkennbar.

## Versionierung im Detail

- **Im Dokument**: Changelog-Tabelle am Anfang jedes Dokuments; die oberste Zeile ist immer die aktuelle Version.
- **Im Git**: Jede Version wird als Tag markiert (`git tag v1.1.0`), änderungen zwischen Versionen sichtbar über:
  - GitHub: *Tags* bzw. *Releases* → Commit-Vergleich `v1.0.0...v1.1.0`
  - Lokal: `git diff v1.0.0 v1.1.0`
  - Commit-Messages referenzieren die Änderung (z. B. „v1.1.0: SMART-Gate ergänzt")

## Changelog (global)

| Version | Dokument | Datum | Änderungen |
|---|---|---|---|
| v1.2.0 | Gesamt (md+pdf) | 2026-10-31 | gemeinsames Dokument: PDF aus Markdown erzeugt, altes separates Roadmap-PDF eingestellt; inhaltlich identisch mit v1.2.0-Beschlüssen |
| v1.3.0 | Gesamt (md+pdf) | 2026-11-23 | Beschluss „kein Tailscale" (WireGuard auf UDM = einziger Remote-Zugang); Phase-1-Review: Backends bis Phase 2 auf Unraid + Firewall-Regel 2 temporär, NPM-Admin per SSH-Tunnel, CrowdSec-Log-Mount korrigiert, restic-Zugang Futro ergänzt |
| v1.4.0 | Gesamt (md+pdf) | 2026-11-23 | Neue Phase 4: KI-Portal Homeserver (VM ki-portal in KI-VLAN 50, MCP-Gateway für Proxmox- + HA-API mit Minimalrecht-Tokens, vpn-only, Audit-Log, Freigabe für destructive Ops) |
| v1.4.1 | Gesamt (md+pdf) | 2026-11-23 | NEU 2.10: Scanner-Durchreichung Brother ADS-1300 (USB) → Paperless — udev-Symlink `/dev/brother-ads1300` (port-unabhängig), brscan4, Scan-Sidecar → Consume, LXC-Passthrough nach Phase 2 |
| v1.4.33 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Anschlüsse ADS-1300 geklärt (USB-C = Gerät: Daten + 5V/3A; USB-A = nur Host für USB-Stick; + DC-Eingang) → Daten/Strom über zwei Kabel nicht möglich (kein PD-Port am B550M-ITX/ac); Empfehlung LK-1001CEU (SA-AD-001 am DC-Eingang + C-A-Datenkabel, port-unabhängig); Alternativen PD-Hub / PCIe-USB-C-PD; PAAD004 nur Scan-to-USB ohne PC |
| v1.4.34 | Gesamt (md+pdf) | 2026-11-23 | 2.10: LED-Deutung ADS-1300 (Brother-Handbuch): orange Fehler-LED am Ausrufezeichen bei USB-C = „USB-Strom unzureichend" (<15 W); korrekte Verkabelung: SA-AD-001 am DC-Flachstecker (nicht USB-C) + USB-C-Datenkabel gleichzeitig; Scan-to-USB-Stick mit Netzteil bestanden |
| v1.4.35 | Gesamt (md+pdf) | 2026-11-23 | 2.10: PSU am DC-Jack, aber Scan mit C-C am Server weiterhin rc=124 (dmesg: SuperSpeed usb 2-2 = USB3-Port); nächster Schritt: C-A-Kabel an USB-A (USB2.0) + PSU am DC (LK-1001C-Verkabelung), Power-Cycle, timeout + SANE_USB_WORKAROUND=1 |
| v1.4.36 | Gesamt (md+pdf) | 2026-11-23 | 2.10: dmesg-Analyse — PID-Wechsel 0706↔0709 (0709 = Mass-Storage bei Stick im Host-Port → Stick entfernen!); error -71 (EPROTO) bei jedem Replug an usb 2-2 (Gen2/C-Port) → C-A-Kabel an USB-2.0-A-Port (480M-Bus), gutes Datenkabel, PSU am DC |
| v1.4.37 | Gesamt (md+pdf) | 2026-11-23 | 2.10: USB-2.0-A-Port usb 1-4 sauber (high-speed, kein error -71), 0706 enumeriert, Symlink da, brother4:bus1;dev4 erkannt — Scan trotzdem rc=124 → pkill scanimage im CT, komplettes Power-Cycle (DC+USB), Vorlage im ADF, LED grün, Minimal-PNM-Scan zuerst, dmesg -w während Scan |
| v1.4.38 | Gesamt (md+pdf) | 2026-11-23 | 2.10: auch PNM-Minimal-Scan rc=124 (nicht Format/Volumen); Scan-Taste 1 → orange LED (Scan-to-PC/brscan-skey fehlt) → nächste Diagnose: pkill scanimage, PSU-Label (5 V/3 A?), bMaxPower, Power-Cycle DC+USB, Vorlage im ADF, dmesg -w während Scan (Reset/over-current), ggf. ohne SANE_USB_WORKAROUND / Lineart 75 dpi |
| v1.4.39 | Gesamt (md+pdf) | 2026-11-23 | 2.10 ROOT CAUSE: Netzteil nur 5 V/1 A = 5 W (Scan braucht ~9 W, Spec 5 V/3 A) → Ready ok, Scan hängt rc=124; Fix: SA-AD-001 (LK-1001CEU, 5 V/3 A) am DC-Jack oder USB-C-PD-Hub mit 5 V/3 A-Downstream; dann Power-Cycle + Scan-Test |
| v1.4.40 | Gesamt (md+pdf) | 2026-11-23 | 2.10 Warnhinweis: DC-Eingang ADS-1300 nur 5 V — 19-V-Netzteil nicht anschließen (Gerät sofort zerstört); nur SA-AD-001 bzw. passendes 5 V/3 A-Netzteil |
| v1.4.41 | Gesamt (md+pdf) | 2026-11-23 | 2.10 Schritt 7 konkret: brscan-skey-0.3.1-2.deb (dlf006652) im CT 102, scantofile.sh → scan.sh, systemd-Service brscan-skey für Autostart; Taste 1 am ADS-1300 → Scan in Consume |
| v1.4.42 | Gesamt (md+pdf) | 2026-11-23 | 2.10: brscan-skey installiert (Fallback-URL → 0.2.4-1), scantofile.sh→scan.sh, Service aktiv+enabled; NRestarts checken (ggf. Type=forking); Tasten-Test erst mit 5 V/3 A-Netzteil |
| v1.4.43 | Gesamt (md+pdf) | 2026-11-23 | 2.10: brscan-skey 0.2.4 zeigte NRestarts=5 (Restart-Loop — daemonisiert selbst) → Unit auf Type=forking + Restart=on-failure umgestellt; danach ActiveState/NRestarts + brscan-skey -l prüfen |
| v1.4.44 | Gesamt (md+pdf) | 2026-11-23 | 2.10: brscan-skey-Service verifiziert OK (NRestarts=0, active, Daemon läuft); `brscan-skey -l` bei USB leer ist normal („USB Not registered“-Quirk) — Taste testen, sobald 5 V/3 A-Netzteil da |
| v1.4.45 | Gesamt (md+pdf) | 2026-12-04 | NEU 3.7 Wartung: Host-apt aktualisiert nicht die LXC — pro CT via pct exec (Snapshot vorher, Test-CT zuerst, DEBIAN_FRONTEND=noninteractive + NEEDRESTART_MODE=a, pct reboot nach libc); Docker-Images im CT separat (compose pull/up); Host-Kernel-Update → Host-Reboot im Wartungsfenster; Rollback: pct rollback |
| v1.4.46 | Gesamt (md+pdf) | 2026-12-05 | 3.7: pct snapshot schlägt bei 3/7 CTs fehl („snapshot feature is not available“ — Volume auf nicht snapshot-fähigem Storage); Fallback vzdump --mode snapshot; Diagnose: pvesm status + pct config |
| v1.4.47 | Gesamt (md+pdf) | 2026-12-05 | 3.7 Ursache: /bulk ist kein registriertes PVE-Storage (pvesm: bulk-backup=dir, fast-lxc=zfspool, local, local-lvm) → CTs 102/103/104/106 mit mp aus /bulk kein pct snapshot; 101/105/107 OK; Fallback: vzdump 102 103 104 106 --mode snapshot --storage bulk-backup |
| v1.5.0 | Gesamt (md+pdf) | 2026-12-05 | NEU Phase 3.0: PBS als VM 200 (Datastore auf fast-lxc), PVE-PBS-Storage, tägliche CT-Backups 101–107 (snapshot, 04:00), Verify/Prune, PBS-Datastore per restic verschlüsselt nach Hetzner (sftp:hbx:restic-pbs, Cron in PBS-VM 05:00), vor 3.1 inkl. Vollbackup + Restore-Test; PBS-UI nur intern/VPN |
| v1.4.32 | Gesamt (md+pdf) | 2026-11-23 | Inventar: ASRock B550M-ITX/ac + Ryzen 7 5700G + 32GB erfasst; Board-USB-C ohne PD -> Scanner braucht AC-Adapter |
| v1.4.31 | Gesamt (md+pdf) | 2026-11-23 | 2.10: USB-Power-Diagnose ADS-1300 (>=15W noetig, Scan ~9W); Fix AC-Adapter/PD-Port; Mainboard per dmidecode ins Inventar |
| v1.4.30 | Gesamt (md+pdf) | 2026-11-23 | 2.10: haengendes scanimage -> Power-Cycle (replug), timeout + SANE_USB_WORKAROUND=1, LED-Deutung |
| v1.4.29 | Gesamt (md+pdf) | 2026-11-23 | 2.10: LED-Troubleshooting ADS-1300 (orange blinkend = Stau/Deckel/leer) |
| v1.4.28 | Gesamt (md+pdf) | 2026-11-23 | 2.10 verifiziert: Daten umgezogen, healthy, 195 Doku sichtbar; .bak-Mv auf Host |
| v1.4.27 | Gesamt (md+pdf) | 2026-11-23 | 2.10: inspect-Zeile repariert, Umzug verifiziert |
| v1.4.24 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Umzug per rsync auf dem Host statt im unpriv. LXC (Permission-denied umgangen) |
| v1.4.23 | Gesamt (md+pdf) | 2026-11-23 | 2.10: rsync im LXC nachinstallieren vor Umzug |
| v1.4.22 | Gesamt (md+pdf) | 2026-11-23 | Phasen-Status: Phase 2 de facto done, Phase 3 offen; bulk/paperless ad hoc nachcreated |
| v1.4.21 | Gesamt (md+pdf) | 2026-11-23 | 2.10: zfs create bulk/paperless vor pct set --mp1 (Host-Dir muss existieren) |
| v1.4.20 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Umzug old-appdata -> bulk/paperless (mp1 /mnt/paperless), media bleibt auf documents-Dataset, OUT=/mnt/paperless/consume |
| v1.4.19 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Warnung old-appdata-Consume (Migrationsrest) + Umzug auf tank/paperless |
| v1.4.18 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Paperless-Container-Name paperless-webserver-1 eingetragen |
| v1.4.17 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Consume-Pfad per docker inspect ermitteln (Paperless als Docker im LXC), scan.sh-Ziel variabel |
| v1.4.16 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Klarstellung Consume liegt bei Paperless (nicht Nextcloud); Nextcloud nur External Storage lesend |
| v1.4.15 | Gesamt (md+pdf) | 2026-11-23 | 2.10: scanimage -L verifiziert (ADS-1300 erkannt), scan.sh paste-sicher |
| v1.4.14 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Login-Hinweis (CT-Konsole vs. Paperless-WebUI) + Passwort-Reset |
| v1.4.13 | Gesamt (md+pdf) | 2026-11-23 | 2.10: /dev/bus/usb komplett in CT mounten (libusb), brsaneconfig4 nur Netzwerk, USB auto-detect |
| v1.4.12 | Gesamt (md+pdf) | 2026-11-23 | 2.10: dll.conf-Fallback ohne doppelte Anfuehrungszeichen (Paste-Problem) |
| v1.4.11 | Gesamt (md+pdf) | 2026-11-23 | 2.10: libsane1 (trixie) + dll.conf-Fallback nach brscan4-Install |
| v1.4.10 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Schritt 5 als pct-push-Skript (robuster als bash -c mit Quote) |
| v1.4.9 | Gesamt (md+pdf) | 2026-11-23 | 2.10: brscan4-deb-URL eingetragen (download.brother.com/welcome/dlf105200/brscan4-0.4.11-1.amd64.deb) |
| v1.4.8 | Gesamt (md+pdf) | 2026-11-23 | 2.10: udev MODE=0666 (unpriv. LXC EACCES sonst), Mount im CT 102 verifiziert (189,131) |
| v1.4.7 | Gesamt (md+pdf) | 2026-11-23 | 2.10: pct restart -> pct reboot korrigiert |
| v1.4.6 | Gesamt (md+pdf) | 2026-11-23 | 2.10: udev groupadd scanner + trigger --action=add + udevadm test Diagnose |
| v1.4.5 | Gesamt (md+pdf) | 2026-11-23 | 2.10: root auf pve hat kein sudo — Host-Befehle ohne sudo, Hinweis ergänzt |
| v1.4.4 | Gesamt (md+pdf) | 2026-11-23 | 2.10: Paperless-LXC CTID 102 eingetragen |
| v1.4.3 | Gesamt (md+pdf) | 2026-11-23 | 2.10: USB-ID ADS-1300 eingetragen (04f9:0706 via lsusb); udev-Regel ohne Serial (optional bei mehreren Brother-Geraeten) |
| v1.4.2 | Gesamt (md+pdf) | 2026-11-23 | 2.10 als Schritt-für-Schritt für Ist-Zustand umgebaut: Paperless = LXC auf Proxmox (Unraid aus); USB-Passthrough via udev-Symlink + cgroup/mount.entry im CT, brscan4 im LXC, Scan-Skript schreibt direkt ins Consume, Port-Wechsel = `pct restart <CTID>` |
| v1.2.0 | Befehle (.md) | 2026-10-30 | Beschlüsse aus Alternativ-Anleitungs-Vergleich: Alt-Platten bleiben eingebaut (Migration über temp. bulk-Pool), tank-Mirror + dedizierter backup-Pool mit strikter Abfolge, sanoid/syncoid-Replikation (readonly-Schutz), USB-Platte als lokales restic-Tier, DMZ Option B (Futro in eigenem VLAN, 5-Regel-Set), TrueNAS geprüft und verworfen |
| v1.1.0 | Befehle (.md) | 2026-10-30 | Migrationssicherheit ergänzt (SMART-Gate, Inventur, Secrets-Export, rsync-Verifikation, Rollback über Alt-Platten, 14-Tage-Beobachtung, nmap-Check) |
| v1.0.0 | Befehle (.md) | 2026-10-30 | Initiale Version: 4 Phasen mit Befehlen und Abschlusstests |
| v1.0.0 | Roadmap (PDF) | 2026-10-30 | Initiale Version: 5-Seiten-Übersicht mit 4 Phasen und Abschlusstests |

## v1.2.3 (2026-11-01) – Phase-0-Abnahme & Architektur-Beschlüsse

Phase 0 formell abgenommen (außer UDM-Hardening-Block): SMART-Gate bestanden
(sdc formell, sdb via Zonen-Vollltest-Kompensation), restic-Initial 536,6 GiB
auf Hetzner, Cron scharf, lokale Vollkopie verifiziert.

Neue verbindliche Beschlüsse: Storage-Layout (Dataset-Besitzer-Matrix),
Paperless-Philosophie A, Vaultwarden-first-Migrationsreihenfolge,
Credential-Handling, GPU/Coral-Ausbau, 10G-Verzicht.

## v1.3.0 (2026-11-23) – Beschluss „Kein Tailscale" + Phase-1-Review

Verbindlicher Beschluss: WireGuard auf der UDM Pro bleibt einziger Remote-Zugang; Tailscale wird nicht eingeführt (kein Mehrwert bei öffentlicher WAN-IP und einem Standort, Funnel würde den DMZ-Rand umgehen, fremder Control-Plane unerwünscht). Tailscale SSH kann später isoliert nachgerüstet werden; dann `100.64.0.0/10` firewall-seitig wie `<WG_NETZ>` behandeln.

Phase-1-Korrekturen: (1) NPM-Proxy-Hosts `cloud.`/`vault.` zeigen bis Phase 2 auf `<UNRAID_IP>`, Firewall-Regel 2 temporär um die Backend-Ports erweitern und nach Phase 2 entfernen; (2) NPM-Admin-UI nur per SSH-Tunnel (`ssh -L 8181:127.0.0.1:81 <USER>@<FUTRO_IP>` → `http://127.0.0.1:8181`); (3) CrowdSec mountet NPM-Logs korrekt über `./npm-data/log/nginx`; (4) Futro bekommt eigenen restic-Sub-Account/-Key + Cron für das `~/edge`-Config-Backup.

## v1.4.0 (2026-11-23) – Phase 4: KI-Portal Homeserver

Neuer verbindlicher Beschluss H: Die externe KI (z. B. Mistral) bekommt **keinen Direktzugriff** auf Proxmox/HA — ein Portal auf eigener VM (`ki-portal`) in eigenem KI-VLAN 50 (192.168.50.0/24) vermittelt exklusiv über MCP-Tools. Dedizierte Minimalrecht-Tokens (`ai-portal@pve` mit PrivSep + Ablauf, HA Long-Lived Token eines eigenen Users), KI-VLAN firewall-seitig auf 8006/8123/53/WAN beschränkt, alles andere blockiert, Portal-UI nur per VPN (vpn-only wie Vaultwarden). Audit-Log aller KI-Aktionen, Allowlist + harte Ressourcen-Limits, Human-in-the-Loop für destructive Ops, restic-Backup der Portal-Config, Notfall = Token revoken + VM stoppen. Aufgaben: Fehlersuche/-behebung, CT/VM-Erstellung aus freigegebenen Templates, HA-Integrationen und -Automationen via API.

## v1.4.1 (2026-11-23) – Scanner-Durchreichung Brother ADS-1300 (Abschnitt 2.10)

USB-Scanner wird nicht direkt an Paperless-ngx gehängt (das scannt nicht selbst), sondern an einen Scan-Sidecar mit SANE + Brother-brscan4-Treiber; Scan-PDF landet im Consume-Verzeichnis. Wegen möglicher USB-Port-Wechsel: stabile udev-Adresse via VID/PID + Seriennummer (`/dev/brother-ads1300`), Scan-Container nutzt den Symlink; nach Replug einmal `docker restart scanner` (bzw. `pct restart <CTID>` nach Phase 2 mit `lxc.cgroup2.devices.allow` + `lxc.mount.entry` im Proxmox-LXC). Inkl. Dockerfile/Scan-Skript und Abschlusstest.

## v1.4.2 (2026-11-23) – 2.10 an Ist-Zustand angepasst (Paperless bereits als Proxmox-LXC)

Schritt-für-Schritt USB-Passthrough Brother ADS-1300 in den Paperless-LXC: (1) `lsusb`/Seriennummer ermitteln, (2) udev-Symlink `/dev/brother-ads1300` auf dem Proxmox-Host, (3) `pct list` → CTID, (4) `lxc.cgroup2.devices.allow: c 189:* rwm` + `lxc.mount.entry` für den Symlink in `/etc/pve/lxc/<CTID>.conf`, `pct restart`, (5) im LXC sane-utils + brscan4 installieren und per VID+PID registrieren (`brsaneconfig4`), (6) `scan.sh` im LXC schreibt PDFs direkt ins Consume-Verzeichnis, (7) optional brscan-skey für die Scan-Taste, (8) Port-Wechsel/Replug: Symlink stabil, nur `pct restart <CTID>`. Unraid-Docker-Variante als historischer Hinweis retained.
