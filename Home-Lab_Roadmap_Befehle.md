# Home-Lab Umstellung: Schritt-für-Schritt-Anleitung mit Befehlen

> **📄 Dokument-Version: v1.5.0** · Stand: 2026-12-05 · Dieses Dokument ist die **aktuellste Version**.
>
> ## Änderungshistorie (Changelog)
>
> | Version | Datum | Änderungen |
> |---|---|---|
> | **v1.5.0 (aktuell)** | 2026-12-05 | NEU Phase 3.0: Proxmox Backup Server (PBS) als VM 200 mit Datastore auf fast-lxc, Anbindung an PVE als PBS-Storage, taegliche CT-Backups (101-107), Verify/Prune, PBS-Datastore per restic VERSCHLUESSELT nach Hetzner (sftp:hbx:restic-pbs) — VOR 3.1 ausfuehren inkl. Restore-Test — Details in 3.0 |
> | v1.4.47 | 2026-12-05 | 3.7 Ursache geklaert: /bulk ist KEIN registriertes PVE-Storage (pvesm: bulk-backup=dir, fast-lxc=zfs, local, local-lvm) -> CTs mit mp-Bindmount aus /bulk (102,103,104,106) bekommen kein pct snapshot ("not available"); CTs ohne mp (101,105,107) OK. Fallback: vzdump --storage bulk-backup — Details in 3.7 |
> | v1.4.46 | 2026-12-05 | 3.7 Hinweis: pct snapshot schlaegt bei manchen CTs fehl ("snapshot feature is not available" — Volume auf nicht snapshot-faehigem Storage; hier 3/7 betroffen) -> Fallback vzdump --mode snapshot; Diagnose: pvesm status + pct config <vmid> — Details in 3.7 |
> | v1.4.45 | 2026-12-04 | NEU 3.7 Wartung: Host-apt aktualisiert NICHT die LXC — Updates pro CT via pct exec (Snapshot vorher, Test-CT zuerst, DEBIAN_FRONTEND=noninteractive + NEEDRESTART_MODE=a, pct reboot nach libc); Docker-Images im CT (Paperless) separat via compose pull/up; Host-Kernel-Update braucht Host-Reboot — Details in 3.7 |
> | v1.4.44 | 2026-11-23 | 2.10: brscan-skey-Service nach Type=forking OK (NRestarts=0, active, Daemon laeuft); brscan-skey -l bei USB leer = normal ("USB Not registered"-Quirk, Taste funktioniert trotzdem); Tasten-Test weiter abhaengig vom 5V/3A-Netzteil — Details in Schritt 7 |
> | v1.4.43 | 2026-11-23 | 2.10: brscan-skey 0.2.4 -> NRestarts=5 (Restart-Loop, 0.2.4 daemonisiert) => Unit auf Type=forking + Restart=on-failure umgestellt; danach brscan-skey -l / NRestarts pruefen — Details in Schritt 7 |
> | v1.4.42 | 2026-11-23 | 2.10: brscan-skey installiert (Fallback-URL lieferte 0.2.4-1), scantofile.sh->scan.sh, systemd-Service aktiv+enabled; Achtung Restart-Counter (ggf. Type=forking); Tasten-Test erst mit 5V/3A-Netzteil sinnvoll (5W-PSU -> haengt auch der Tastenscan) — Details in 2.10 |
> | v1.4.41 | 2026-11-23 | 2.10 Schritt 7 konkretisiert: brscan-skey-0.3.1-2.amd64.deb (dlf006652) im CT 102 installieren, scantofile.sh -> scan.sh umbiegen, systemd-Service fuer Autostart; Taste 1 am ADS-1300 startet dann Scan -> Consume — Details in Schritt 7 |
> | v1.4.40 | 2026-11-23 | 2.10 SICHERHEIT: DC-Eingang des ADS-1300 NUR 5V — 19V-Netzteil NICHT anschliessen, zerstoert das Geraet sofort (Brother: nur SA-AD-001/passendes 5V/3A-Netzteil). Gilt ab v1.4.39-Root-Cause (5W-PSU zu schwach fürs Scannen) — Details in 2.10 |
> | v1.4.39 | 2026-11-23 | 2.10 ROOT CAUSE: gefundenes Netzteil nur 5V/1A=5W — Scannen braucht ~9W DC (Brother-Spec 5V/3A=15W), Ready (4W) ging -> Enumerierung ok, Scan haengt (rc=124). Fix: SA-AD-001 aus LK-1001CEU (5V/3A) am DC-Jack ODER USB-C-PD-Hub mit 5V/3A-Downstream; danach Power-Cycle + Scan-Test — Details in 2.10 |
> | v1.4.38 | 2026-11-23 | 2.10: Minimal-Scan (PNM) auch rc=124 -> nicht PDF/300dpi; Scan-Taste 1 -> orange LED (Scan-to-PC schlaegt fehl). Naechstes: pkill scanimage, PSU-Label pruefen (5V/3A?), bMaxPower, komplettes Power-Cycle (DC+USB), Vorlage im ADF, dmesg -w WAEHREND des Scans (Device-Reset/over-current?) — Details in 2.10 |
> | v1.4.37 | 2026-11-23 | 2.10: USB-2.0-A-Port (usb 1-4, high-speed, KEIN error -71) -> sauber enumeriert 0706, Symlink da, brother4:bus1;dev4 erkannt — Scan aber weiterhin rc=124. Naechstes: haengende scanimage-Prozesse killen, komplettes Power-Cycle (DC+USB), Vorlage im ADF, LED gruen pruefen, Minimal-Scan (PNM) zuerst, dmesg -w waehrend Scan — Details in 2.10 |
> | v1.4.36 | 2026-11-23 | 2.10: dmesg-Analyse — ADS-1300 wechselt PID 0706<->0709 (0709 = Mass-Storage-Modus bei eingestecktem USB-Stick -> Stick rausnehmen!); jeder Replug an usb 2-2 (Gen2/C-Port) mit error -71 (EPROTO, instabile Enumerierung). Naechstes: C-A-Kabel an schwarzen USB-2.0-A-Port + gutes Datenkabel + PSU am DC — Details in 2.10 |
> | v1.4.35 | 2026-11-23 | 2.10: PSU am DC-Jack, aber Scan mit C-C am Server weiterhin rc=124; dmesg: Geraet als SuperSpeed auf usb 2-2 (USB3-Port). Naechster Schritt: C-A-Kabel an USB-A (moeglichst USB2.0) + PSU am DC (LK-1001C-Verkabelung), Power-Cycle, Scan mit timeout + SANE_USB_WORKAROUND=1 — Details in 2.10 |
> | v1.4.34 | 2026-11-23 | 2.10: LED-Deutung ADS-1300 (Brother-Handbuch): orange Fehler-LED am Ausrufezeichen bei USB-C = "USB-Strom unzureichend" (<15W am Port). Netzteil SA-AD-001 am DC-Flachstecker (NICHT USB-C) + USB-C-Datenkabel gleichzeitig; Scan-to-Stick mit Netzteil bestanden — Details in 2.10 |
> | v1.4.33 | 2026-11-23 | 2.10: ADS-1300-Anschluesse geklaert (USB-C=Gerät Daten+5V/3A, USB-A=nur Host f. Stick) -> Daten/Strom ueber 2 Kabel unmoeglich; Fix: Brother LK-1001CEU (SA-AD-001 am DC-Eingang + C-A-Kabel an USB-A) — Details in 2.10 |
> | v1.4.32 | 2026-11-23 | Inventar: Host-Hardware erfasst (ASRock B550M-ITX/ac, Ryzen 7 5700G, 32GB); Board-USB-C ist daten-only ohne PD -> ADS-1300 braucht AC-Adapter/powered Hub (siehe 2.10) |
> | v1.4.31 | 2026-11-23 | 2.10: USB-Strom! ADS-1300 braucht >=15W am USB-C (Scan ~9W); USB-A/nicht-PD reichen nicht -> scanimage haengt. Diagnose lsusb -v bMaxPower / lsusb -t / dmesg over-current; Fix: AC-Adapter (PAAD004) oder PD-Port/Hub; Mainboard via dmidecode ins Inventar |
> | v1.4.30 | 2026-11-23 | 2.10: scanimage haengt -> Geraet power-cyclen (replug, usbfs-Mount macht CT-Restart unnoetig); LED gruen=bereit, orange bei Taste=brscan-skey fehlt (kosmetisch); timeout + SANE_USB_WORKAROUND=1 |
> | v1.4.29 | 2026-11-23 | 2.10: Troubleshooting orange blinkende LED am ADS-1300 = Fehler (Stau/Deckel/ADF leer) -> scanimage haengt; LED blau = bereit |
> | v1.4.28 | 2026-11-23 | 2.10 verifiziert: Daten auf /mnt/paperless (1000:1000), webserver healthy, 195 Dokumente sichtbar; old-appdata-Mv auf dem HOST (/bulk/documents/...) wg. unpriv. CT |
> | v1.4.27 | 2026-11-23 | 2.10: kaputte docker-inspect-Zeile repariert; Umzug verifiziert (Mounts korrekt nach up -d) |
> | v1.4.24 | 2026-11-23 | 2.10: Umzug per rsync auf dem HOST (nicht im unpriv. LXC — /mnt/paperless ist dort nobody:nogroup); Besitz landet korrekt als 1000:1000 im CT |
> | v1.4.23 | 2026-11-23 | 2.10: rsync im LXC 102 nachinstallieren (apt-get install rsync), sonst "Failed to exec rsync" beim Umzug |
> | v1.4.22 | 2026-11-23 | Phasen-Status klaergeschrieben: Phase 2 de facto erledigt (LXC auf bulk), Phase 3 offen; fehlende Datasets (bulk/paperless) werden ad hoc nachcreated |
> | v1.4.21 | 2026-11-23 | 2.10: vor pct set mp1 erst zfs create bulk/paperless (sonst "directory does not exist") |
> | v1.4.20 | 2026-11-23 | 2.10 Umzug verifiziert: mp1 /bulk/paperless -> /mnt/paperless in CT 102, consume/data/export dorthin verschieben (media bleibt auf /mnt/documents — korrekt), Compose /opt/paperless/docker-compose.yml, scan.sh OUT=/mnt/paperless/consume |
> | v1.4.19 | 2026-11-23 | 2.10 Warnung: Migrations-Ueberbleibsel /mnt/documents/old-appdata als Consume-Quelle -> Umzug auf tank/paperless-Pfad im LXC dokumentiert |
> | v1.4.18 | 2026-11-23 | 2.10: Paperless-Docker-Container im LXC 102 heisst paperless-webserver-1 (docker ps) |
> | v1.4.17 | 2026-11-23 | 2.10 Schritt 6: Consume-Pfad per docker inspect ermitteln (Paperless als Docker IM LXC -> /opt/paperless/consume o.ä.), scan.sh-Ziel als Variable |
> | v1.4.16 | 2026-11-23 | 2.10 Klarstellung: Consume-Ordner liegt bei Paperless (LXC 102 /usr/src/paperless/consume bzw. frueher appdata/paperless/consume), Nextcloud nur lesend via External Storage auf tank/documents |
> | v1.4.15 | 2026-11-23 | 2.10: Scanner verifiziert (brother4:bus2;dev2 ADS-1300 erkannt; dev 004->007 nach Replug transparent); scan.sh paste-sicher (single quotes) |
> | v1.4.14 | 2026-11-23 | 2.10: Login-Hinweis — LXC-Konsole (CT-Linux-Login) vs. Paperless-WebUI (Admin); Passwort-Reset via pct exec/manage.py changepassword |
> | v1.4.13 | 2026-11-23 | 2.10: ganze usbfs (/dev/bus/usb) in CT mounten (libusb enumeriert das Verzeichnis, einzelner Node reicht nicht); brsaneconfig4 nur fuer Netzwerk — USB auto-detect per VID:PID; Diagnose ergaenzt |
> | v1.4.12 | 2026-11-23 | 2.10: dll.conf-Fallback ohne doppelte Quotes (Paste-Problem) |
> | v1.4.11 | 2026-11-23 | 2.10 Schritt 5: trixie-Paketnamen korrigiert (libsane1 statt libsane/libsane-extras) + dll.conf-Fallback für brscan4 |
> | v1.4.10 | 2026-11-23 | 2.10 Schritt 5: Skript via pct push statt pct exec bash -c (offene Quote beim Pasten) |
> | v1.4.9 | 2026-11-23 | 2.10 Schritt 5: brscan4-deb-URL konkretisiert (dlf105200, brscan4-0.4.11-1.amd64.deb) |
> | v1.4.8 | 2026-11-23 | 2.10: udev MODE=0666 (unpriv. LXC: host-root = nobody, sonst EACCES beim Scan); verifiziert: Symlink hostseitig OK, im CT 102 als 189,131 sichtbar |
> | v1.4.7 | 2026-11-23 | 2.10: `pct restart` -> `pct reboot` korrigiert (Kommando existiert so nicht) |
> | v1.4.6 | 2026-11-23 | 2.10 Schritt 2: groupadd scanner + udevadm trigger --action=add + Diagnose (udevadm test), falls Symlink fehlt |
> | v1.4.5 | 2026-11-23 | 2.10: Hinweis ergänzt — auf pve als root ohne `sudo` arbeiten (Proxmox hat kein sudo); Host-Befehle in 2.10 ohne sudo |
> | v1.4.4 | 2026-11-23 | 2.10: Paperless-LXC = CTID 102 eingetragen |
> | v1.4.3 | 2026-11-23 | 2.10: USB-ID des ADS-1300 eingetragen (VID:PID 04f9:0706, erfasst via lsusb); Serial in udev-Regel optional |
> | v1.4.2 | 2026-11-23 | 2.10 auf Ist-Zustand umgebaut (Paperless = Proxmox-LXC): Schritt-für-Schritt USB-Passthrough ADS-1300 (udev-Symlink, cgroup/mount.entry, brscan4 im LXC, Scan→Consume) |
> | v1.4.1 | 2026-11-23 | NEU 2.10: Scanner-Durchreichung ADS-1300 (udev-Symlink `/dev/brother-ads1300`, brscan4, Sidecar→Consume) |
> | v1.4.0 | 2026-11-23 | Neue Phase 4: KI-Portal Homeserver (eigene VM in KI-VLAN 50, MCP-Gateway für Proxmox-API + HA-API mit dedizierten Minimalrecht-Tokens, vpn-only Zugang, Audit-Log, Freigabe für destructive Ops) |
> | v1.3.0 | 2026-11-23 | Beschluss: **KEIN Tailscale** (WireGuard auf der UDM bleibt einziger Remote-Zugang); Phase-1-Review: Backends bis Phase 2 auf Unraid (`<UNRAID_IP>`) + Firewall-Regel 2 temporär erweitern, NPM-Admin nur per SSH-Tunnel erreichbar, CrowdSec-Log-Mount korrigiert, restic-Zugang für den Futro ergänzt |
> | v1.2.3 | 2026-11-01 | Migrations-Sonntag-Ergebnisse: Phase-0-Abnahme erteilt (SMART-Gate sdb via Zonentest-Kompensation 279GiB @ 84,7 MB/s fehlerfrei); restic-Initial 536,6 GiB auf Hetzner erfolgreich, Cron scharf; verbindliches Storage-Layout (Dataset-Tabelle mit Besitzern: photos/documents/cloud/media/cameras/backup); tank/cloud-Definition (Sync-Dateien, kein Archiv); Dokumenten-Struktur ulli/nadine/familie; Paperless-Philosophie A (DB-zentriert, Storage-Paths, Altdaten-Import, DB-Dump im Backup); Vaultwarden-first-Prinzip + Credential-Handling Migrationsphase; Hardware: GPU + Coral ausgebaut (Frigate-Relikte), 10G-Netzwerkkarte verworfen (Engpassanalyse), Investitionspriorität RAM/Storage; Unraid-Cron-Syntax-Warnung (kein Benutzerfeld!); SSH-Port 2002 + Key-Auth; Dashboard status-cli.sh; logrotate-Baustein für Phase 3 |
> | v1.2.2 | 2026-10-31 |
> | **v1.2.2 (aktuell)** | 2026-10-31 | Praxis-Erkenntnisse eingearbeitet: Inventar-Tabelle 0.0a-1 mit erfassten Seriennummern/by-IDs (WD30EFAX x2, CT1000P3SSD8, MQ01ABD100); Hetzner-Sub-Account-SSH-Key-Prozedur (Key via SFTP in ~/.ssh/authorized_keys, Sub-Account-Domain u706080-sub1.your-storagebox.de); Unraid-Hinweis /tmp=RAM (keine großen Restore-Ziele); domains/Macinabox wird nicht migriert (nur lokale Archiv-Kopie); Restore-Repeat mit Macinabox-Exclude |
> | v1.2.1 | 2026-10-31 | Gemeinsames Dokument: PDF aus Markdown erzeugt, altes Roadmap-PDF eingestellt |
> | **v1.2.0 (aktuell)** | 2026-10-30 | Beschlüsse aus Vergleich mit Alternativ-Anleitung eingearbeitet: Alt-Platten bleiben EINGEBAUT (2.1a umgeschrieben, Migration über temporären bulk-Pool); tank-Mirror-Endziel + dedizierter backup-Pool mit strikter Abfolge (3.1); sanoid/syncoid-Nächtliche Replikation inkl. readonly-Schutz (3.1a); externe USB-Platte als dauerhaftes lokales restic-Tier (3.1b); DMZ-Option B: Futro in eigenem VLAN mit 5-Regel-Set (0.5 erweitert); TrueNAS als Option geprüft und bewusst verworfen (Architektur-Notiz) |
> | v1.1.0 | 2026-10-30 | Migrationssicherheit ergänzt: 0.0a Inventur, 0.0b SMART-Gate, 0.0c Container-Doku, 0.0d Flash-Backup, 0.0e Secrets-Export; 2.1 rsync-Verifikation + externe Backup-Platte, 2.1a Alt-Platten-Rollback, 2.9a 14-Tage-Beobachtung; 3.4 Platten-Freigabe, 3.5 nmap-Check; Platzhalter-Tabelle erweitert |
> | v1.0.0 | 2026-10-30 | Initiale Version: 4 Phasen mit Befehlen (Hetzner/restic, Futro-Edge-Box, Proxmox-Migration, Finalisierung), Abschlusstests je Phase |
>
> **Git-Tags:** Der Stand jeder Version ist über ein Git-Tag (`v1.0.0`, `v1.1.0`, …) im Repository markiert. Änderungen zwischen Versionen: `git diff v1.0.0 v1.1.0` bzw. auf GitHub unter *Releases/Tags* bzw. im Commit-Vergleich.

**Platzhalter-Konvention:** Alle Werte in `<...>` sind durch deine individuellen Werte zu ersetzen:
>
> | Platzhalter | Bedeutung | Beispiel |
> |---|---|---|
> | `<DOMAIN>` | Deine externe Domain | `example.duckdns.org` |
> | `<FUTRO_IP>` | Feste IP des Futro | `192.168.10.5` |
> | `<SRV_IP>` | Feste IP des Proxmox-Hauptserver | `192.168.10.10` |
> | `<T630_IP>` | Feste IP des T630 | `192.168.10.20` |
> | `<USER>` | Dein sudo-Benutzer | `admin` |
> | `<WG_PORT>` | WireGuard-Port | `51820` |
> | `<HETZNER_USER>` | Hetzner Storage Box Benutzer | `u12345` |
> | `<HBX_HOST>` | Hetzner Storage Box Host | `u12345.your-storagebox.de` |
> | `<HETZNER_SUBID>` | Storage Box Sub-ID | `s12345` |
> | `<NETZ>` | Dein LAN-Subnetz | `192.168.10.0/24` |
> | `<WG_NETZ>` | WireGuard-Subnetz | `10.10.0.0/24` |
> | `<ARRAY_HDD1_ID>` / `<ARRAY_HDD2_ID>` | by-id-Kennungen der Array-Platten – **erfasst**: `ata-WDC_WD30EFAX-68JH4N0_WD-WX12D4071P2X` / `ata-WDC_WD30EFAX-68JH4N1_WD-WX92D91FJ49T` | siehe Inventar 0.0a-1 |
> | `<TEMP_HDD_ID>` | by-id-Kennung der bisher ungenutzten 3-TB-HDD (temp. bulk) | `ata-WDC_WD30..._YYYY` |
> | `<USB_DISK>` / `<USB_UUID>` | Externe USB-Backup-Platte / ihre UUID (`blkid`) | `/dev/sde` |
> | `<UNRAID_IP>` | IP des Unraid-Servers (heute) | `192.168.10.30` |
> | `<EXT_DEV>` | Externe Backup-Platte | `/dev/sdE` |
> | `<HDD_DEV>` | 3-TB-HDD (Pool-Kandidat) | `/dev/sdb` |
> | `<GATEWAY_IP>` | Gateway (UDM Pro) | `192.168.10.1` |
> | `<SHARE_MIT_PLATZ>` | Unraid-Share mit Platz für Doku/Backups | `backup` |

**Golden Rule vor jedem Schritt:** Aktuelles Backup vorhanden? Dann erst weitermachen.

---

## Verbindliche Architektur-Beschlüsse (Phase-0-Abnahme 2026-11-01)

### A. Storage-Layout tank (verbindlich für Phase 2.3/3.1)

| Dataset | Besitzer (schreibend) | Konsumenten (lesend) | Backup-Priorität |
|---|---|---|---|
| `tank/photos` | Immich | HA, Nextcloud via External Storage | hoch (production-Template) |
| `tank/documents` | Paperless | Nextcloud via External Storage | hoch |
| `tank/cloud` | Nextcloud | – | hoch |
| `tank/media/movies` | – (manuelle Ablage) | Jellyfin (perspektivisch) | mittel |
| `tank/media/music` | – (manuelle Ablage) | Music Assistant, Jellyfin | mittel |
| `tank/cameras` | Reolink (SMB) | HA, 14-Tage-Cleanup | niedrig (kein Offsite) |
| `tank/backup` | Proxmox-Host | – | Systemsicherung |

**Regel:** Pro Dataset genau EIN schreibender Besitzer – alle anderen Zugriffe read-only oder via External-Storage-Bindung.

**`tank/cloud`-Definition:** Ausschließlich Nextcloud-Sync-Dateien (persönliche Dokumente, Sync-Ordner, kleine App-Syncs). KEIN Archiv, KEINE Fotos (→ photos), KEINE Medien (→ media), KEINE Dienst-Datenbanken.

**Dokumenten-Struktur (wird von Paperless-Storage-Paths generiert, nicht manuell gepflegt):**
```
tank/documents/
├── ulli/        (Tag-basiert generiert)
├── nadine/
├── familie/     (wohnen, versicherungen, fahrzeuge, gesundheit...)
└── _archiv/
```

### B. Paperless-Philosophie A: datenbankzentriert (Beschluss)

- Paperless verwaltet ALLE Dokumente (WebUI/App als primärer Zugang)
- Struktur entsteht über Tags (ulli/nadine/familie) + Dokumenttypen + **Storage-Paths**:
  `tank/documents/{tag_person}/{document_type}/{created_year}/{title}`
- Ordner auf tank/documents sind das automatisch generierte Abbild, NICHT manuell sortieren
- Altdaten-Migration (120 GB): Import über Paperless-Mechanik (consume), NICHT direkt in originals/ kopieren
- Backup-Skript-Erweiterung: `pg_dump` der Paperless-DB vor dem restic-Datei-Backup
- Nextcloud-Anbindung: tank/documents als External Storage (lesen + Scan-Ablage in Consume-Bereich)

### C. Migrationsreihenfolge: Vaultwarden-first (Beschluss)

1. Proxmox-Host installiert + gehärtet (2FA, SSH-Key)
2. ZFS-Pools + Datasets
3. WireGuard-Zugang (UDM) verifiziert
4. **Vaultwarden-LXC – Prio 1** (Restore aus restic-Bestand, VPN-only)
5. NPM + CrowdSec auf Futro (Phase 1)
6. Weitere LXCs (Paperless, Nextcloud, Immich, Traccar) – Credentials direkt in Vaultwarden

**Credential-Handling Migrationsphase:** Übergangs-Credentials verschlüsselt auf Laptop (KeePassXC/gpg-Zip, NIEMALS Klartext), nach Vaultwarden-Livegabe einpflegen, Übergangsdatei löschen. Ausgenommen von Vaultwarden: restic-Passphrase (bleibt auf den 2 USB-Sticks, Henne-Ei-Prinzip).

### D. Hardware-Beschlüsse (2026-11-01)

| Beschluss | Begründung |
|---|---|
| **GPU ausbauen** (einmotten, antistatisch) | Frigate gestrichen – kein Zweck; Reserve für späteres evtl. Jellyfin-Transcoding |
| **Coral ausbauen** (einmotten) | Frigate-Relikt, kein Zweck im Zielbild |
| 10G-Netzwerkkarte verworfen | Engpassanalyse: 2.5GbE > alle realen Workloads (WAN 300M, Clients GbE, HDDs ~180 MB/s) |
| Investitionspriorität: RAM (2×32 GB erst bei ARC-Trefferquote <90 %) → Storage | Realistische Workload-Analyse |
| Schrank-Fund: 3-TB-HDD (WD Red/IronWolf) | Pool-Kandidat #3, beim Aufschrauben anschließen + SMART-testen |

**Aufschraub-Checkliste:** Schrank-3TB + dritte HDD + 250-GB-SSD einbauen · GPU + Coral ausbauen · Seriennummern/by-IDs erfassen · SMART-Tests der Neuzugänge

### E. Betriebliche Lektionen aus Phase 0 (Unraid-spezifisch)

1. **Unraid-cron.d-Dateien haben KEIN Benutzerfeld!** Debian-Syntax `… root befehl` erzeugt Minutentakt-Spam (`root: command not found`). Syntax: `0 3 * * * bash /pfad/skript.sh`
2. **Unraid-/tmp liegt im RAM** – keine großen Restore-Ziele dorthin (Sparse-Dateien sprengen das RAM)
3. SSH aktiv mit Port 2002 + Key-Auth (Laptop-Key hinterlegt)
4. Status-Dashboard: `bash /boot/custom/homelab-status/status-cli.sh` – Aufruf vom Laptop via `watch -n 30 'ssh -p 2002 root@<UNRAID_IP> bash /boot/custom/homelab-status/status-cli.sh'`
5. Hetzner-Storage-Box-Sub-Accounts: eigene Domain (`uXXXXX-sub1.your-storagebox.de`), Key via SFTP in `~/.ssh/authorized_keys`, restricted Shell (keine Pipes/Redirects)
6. SMART-Longtest-WD30EFAX-Quirk: Hänger bei 10 % Remaining ohne Plattendefekt – Kompensation via dd-Zonen-Vollltest (279 GiB @ 84,7 MB/s fehlerfrei = Abnahme mit Vermerk)
7. Dashboard/Webserver-Versuche auf Unraid obsolet (kein busybox/python im PATH) – CLI-Dashboard via SSH ist der Weg

### F. Logrotate-Baustein (Phase 3, auf Proxmox-Host)

```bash
# /etc/logrotate.d/restic-backup
/var/log/restic.log /var/log/restic-first.log {
    weekly
    rotate 8
    missingok
    notifempty
    compress
    delaycompress
}
```

### G. Kein Tailscale (Beschluss v1.3.0, 2026-11-23)

**WireGuard auf der UDM Pro (Phase 0.8) bleibt der EINZIGE Remote-Zugang.** Tailscale wird nicht eingeführt:

- **Kein Mehrwert** gegenüber dem bestehenden WireGuard: öffentliche WAN-IP (kein CGNAT/NAT-Traversal nötig), ein Standort, Client-Einrichtung per QR-Code. Zugriffssteuerung existiert bereits über UDM-Firewall-Regeln + NPM-Access-Lists.
- **Tailscale Funnel/Serve würde den DMZ-Rand (Futro/NPM/CrowdSec) umgehen** — bewusst nicht gewollt; öffentliche Dienste bleiben auf Port-Forward 80/443 → Futro.
- **Fremder Control-Plane** (Login über Drittanbieter-SSO) kollidiert mit dem Ansatz „möglichst wenig Fremdes" (UDM lokal gehärtet). Self-hosted **headscale** wäre ein zusätzlicher Dienst in der DMZ und würde die Angriffsfläche der Edge-Box vergrößern.
- **Future:** Tailscale SSH (identitätsbasiert, optional Session-Recording) kann später isoliert fürs Server-Management nachgerüstet werden — ohne Änderung am VPN-/DMZ-Design. Falls eingeführt: `100.64.0.0/10` firewall-seitig exakt wie `<WG_NETZ>` behandeln.

### H. KI-Portal Homeserver (Beschluss v1.4.0, 2026-11-23)

- **Ja, grundsätzlich möglich:** Proxmox (REST-API `/api2/json` + API-Tokens mit Privilege Separation) und Home Assistant (REST/WebSocket-API + Long-Lived Tokens) sind vollständig automatisierbar; MCP-Server kapseln genau solche Zugriffe.
- **Portal statt Direktzugriff:** Die externe KI (z. B. Mistral) erhält **niemals direkten Zugriff** auf Proxmox/HA und sieht **keine Credentials**. Eine eigene VM (`ki-portal`) in einem **eigenen KI-VLAN 50 (192.168.50.0/24)** vermittelt exklusiv über kuratierte MCP-Tools (Phase 4).
- **Minimalrechte:** Dedizierter Proxmox-User `ai-portal@pve` + API-Token (PrivSep, Ablaufdatum), Rolle z. B. `VM.Allocate/Audit/Config.*/PowerMgmt` + `Datastore.*` **nur auf Pool/Storage `bulk`/`fast`** — kein `Sys.*`, keine User-/Netzwerkverwaltung. Dedizierter HA-User + Long-Lived Token.
- **Netzwerk-Isolation:** KI-VLAN darf nur → Proxmox TCP 8006, → HA TCP 8123, → AdGuard UDP/TCP 53, → WAN (Mistral-API, Updates). **Blockiert:** KI-VLAN → Trusted/IoT/DMZ/Management. Portal-UI nur aus `<WG_NETZ>` erreichbar (NPM `ki.<DOMAIN>` mit Access List „vpn-only", analog 1.9).
- **Sicherheitsrails:** Audit-Log aller KI-Aktionen, Allowlist (nur freigegebene Templates, Ressourcen-Limits hart kodiert), Human-in-the-Loop (Freigabe) für destructive Ops (stop/delete/rollback), Rate-Limit, Token-Rotation, Notfall = Token revoken + VM stoppen.

---

**Leitlinie:** Datensicherheit vor Geschwindigkeit.

**Rollback-Prinzip (wichtigstes Sicherheitsnetz der gesamten Migration):** Die alten
Unraid-Datenplatten werden beim Umbau **ausgebaut, beschriftet und antistatisch gelagert**
und bleiben **UNANGETASTET**, bis alle Abschlusstests von Phase 3 bestanden sind.
Notfall-Rollback = Platten wieder einbauen, Unraid-Stick booten, Array starten – fertig.
Erst danach werden sie gelöscht oder einem Pool zugeführt (siehe 3.4).

---

## Phase 0 – Vorbereitung, Backup-Basis & UDM-Hardening

### 0.0a Bestandsaufnahme & Inventur (auf dem Unraid-Server)

```bash
ssh root@<UNRAID_IP>
mkdir -p /boot/migration-doku

# Platten, Geräte, Seriennummern erfassen und dokumentieren:
lsblk -o NAME,SIZE,MODEL,SERIAL,MOUNTPOINT | tee /boot/migration-doku/lsblk.txt

df -h /mnt/user /mnt/cache

# Datenmengen je Share (für Zeitplanung des rsync):
du -sh /mnt/user/* | sort -h | tee /boot/migration-doku/du-shares.txt
```

### 0.0a-1 Inventar-Tabelle (erfasst am 2026-10-31, Host "Smartie")

| Gerät | Modell | Seriennummer | by-id (für zpool create) | Rolle (Ziel) |
|---|---|---|---|---|
| sdb | WDC WD30EFAX-68JH4N0 (2,7 TB) | WD-WX12D4071P2X | `ata-WDC_WD30EFAX-68JH4N0_WD-WX12D4071P2X` | Unraid-Array → später **tank-Mirror** (1/2) |
| sdc | WDC WD30EFAX-68JH4N1 (2,7 TB) | WD-WX92D91FJ49T | `ata-WDC_WD30EFAX-68JH4N1_WD-WX92D91FJ49T` | Unraid-Array → später **tank-Mirror** (2/2) |
| – (nicht angeschlossen) | WDC 3-TB-HDD | **noch zu erfassen** | nach Anschluss via `ls -l /dev/disk/by-id/` | temporärer **bulk**-Pool → später **backup**-Pool |
| – (nicht angeschlossen) | 250-GB-SSD | **noch zu erfassen** | nach Anschluss erfassen | **Proxmox-OS-Boot** (Phase 2.2) |
| nvme0n1 | Crucial CT1000P3SSD8 (1 TB) | 2320E6D694BB | `nvme-CT1000P3SSD8_2320E6D694BB` | **fast**-Pool (VM/LXC-Disks, DBs) |
| sdf | Toshiba MQ01ABD100 (931,5 GB, USB-Intenso-Gehäuse) | X5VBW9D3T | `wwn-0x5000039694984922` | **Externe Backup-Platte** (lokale 2. Kopie, rsync-Ziel) |
| sda | Intenso Micro Line (3,7 GB) | 04EC7300000007E9 | `usb-Intenso_Micro_Line_04EC7300000007E9-0:0` | **Unraid-Boot-Stick** (im Server; archivieren nach Migration) |
| Mainboard | **ASRock B550M-ITX/ac** (v1.4.32) | — | — | Host "Smartie" (Proxmox); Rear-USB-C = USB 3.2 Gen2 10Gb/s **daten-only, kein USB-PD** (max 5V/3A wenn ueberhaupt) — fuer ADS-1300 NICHT ausreichend beim Scannen -> AC-Adapter/powered Hub (siehe 2.10; v1.4.33 bevorzugt: Brother LK-1001CEU = SA-AD-001 am DC-Eingang + C-A-Datenkabel an USB-A) |
| CPU | AMD Ryzen 7 5700G (Radeon Graphics) | — | — | Host |
| RAM | 32 GB DDR4 | — | — | Host |

> **Hinweise:** (1) `sdX`-Namen können sich nach Reboots ändern – für `zpool create` ausschließlich die by-id-Namen verwenden. (2) Die Platzhalter `<ARRAY_HDD1_ID>`/`<ARRAY_HDD2_ID>` in Phase 3.1 sind damit aufgelöst: `ata-WDC_WD30EFAX-68JH4N0_WD-WX12D4071P2X` und `ata-WDC_WD30EFAX-68JH4N1_WD-WX92D91FJ49T`. (3) Nach dem Anschluss der dritten HDD und der 250-GB-SSD: Seriennummern hier nachtragen (Befehl: `ls -l /dev/disk/by-id/ | grep -v part`). (4) Der Passphrase-Stick "restic-key2" (Micro Line 3,7 GB – Seriennummer beim nächsten Einstecken erfassen) trägt die Restic-Passphrase; Verwahrung getrennt von "restic-key1" (14,7 GB Silicon-Power).

### 0.0b SMART-Gate (nur einwandfreie Platten wandern in den ZFS-Pool)

**Kriterium: Reallocated / Pending / Uncorrectable = 0. Platten mit Wert > 0 NICHT
für den Pool verwenden.**

```bash
apt install -y smartmontools   # falls nicht vorhanden

for d in /dev/sd? /dev/nvme?n1; do
  echo "=== $d ==="
  smartctl -H -A $d | grep -E "overall|Reallocated|Pending|Uncorrectable|Power_On|Percentage Used|Media and Data"
done | tee /boot/migration-doku/smart-uebersicht.txt

# Für die 3 zukünftigen Pool-HDDs: Langen Selbsttest ausführen (dauert Stunden!)
smartctl -t long /dev/<HDD_DEV>
# später Ergebnis prüfen:
smartctl -l selftest /dev/<HDD_DEV>
```

### 0.0c Docker-Container dokumentieren (Vorbereitung der Migration)

```bash
docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}" \
  > /boot/migration-doku/container-liste.txt

for c in $(docker ps -aq); do
  docker inspect $c > /boot/migration-doku/inspect-$(docker inspect --format '{{.Name}}' $c | tr -d '/').json
done

# Unraid-Docker-Templates mitkopieren (enthält alle ENV/Volumes/Ports!):
cp -r /boot/config/plugins/dockerMan/templates-user /boot/migration-doku/templates

# Doku AUSSERHALB des Servers sichern (Laptop o. ä.):
# scp -r root@<UNRAID_IP>:/boot/migration-doku ~/migration-doku/
```

### 0.0d Unraid-Flash-Backup

```bash
cp -r /boot /mnt/user/<SHARE_MIT_PLATZ>/unraid-flash-backup-$(date +%F)
# ZUSÄTZLICH über die GUI: Main > Flash > Flash Backup
# Datei außerhalb von Unraid ablegen (Laptop, externe Platte)
```

### 0.0e Geheimnisse/Secrets sichern (vor der Migration, PFLICHT!)

Diese Werte gehen bei einer Neu-Installation verloren und müssen extern gesichert sein:

| Was | Wie sichern |
|---|---|
| Vaultwarden Vault | GUI: Tools > Export Vault > **.json Encrypted** (Passwort-Wortfolge separat notieren) |
| Vaultwarden `ADMIN_TOKEN`, `rsa_key.*` | aus Appdata-Verzeichnis, in Passwortmanager |
| Nextcloud `config.php` | `passwordsalt`, `secret`, `instanceid` (in Passwortmanager, nie im Klartext in Git) |
| Paperless `PAPERLESS_SECRET_KEY` | aus Docker-Template/ENV, in Passwortmanager |
| DDNS-Updater API-Token | Provider-Konsole bzw. ENV |
| CrowdSec Enrollment-Key | `cscli`-Ausgabe bzw. Config |
| Restic-Passphrase | USB-Stick (0.2) + Passwortmanager als Backup |

```bash
# Beispiel Vaultwarden-Keys aus dem Unraid-Appdata-Verzeichnis:
tar czf /mnt/user/<SHARE_MIT_PLATZ>/vaultwarden-keys-$(date +%F).tgz \
  /mnt/user/appdata/vaultwarden/
# Achtung: diese Datei NICHT unverschlüsselt in Git oder Cloud ablegen!
# Auf dem Laptop verschlüsselt ablegen (z. B. 7z/gpg).
```

### 0.1 Hetzner Storage Box & restic einrichten (auf dem aktuellen Unraid-Server bzw. späteren Hauptserver)

```bash
# restic installieren (Debian/Ubuntu)
sudo apt update && sudo apt install -y restic

# SSH-Zugang zur Storage Box testen (Hetzner: ssh auf Port 23, Subuser anlegen!)
# Wichtig: In der Hetzner-Konsole einen Sub-Account mit Subpath anlegen,
# z. B. /home/<HETZNER_SUBID>/restic  und SSH-Key-Auth aktivieren
ssh -p 23 <HETZNER_USER>@<HBX_HOST> "mkdir -p restic"

# SSH-Key fuer die Box erzeugen (nur fuer Backup, ohne Passphrase, da Cron-Job)
ssh-keygen -t ed25519 -f ~/.ssh/hetzner_bfx -N ""
ssh-copy-id -p 23 -i ~/.ssh/hetzner_bfx.pub <HETZNER_USER>@<HBX_HOST>

# ~/.ssh/config Eintrag ergaenzen:
cat >> ~/.ssh/config <<'EOF'
Host hbx
    HostName <HBX_HOST>
    User <HETZNER_USER>
    Port 23
    IdentityFile ~/.ssh/hetzner_bfx
EOF
chmod 600 ~/.ssh/config

# Restic-Repository initialisieren (verschluesselt!)
# PASSPHRASE: lang & zufaellig erzeugen und auf USB-Stick sichern (siehe 0.2)
openssl rand -base64 32   # -> Ausgabe = <RESTIC_PASSPHRASE>
export RESTIC_REPOSITORY="sftp:hbx:restic"
export RESTIC_PASSWORD="<RESTIC_PASSPHRASE>"
restic init
```

### 0.2 Passphrase/Key auf USB-Stick verwahren

```bash
# Zwei USB-Sticks mounten (z. B. /media/usb1 und /media/usb2), dann:
echo "<RESTIC_PASSPHRASE>" > /media/usb1/restic_key.txt
echo "<RESTIC_PASSPHRASE>" > /media/usb2/restic_key.txt
chmod 600 /media/usb1/restic_key.txt /media/usb2/restic_key.txt
# Stick 1: Tresor o. ae. - Stick 2: anderer Ort. NICHT auf Server lassen, NICHT in Vaultwarden.
```

### 0.3 Backup-Job einrichten (Cron)

```bash
sudo tee /etc/restic-env <<'EOF'
export RESTIC_REPOSITORY="sftp:hbx:restic"
export RESTIC_PASSWORD="<RESTIC_PASSPHRASE>"
EOF
sudo chmod 600 /etc/restic-env

# Backup-Skript
sudo tee /usr/local/bin/backup-offsite.sh <<'EOF'
#!/bin/bash
set -e
source /etc/restic-env
# Pfade anpassen: Unraid-Shares bzw. spaeter Proxmox-Datasets
restic backup /mnt/user/nextcloud /mnt/user/paperless /mnt/user/vaultwarden \
  --tag daily
# Alte Snapshots aufraeumen (Keep: 7 Tage, 4 Wochen, 6 Monate)
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
EOF
sudo chmod +x /usr/local/bin/backup-offsite.sh

# Cron: taeglich 02:00 Uhr
echo "0 2 * * * root /usr/local/bin/backup-offsite.sh >> /var/log/restic.log 2>&1" \
  | sudo tee /etc/cron.d/restic-backup
```

### 0.4 Restore-Test (PFLICHT vor Weitermachen!)

```bash
source /etc/restic-env
restic snapshots                      # Backups listen
restic restore latest --target /tmp/restore-test --path /mnt/user/vaultwarden
diff -r /mnt/user/vaultwarden /tmp/restore-test/mnt/user/vaultwarden && echo "RESTORE OK"
rm -rf /tmp/restore-test
```

### 0.5 Netzwerk-/IP-Plan dokumentieren – inkl. DMZ für den Futro (Beschluss v1.2.0, Option B)

```
Trusted VLAN 10: 192.168.10.0/24   (Laptops, Handys, Hauptserver, T630)
DMZ VLAN 20:     192.168.20.0/24   (NUR der Futro: AdGuard, NPM, CrowdSec, DDNS)
IoT VLAN 30:     192.168.30.0/24   (Zigbee-Geraete via Z2M, Kameras, Smart-Home)
Gast VLAN 40:    192.168.40.0/24   (nur Internet)
WG-Netz:        10.10.0.0/24     (WireGuard-Clients)

Feste IPs:
<FUTRO_IP>  = 192.168.20.5   (DMZ! Edge-Box: AdGuard, NPM, CrowdSec, DDNS)
<SRV_IP>    = 192.168.10.10  (Proxmox-Hauptserver, Trusted)
<T630_IP>   = 192.168.10.20  (HA, MQTT, Z2M, Trusted)
```

**DMZ-Firewall-Regeln auf der UDM (5 Regeln, einmalig einrichten):**

| # | Richtung | Regel | Zweck |
|---|---|---|---|
| 1 | Internet → DMZ | erlauben: TCP 80, 443 → `<FUTRO_IP>` | Exposition minimal |
| 2 | DMZ → Server-VLAN | erlauben: TCP `<NC_PORT>`, `8123` → `<SRV_IP>`/`<T630_IP>` | NPM darf NUR die Backends erreichen |
| 3 | DMZ → Management (UDM, Proxmox UI, T630 UI) | **BLOCKIEREN** | Kompromittierter Futro sieht keine Admin-UIs |
| 4 | DMZ → IoT | **BLOCKIEREN** | Kein Sprungbrett zu Kameras/Smart-Home |
| 5 | Alle → DMZ | erlauben: UDP 53 (DNS → AdGuard); Admin-Zugriff auf Futro nur aus Trusted/VPN | AdGuard-Dienst für alle Netze |

**UDM-Konfiguration (UI):** Networks → Create VLAN Network (DMZ, VLAN-ID 20, Subnet 192.168.20.0/24, kein DHCP nötig – Futro bekommt statische IP) → Firewall → Rules nach obiger Tabelle anlegen (regelmäßig prüfen: DMZ darf initiativ NUR zu Regel-2-Zielen).

**Futro anschließen:** Switch-Port, an dem der Futro hängt, in der UDM auf Port-Profil DMZ/VLAN 20 setzen (Networks → Switch-Port-Konfiguration).

**Architektur-Notiz (Beschluss v1.2.0):** TrueNAS als NAS-Schicht wurde geprüft und **bewusst verworfen** – ZFS läuft direkt auf Proxmox, eine zusätzliche NAS-VM würde nur Verwaltungsaufwand und RAM kosten, ohne Sicherheits- oder Datenmehrwert. Daten liegen in plain ZFS-Datasets, eine spätere Migration bleibt jederzeit möglich.

### 0.6–0.7 UDM Pro härten (Konsole/GUI-Schritte)

1. Unifi-UI → **Settings → Internet Security / Telemetrie**: Datenfreigabe minimieren
2. **Settings → System → Remote Access**: Cloud-Fernverwaltung **deaktivieren**
3. Unifi-Konto: **2FA aktivieren** (account.ui.com → Security)
4. Settings → System → Firmware: Auto-Update **aus**, nur Benachrichtigung; Updates manuell im Wartungsfenster
5. Firewall-Regel: Management (UDM-UI 443/8443, SSH 22) nur aus `<NETZ>` und `<WG_NETZ>` erlauben
6. Keine Port-Forwards auf UDM-Dienste (nur spaeter 80/443 → Futro)

### 0.8 WireGuard auf der UDM

1. Unifi-UI → **Settings → VPN → WireGuard** → Server erstellen
2. Port: `<WG_PORT>`, Netz: `10.10.0.0/24`
3. Client (z. B. Handy) hinzufügen, Konfigurations-QR scannen
4. UDM-Firewall: `<WG_NETZ>` darf Management + Vaultwarden-Host erreichen

### ✔ Abschlusstest Phase 0

```bash
# Restore-Test (0.4) lieferte "RESTORE OK"
grep -c "error" /var/log/restic.log || echo "keine Fehler im Log"
```
- [ ] Restore-Test bestanden
- [ ] **Inventur mit Seriennummern erstellt (0.0a), SMART aller Pool-Kandidaten unauffällig (0.0b)**
- [ ] **Container-Doku + Unraid-Flash-Backup außerhalb des Servers abgelegt (0.0c/0.0d)**
- [ ] **Vaultwarden-Export (verschlüsselt, .json) + alle Secrets extern gesichert (0.0e)**
- [ ] UDM von extern NICHT erreichbar (Handy im Mobilfunk: `https://<WAN-IP>` scheitert)
- [ ] 2FA-Login auf Unifi-Konto funktioniert
- [ ] WireGuard-Verbindung von extern aufgebaut; Management + künftiger Vaultwarden-Zugang über VPN erreichbar

---

## Phase 1 – Futro S920 als Edge-Box

### 1.1 Debian installieren & Grundhärtung

```bash
# Debian netinst (aktuelles stable) von debian.org als USB-Stick:
#   dd if=debian-netinst.iso of=/dev/sdX bs=4M status=progress
# Installation: nur SSH-Server + Standard-System, Benutzer <USER> anlegen

# Nach Installation auf dem Futro:
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y sudo curl git

# SSH haerten: nur Key-Auth, kein root-login
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh

# Lokalen Key hinterlegen (von deinem Rechner):
#   ssh-copy-id <USER>@<FUTRO_IP>

# Automatische Sicherheitsupdates
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades

# Statische IP setzen (z. B. /etc/network/interfaces oder netplan je nach Setup):
# Beispiel systemd-networkd (/etc/systemd/network/10-lan.network)
sudo tee /etc/systemd/network/10-lan.network <<'EOF'
[Match]
Name=enp1s0
[Network]
Address=<FUTRO_IP>/24
Gateway=<GATEWAY_IP>
DNS=127.0.0.1   # AdGuard laeuft spaeter lokal
EOF
sudo systemctl restart systemd-networkd
```

### 1.2 Docker + Compose

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker <USER>
# neu einloggen, dann:
mkdir -p ~/edge/{adguard,npm,crowdsec,ddns}
```

### 1.3 AdGuard migrieren (vom T630 auf den Futro)

```bash
# Auf dem T630: AdGuard-Config exportieren
docker exec adguard /bin/sh -c 'tar czf - /opt/adguardhome/conf' > adguard-backup.tar.gz
scp adguard-backup.tar.gz <USER>@<FUTRO_IP>:~/edge/adguard/

# Auf dem Futro:
cd ~/edge/adguard && tar xzf adguard-backup.tar.gz
# In conf/yaml: listen-port 53 pruefen, gebundene IP auf <FUTRO_IP> setzen

docker run -d --name adguard --restart always \
  -p 53:53/tcp -p 53:53/udp \
  -v ~/edge/adguard/opt/adguardhome/conf:/opt/adguardhome/conf \
  -v ~/edge/adguard/opt/adguardhome/work:/opt/adguardhome/work \
  adguard/adguardhome:latest

# Test vom Client (DNS-Server manuell auf <FUTRO_IP> stellen oder per DHCP):
dig @<FUTRO_IP> example.com
```

### 1.4 Alter AdGuard auf dem T630 (erst nach Abschlusstest stoppen!)

```bash
# Auf dem T630 (erst nachdem alles ueber den Futro laeuft):
docker stop adguard && docker rm adguard
```

### 1.5 CrowdSec + NPM

```bash
cd ~/edge/crowdsec
cat > docker-compose.yml <<'EOF'
services:
  crowdsec:
    image: crowdsecurity/crowdsec:latest
    container_name: crowdsec
    restart: always
    environment:
      COLLECTIONS: "crowdsecurity/nginx-proxy-manager crowdsecurity/http-cve"
    volumes:
      - ./config:/etc/crowdsec
      - ./data:/var/lib/crowdsec
      - ./npm-data/log/nginx:/var/log/nginx:ro   # v1.3.0: NPM schreibt Logs nach /data/log/nginx (npm-data-Volume)
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: npm
    restart: always
    ports:
      - "80:80"
      - "443:443"
      - "127.0.0.1:81:81"
    volumes:
      - ./npm-data:/data
      - ./npm-letsencrypt:/etc/letsencrypt
EOF
docker compose up -d

# Bouncer registrieren (API-Key generieren):
docker exec crowdsec cscli bouncers add npm-bouncer
# -> Ausgabe: <BOUNCER_KEY>

# Middleware in NPM: Stream-Config + CrowdSec-Bouncer (Plugin) einbinden:
# v1.3.0: Admin-UI ist auf 127.0.0.1 gebunden -> Zugriff NUR per SSH-Tunnel (von Geraet in Trusted-VLAN/VPN):
#   ssh -L 8181:127.0.0.1:81 <USER>@<FUTRO_IP>
#   dann im Browser: http://127.0.0.1:8181   (admin/changeme sofort aendern!)
# unter Settings -> crowdsec die <BOUNCER_KEY> eintragen.

# CrowdSec-Status pruefen:
docker exec crowdsec cscli bouncers list
docker exec crowdsec cscli alerts list
```

### 1.6 DDNS-Updater

```bash
cd ~/edge/ddns
cat > docker-compose.yml <<'EOF'
services:
  ddns:
    image: qmcgaw/ddns-updater
    container_name: ddns
    restart: always
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - ./data:/updater/data
EOF
# In data/config.json (Beispiel fuer DuckDNS; Provider-spezifisch anpassen):
cat > data/config.json <<'EOF'
{
  "settings": [],
  "answers": ["<DOMAIN>"],
  "providers": [{
    "provider": "duckdns",
    "zone": "<DOMAIN>",
    "domain": "<DOMAIN>",
    "token": "<DDNS_TOKEN>"
  }]
}
EOF
docker compose up -d
curl -s http://127.0.0.1:8000/update   # manuelles Update triggern, dann Provider-Konsole pruefen
```

### 1.7 NPM Proxy-Hosts anlegen (im Admin-UI, siehe 1.5: per SSH-Tunnel `http://127.0.0.1:8181`)

- Proxy-Host `cloud.<DOMAIN>` → `http://<UNRAID_IP>:<PORT_NEXTCLOUD>` (**bis Phase 2**, danach `<SRV_IP>`) — Let's-Encrypt-Zertifikat, HTTP-Verifikation
- Proxy-Host `ha.<DOMAIN>` → `http://<T630_IP>:8123`
- Erzwingen: „Websockets Support" für HA aktivieren
- **v1.3.0-Hinweis:** Bis Phase 2 laufen Nextcloud/Vaultwarden noch auf Unraid (`<UNRAID_IP>` = 192.168.10.30) — Firewall-Regel 2 (DMZ→Server-VLAN) temporär um `TCP <PORT_NEXTCLOUD>,<PORT_VAULTWARDEN> → <UNRAID_IP>` erweitern und nach dem Phase-2-Cutover wieder entfernen.

### 1.8 Cutover Port-Forwards (UDM-UI)

1. Alte Port-Forwards 80/443 (auf Unraid-NPM) **löschen**
2. Neue Port-Forwards: 80 + 443 → `<FUTRO_IP>`
3. Von extern (Mobilfunk) testen:
   - `https://cloud.<DOMAIN>` → Nextcloud-Login
   - `https://ha.<DOMAIN>` → HA-Login

### 1.9 Vaultwarden nur via VPN

1. NPM: Proxy-Host `vault.<DOMAIN>` → `http://<UNRAID_IP>:<PORT_VAULTWARDEN>` (bis Phase 2, danach `<SRV_IP>` — siehe 1.7-Hinweis)
2. NPM: Access List „vpn-only" anlegen: erlaubt `10.10.0.0/24` (WG-Netz), alle anderen blockiert
3. Access List dem Proxy-Host zuweisen

```bash
# Test von extern (ohne VPN) – MUSS scheittern:
curl -k --max-time 5 https://vault.<DOMAIN> && echo "FEHLER: erreichbar!" || echo "OK: blockiert"
# Test im VPN – muss funktionieren:
curl -k https://vault.<DOMAIN> | head -3
```

### 1.10 Futro-Image fuer Kaltreserve + Config-Backup

```bash
# Compose-Configs ins restic-Backup:
# v1.3.0: eigener Storage-Box-Sub-Account mit Subpath + eigener restic-Key für den Futro anlegen
# (Mechanik wie Phase 0.1), /etc/restic-env auf den Futro kopieren, dann:
source /etc/restic-env
restic backup ~/edge --tag futro-config
# Cron auf dem Futro (Root-Crontab via `sudo crontab -e`, dort KEIN Benutzerfeld):
#   0 3 * * * . /etc/restic-env && restic backup ~/edge --tag futro-config >> /var/log/restic-futro.log 2>&1

# SSD-Image mit Clonezilla (von USB-Stick booten, Futro-SSD -> externen USB-Stick klonen)
# Alternativ live (Futro im Single-User/Recovery), grob:
#   sudo dd if=/dev/sda of=/media/usb/futro-image.img bs=4M status=progress
```

### ✔ Abschlusstest Phase 1

- [ ] `dig @<FUTRO_IP> example.com` liefert Antworten; Internet auf allen Geraeten (Trusted/IoT/Gast) funktioniert
- [ ] T630-AdGuard gestoppt, DNS laeuft stabil ueber Futro
- [ ] `https://cloud.<DOMAIN>` und `https://ha.<DOMAIN>` extern erreichbar, gueltiges Zertifikat
- [ ] CrowdSec: `cscli decisions add --ip 1.2.3.4` → Test-Zugriff von dort (oder mit curl von extern gegen NPM mit gebannter Test-IP) wird geblockt; danach `cscli decisions remove --ip 1.2.3.4`
- [ ] Vaultwarden ohne VPN blockiert, mit VPN erreichbar (curl-Tests oben)
- [ ] DDNS-Eintrag beim Provider stimmt mit aktueller WAN-IP ueberein
- [ ] Clonezilla-/Image-Backup liegt vor, Kaltreserve dokumentiert

---

## Phase 2 – Hauptserver: Unraid → Proxmox

### 2.1 Finale Vollbackups (VOR dem Umbau, Unraid laeuft noch)

```bash
# Auf Unraid: Daten-Sync zur Hetzner-Box (restic, siehe Phase 0) einmal manuell:
/usr/local/bin/backup-offsite.sh

# ZUSAETZLICH auf eine externe Platte als komplette zweite Kopie (3-2-1!):
# ACHTUNG: Formatierung loescht alles auf dem Datentraeger,
# vorher zwingend mit lsblk identifizieren:
lsblk
parted /dev/<EXT_DEV> --script mklabel gpt mkpart primary ext4 0% 100%
mkfs.ext4 -L migration-backup /dev/<EXT_DEV>1
mkdir -p /mnt/disks/extern
mount /dev/<EXT_DEV>1 /mnt/disks/extern

# Nextcloud aufraeumen (spart Platz, reduziert Kopiermenge):
docker exec -u www-data <NEXTCLOUD_CONTAINER> php occ trashbin:cleanup --all-users
docker exec -u www-data <NEXTCLOUD_CONTAINER> php occ versions:cleanup
docker exec -u www-data <NEXTCLOUD_CONTAINER> php occ files:scan --all
docker image prune -a

# DB-Dumps der datenbankgestuetzten Dienste ziehen:
docker exec <DB_CONTAINER> mysqldump -u <DB_USER> -p<DB_PW> <DB_NAME> \
  > /mnt/user/<SHARE>/db-dumps/nextcloud-db.sql
# (analog fuer Paperless / Traccar / Immich)

# Vollstaendiger rsync (-aHAX: Hardlinks, ACLs, xattrs erhalten):
rsync -aHAX --info=progress2 --log-file=/mnt/disks/extern/rsync-backup.log \
  /mnt/user/ /mnt/disks/extern/backup/
# Bei Platzmangel optional: --exclude='<ERSETZBARER_SHARE>/'

### VERIFIKATION (Pflicht - Backup zaehlt erst mit leerer Differenz!):
rsync -aHAXcn --itemize-changes /mnt/user/ /mnt/disks/extern/backup/
# -> Ausgabe MUSS leer sein

# SHA-256-Stichproben vergleichen (3-5 groessere Dateien):
sha256sum /mnt/user/nextcloud/<STICHPROBE_DATEI>
sha256sum /mnt/disks/extern/backup/nextcloud/<STICHPROBE_DATEI>

# Inventar fuer spaetere Gegenpruefung:
cd /mnt/disks/extern/backup
find . -type f | wc -l > ../dateianzahl.txt
du -sh . > ../groesse.txt
cd ..
sync
umount /mnt/disks/extern
# Platte beschriften und physisch verwahren (2. Kopie, unabhaengig von Hetzner!)
```

### 2.1a Alt-Platten bleiben EINGEBAUT (Rollback-Sicherung, Beschluss v1.2.0)

Die Unraid-Array-Platten bleiben **eingebaut** und unangetastet. Proxmox wird auf der
250-GB-SSD installiert; die ungenutzte 3-TB-HDD wird als **temporärer Migrationspool
`bulk`** verwendet. Die Array-Platten werden erst nach dem 14-Tage-Gate (siehe 2.9a)
für den `tank`-Mirror freigegeben.

```
# 1. Unraid sauber herunterfahren: Main > Array > Stop, dann Tools > Shutdown
# 2. Platten beschriften (UNRAID-DISK1, UNRAID-DISK2, UNRAID-CACHE
#    + Seriennummer notieren) - sie bleiben EINGEBAUT
# 3. Unraid-USB-Stick separat aufbewahren, NICHT ueberschreiben
# 4. 250-GB-SSD und die ungenutzte 3-TB-HDD einbauen, NVMe bleibt drin
# 5. Server startet; BIOS/UEFI zeigt alle Datentraeger -> weiter mit 2.2
```

**NOTFALL-ROLLBACK** (Array-Platten wurden nicht angefasst, Unraid-Stick vorhanden):
```
# 1. Proxmox-Host sauber herunterfahren
# 2. Boot-Reihenfolge im BIOS auf Unraid-USB-Stick umstellen (oder SSD abziehen)
# 3. Unraid starten, Array starten -> Container laufen mit Stand aus 2.1
# 4. temporaeren bulk-Pool unangetastet lassen (er haelt die Migrationskopie)
```

**Wichtig fuer Phase 3 (tank-Mirror):** Vor dem Ueberbuehren der beiden Array-Platten
muessen die Daten verifiziert auf `bulk` UND extern (USB-Platte + Hetzner) liegen und
das 14-Tage-Gate bestanden sein - erst dann werden die Array-Platten geloescht und
als `tank`-Mirror neu angelegt. Eine Platte nie gleichzeitig als Zwischenpool
und Backup-Pool verwenden.

### 2.2 Proxmox installieren

1. Proxmox-VE-ISO von proxmox.com laden, USB-Stick: `dd if=proxmox.iso of=/dev/sdX bs=4M`
2. Boot: 250-GB-SSD als Ziel, ext4 (Boot-Platte), Land: de, Keyboard: de
3. Management-IP: `<SRV_IP>/24`, Gateway `<GATEWAY_IP>`
4. Nach Installation: Web-UI `https://<SRV_IP>:8006`
5. Repositories umstellen (kein Enterprise-Repo ohne Abo):

```bash
# Auf Proxmox-Host:
sed -i.bak 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  > /etc/apt/sources.list.d/pve-no-subscription.list
apt update && apt full-upgrade -y
```

### 2.3 ZFS-Storage anlegen (nach Installation, in Proxmox-Shell)

```bash
# 1TB NVMe = 'fast' (LXC-Disks, DBs)
zpool create -o ashift=12 fast /dev/disk/by-id/nvme-<NVME_ID>

# 3TB HDD = 'bulk' (Files, Docs, vzdump)
zpool create -o ashift=12 bulk /dev/disk/by-id/ata-<HDD_ID>

# Datasets (saubere Snapshot-/Quota-Politik je Dataset):
zfs create bulk/nextcloud
zfs create bulk/paperless
zfs create bulk/immich
zfs create bulk/cameras      # Snapshot-Politik: deaktiviert/24h (s. 2.4)
zfs create bulk/vzdump

# Proxmox-Storage einbinden (GUI: Datacenter -> Storage -> Add):
#   fast  : ZFS-Storage (oder Verzeichnis /fast via Verwaltung)
#   bulk/vzdump : "Backup"-Typ
```

### 2.4 zfs-auto-snapshot

```bash
apt install -y zfs-auto-snapshot
# Standard: alles snapshots. Kameras begrenzen:
zfs set com.sun:auto-snapshot=false bulk/cameras
# (oder frequelle Politiken je Dataset anpassen: zfs set com.sun:auto-snapshot:daily=true ...)
```

### 2.5 LXC-Migration – Reihenfolge & generisches Muster

Je Dienst (Vaultwarden → Paperless → Traccar → Immich → Nextcloud):

```bash
# 1. Template herunterladen (GUI oder CLI):
pveam update && pveam available --section system
pveam download local debian-12-standard_12.7-1_amd64.tar.zst

# 2. LXC anlegen (GUI: Create CT, unprivileged, nesting fuer Docker-frei LXCs)
#    oder CLI-Beispiel Vaultwarden:
pct create 101 local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst \
  --hostname vaultwarden --memory 512 --swap 512 \
  --net0 name=eth0,bridge=vmbr0,ip=<VAULT_IP>/24,gw=<GATEWAY_IP> \
  --rootfs fast:8 --unprivileged 1 --features nesting=1 \
  --start 1

# 3. Im LXC: Dienst installieren (Vaultwarden-Beispiel, Docker im LXC):
pct enter 101
apt update && apt install -y curl
curl -fsSL https://get.docker.com | sh
mkdir -p /opt/vw && cd /opt/vw
cat > docker-compose.yml <<'EOF'
services:
  vaultwarden:
    image: vaultwarden/server:latest
    restart: always
    environment:
      DOMAIN: "https://vault.<DOMAIN>"
      SIGNUPS_ALLOWED: "false"      # Geschlossen halten!
    volumes:
      - ./data:/data
    ports:
      - "<PORT_VAULTWARDEN>:80"
EOF
docker compose up -d

# 4. Daten migrieren (von Unraid auf LXC):
rsync -avh --progress <USER>@<UNRAID_IP>:/mnt/user/vaultwarden/ /opt/vw/data/
# bzw. DB-Dumps bei DB-gestuetzten Diensten:
#   docker exec <DB_CONTAINER> mysqldump ... > dump.sql  (Nextcloud!)

# 5. Intern testen: http://<VAULT_IP>:<PORT_VAULTWARDEN> (Login, Sync-Test)

# 6. NPM-Proxy auf neue IP umstellen (NPM-UI), dann alten Unraid-Dienst stoppen.
```

**Nextcloud-Spezifisch (Downtime-Fenster):**

```bash
# Vorab (im Betrieb) - Vorab-Sync der Files:
rsync -avh --progress <USER>@<UNRAID_IP>:/mnt/user/nextcloud/ /bulk/nextcloud/

# Im Wartungsfenster:
# Unraid: Nextcloud in Wartungsmodus:
sudo -u www-data php occ maintenance:mode --on
# Finaler Delta-Sync:
rsync -avh --delete --progress <USER>@<UNRAID_IP>:/mnt/user/nextcloud/ /bulk/nextcloud/
# DB-Dump auf Unraid ziehen und im neuen LXC importieren:
docker exec <DB_CONTAINER> mysqldump -u <DB_USER> -p<DB_PW> nextcloud > nextcloud-db.sql
# Neuer LXC: DB-Container starten, Dump einspielen:
docker exec -i <DB_CONTAINER> mysql -u <DB_USER> -p<DB_PW> nextcloud < nextcloud-db.sql
# Config anpassen (DB-Host, Datenpfad), maintenance:mode --off, dann testen.
```

**Immich (nach Nextcloud-Vorbereitung, gleiche Phase):**

```bash
# LXC mit mehr Ressourcen (ML braucht CPU): 4 vCPU, 4-8GB RAM
# Files -> bulk/immich, DB/Thumbs -> fast (NVMe)
# Docker-Compose aus offiziellem Immich-Repo, .env mit Pfaden auf die Datasets.
```

### 2.6 Reolink-Aufnahmen auf Netzwerk-Target

```bash
# SMB-Share bereitstellen (Samba auf Proxmox-Host oder eigener kleiner LXC):
zfs create bulk/cameras
apt install -y samba
# /etc/samba/smb.conf Eintrag:
cat >> /etc/samba/smb.conf <<'EOF'
[cameras]
   path = /bulk/cameras
   valid users = <CAM_USER>
   read only = no
EOF
smbpasswd -a <CAM_USER>
systemctl restart smbd

# Reolink-Kamera/Web-UI: Aufnahmen -> FTP/SMB-Upload auf \\<SRV_IP>\cameras
# In Reolink-App (bzw. Home Assistant Reolink-Integration) pruefen, dass Clips ankommen.
```

### 2.7 T630-Backups anbinden

```bash
# Auf Proxmox-Hauptserver: NFS-Server oder simpler SSH-Zielbereich:
mkdir -p /bulk/vzdump/t630
# Auf dem T630 (Proxmox): Backup-Job einrichten:
#   /etc/pve/jobs.cfg oder GUI: Datacenter -> Backup -> Add
#   Storage: NFS-Mount auf <SRV_IP>:/bulk/vzdump/t630 (oder SSH/SFTP-Ziel)
# Test-Backup eines LXC auf dem T630:
vzdump 100 --storage <NFS_STORAGE> --mode snapshot
```

### 2.8 Regelmäßige Proxmox-Backups (Hauptserver)

```bash
# GUI: Datacenter -> Backup -> Add: 
#   Storage: bulk/vzdump, Schedule: So 03:00, Mode: snapshot,Retention: 4 Wochen
# Alternativ CLI-Test eines LXCs:
vzdump 101 --storage <BULK_STORAGE> --mode snapshot --compress zstd
```

### 2.9a Beobachtungszeitraum vor Freigabe der Alt-Platten (14 Tage)

Mindestens **14 Tage** nach dem Cutover beobachten, bevor die alten Unraid-Platten
freigegeben werden (siehe 3.4):

```bash
zpool status                 # beide Pools ONLINE, keine Fehler
zpool list -o health         # Scrub-Ergebnisse kontrollieren
smartctl -H /dev/<POOL_HDD>  # Plattenzustand
grep -i error /var/log/restic.log | tail   # Hetzner-Backup fehlerfrei?
# Alle externen Dienste erreichbar? (Handy-Check / Uptime-Kuma)
```

### 2.10 Scanner-Durchreichung Brother ADS-1300 (USB → Paperless) (v1.4.1, angepasst v1.4.2)

**Phasen-Status (Ist-Zustand, v1.4.22):** Phase 2 de facto erledigt (Proxmox steht, Dienste als LXC auf `bulk`), formaler Abschlusstest Phase 2 noch offen; Phase 3 (`tank`-Mirror aus den Alt-Platten, 3.1/3.4) noch nicht begonnen — Alt-Platten werden spaeter eingehaengt. Nicht alle Phase-2.3-Datasets wurden angelegt (z. B. `bulk/paperless` fehlte) — werden bei Bedarf ad hoc nachcreated (siehe Umzug unten).

**Ist-Zustand (v1.4.2):** Paperless läuft bereits als **LXC auf Proxmox** (`<SRV_IP>`); Unraid ist abgeschaltet (Alt-Platten werden später in Phase 3.4 eingehängt). Der Scanner hängt an einem USB-Port des Proxmox-Hosts. Paperless-ngx scannt nicht selbst: Der Scanner wird in den Paperless-LXC **durchgereicht**, dort scannt `scanimage` (SANE + Brother-brscan4) und schreibt das PDF direkt in das **Consume-Verzeichnis** — Paperless importiert automatisch (Philosophie A).

> **Login-Hinweis (v1.4.14):** Zwei verschiedene Logins! (1) LXC-Konsole `pct console 102` = **Linux-System-Login des CT** (root + CT-Passwort; unbekannt/vergeben -> auf dem Host setzen: `pct set 102 --password <pw>` oder `pct exec 102 -- passwd`). (2) Paperless-WebUI (`http://<CT_IP>:8000`) = **Paperless-Admin** (Username oder E-Mail + Passwort; vergessen -> im CT: `pct exec 102 -- python3 /usr/src/paperless/src/manage.py changepassword <user>`, bei Docker im LXC: `pct exec 102 -- docker exec -it <paperless-ctr> python3 manage.py changepassword <user>`). Arbeiten am CT gehen ganz ohne Konsolen-Login vom Host per `pct exec 102 -- …`.

**Port-Wechsel (Kernproblem):** `/dev/bus/usb/<bus>/<dev>` ändert sich bei jedem Umstecken/Reboot. Abhilfe: **stabile udev-Adresse** `/dev/brother-ads1300` (Match auf VID:PID 04f9:0706). Nach einem Port-Wechsel nur `pct reboot 102` — sonst keine Konfig-Änderung nötig.

> **Hinweis (v1.4.5):** Auf dem Proxmox-Host wird als **root** gearbeitet — dort ist `sudo` NICHT installiert. Host-Befehle in diesem Abschnitt daher ohne `sudo` ausführen (bereits angepasst). Im LXC wird weiter mit `pct exec 102 -- …` gearbeitet.

#### Schritt 1 — Scanner am Proxmox-Host identifizieren

```bash
lsusb | grep -i brother                          # -> erfasst am Host: 04f9:0706 = Brother ADS-1300 (VID 04f9, PID 0706)
lsusb -v -d 04f9:0706 2>/dev/null | grep -i serial   # iSerial notieren — OPTIONAL (nur bei mehreren Brother-USB-Geraeten noetig)
```

#### Schritt 2 — stabile udev-Adresse auf dem Proxmox-Host anlegen

```bash
groupadd -f scanner                              # v1.4.6: Gruppe existiert auf pve sonst nicht -> Regel wuerde ins Leere laufen
tee /etc/udev/rules.d/99-brother-ads1300.rules <<'EOF'
# bei mehreren Brother-USB-Geraeten zusaetzlich ergaenzen: ATTRS{serial}=="<iSerial>"
# v1.4.8: MODE 0666 statt 0664 — im unprivilegierten LXC erscheint host-root als nobody:nogroup;
# bei 0664 kaeme beim Scan (O_RDWR) EACCES. Geraet haengt eh nur an CT 102 (cgroup+mount).
SUBSYSTEM=="usb", ATTRS{idVendor}=="04f9", ATTRS{idProduct}=="0706", MODE="0666", SYMLINK+="brother-ads1300", ENV{libsane_matched}="yes"
EOF
udevadm control --reload-rules
udevadm trigger --action=add                     # v1.4.6: explizit add-Events feuern (Default von trigger ist change)
ls -l /dev/brother-ads1300                       # Symlink vorhanden? -> port-unabhaengig
# falls weiterhin nicht da: Scanner kurz ab-/wieder anstecken (add-Event), sonst Diagnose:
#   udevadm test "$(udevadm info -q path -n /dev/bus/usb/002/004)" 2>&1 | grep -Ei 'brother|0706|symlink|99-brother|error'
```

#### Schritt 3 — Paperless-LXC ermitteln

```bash
pct list                                         # Paperless-LXC = CTID 102 (eingetragen v1.4.4)
grep -E '^hostname' /etc/pve/lxc/102.conf
```

#### Schritt 4 — USB-Passthrough im CT konfigurieren (Host)

```bash
tee -a /etc/pve/lxc/102.conf <<'EOF'
lxc.cgroup2.devices.allow: c 189:* rwm
lxc.mount.entry: /dev/bus/usb dev/bus/usb none bind,create=dir,optional
lxc.mount.entry: /dev/brother-ads1300 dev/brother-ads1300 none bind,create=file,optional
EOF
# v1.4.13: WICHTIG — libusb enumeriert /dev/bus/usb als Verzeichnis; ein einzelner Device-Mount reicht NICHT ("No scanners identified")
pct reboot 102
pct exec 102 -- ls -l /dev/brother-ads1300    # Kontrolle: Symlink im CT sichtbar
# verifiziert (v1.4.8): im CT 102 als "crw-rw-r-- 1 nobody nogroup 189, 131" sichtbar
# (189,131 = usbfs bus 002 dev 004); danach udev-Regel auf MODE=0666 aendern + trigger + pct reboot 102
# Fallback, falls der Symlink-Mount im unprivileged CT nicht greift: gesamte usbfs durchreichen
#   lxc.mount.entry: /dev/bus/usb dev/bus/usb none bind,create=dir,optional
#   (dann ist auch nach einem Replug KEIN CT-Restart nötig; etwas weniger restriktiv)
```

#### Schritt 5 — SANE + Brother-Treiber IM LXC installieren

```bash
# v1.4.10: Skript per pct push statt verschachtelter Quotes (pct exec bash -c '...' haengt beim Pasten gern in offener Quote)
cat > /tmp/install-sane.sh <<'EOS'
#!/bin/bash
apt-get update && apt-get install -y sane-utils libsane1 wget ca-certificates   # v1.4.11: trixie heisst es libsane1 (nicht libsane/libsane-extras) — sonst installiert apt gar nichts und /etc/sane.d fehlt
wget -q -O /tmp/brscan4.deb https://download.brother.com/welcome/dlf105200/brscan4-0.4.11-1.amd64.deb   # brscan4 0.4.11-1, verifiziert v1.4.9
dpkg -i --force-all /tmp/brscan4.deb
ln -sf /usr/lib64/sane/libsane-brother*.so* /usr/lib/x86_64-linux-gnu/sane/ 2>/dev/null || true
dpkg-reconfigure -f noninteractive brscan4 2>/dev/null || true   # v1.4.11: dll.conf nachziehen, falls postinst wegen fehlendem /etc/sane.d durchlief
grep -q '^brother4' /etc/sane.d/dll.conf 2>/dev/null || echo brother4 >> /etc/sane.d/dll.conf   # v1.4.12: keine doppelten Quotes (gehen beim Pasten verloren)
# v1.4.13: KEIN brsaneconfig4 fuer USB noetig (das ist nur fuer Netzwerk: ip=/nodename=); brother4 erkennt USB automatisch per VID:PID 04f9:0706
scanimage -L   # erwartet: device `brother4:bus2;dev2' is a Brother ADS-1300 USB scanner
# verifiziert (v1.4.15): nach Replug/Reboot wechselte dev 004 -> 007, Symlink + usbfs-Mount transparent; dll.conf:104 brother4; Backend libsane-brother4.so.1.0.7 ok
scanimage -L                                       # -> device `brother4:...` is a Brother ADS-1300
EOS
pct push 102 /tmp/install-sane.sh /tmp/install-sane.sh
pct exec 102 -- bash /tmp/install-sane.sh
# falls scanimage -L leer (Diagnose):
#   pct exec 102 -- ls /dev/bus/usb/002/                    (usbfs im CT gemountet?)
#   pct exec 102 -- sane-find-scanner | grep -i brother      (libusb sieht Geraet: vendor=0x04f9 product=0x0706)
#   pct exec 102 -- grep -n brother4 /etc/sane.d/dll.conf     (Backend geladen?)
#   pct exec 102 -- ls /usr/lib/x86_64-linux-gnu/sane/ | grep -i brother
#   pct exec 102 -- SANE_DEBUG_DLL=20 scanimage -L 2>&1 | tail -20
```

#### Schritt 6 — Scan-Skript im LXC, Ziel = Consume-Verzeichnis

```bash
# v1.4.16 Klarstellung (Historie geprüft): consume gehoert PAPERLESS, nicht Nextcloud!
#   - Unraid-Aera: /mnt/user/appdata/paperless/consume (Paperless-Appdata)
#   - Proxmox-LXC 102: /usr/src/paperless/consume (Container-Pfad des Paperless-Data-Volumes auf bulk/tank-paperless)
#   - Nextcloud hat nur LESEND tank/documents via External Storage (Beschluss A/B); Scan-Ablage in den
#     Consume-Bereich geht ueber diese External-Storage-Anbindung — der Ordner selbst bleibt Paperless'
# v1.4.19 ACHTUNG Migrations-Ueberbleibsel: consume (und ggf. data/media) duerfen NICHT auf /mnt/documents/old-appdata zeigen!
#   Nach dem Unraid->Proxmox-Umzug lag die alte Appdata dort; korrekt ist das Paperless-Dataset (tank/paperless bzw. bulk/paperless).
#   Pruefen: alle Mounts + CT-Mounts + Compose:
#     pct exec 102 -- docker inspect paperless-webserver-1 --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}'
#     pct config 102 | grep -E '^mp'          # wo haengt tank/paperless im LXC?
#     pct exec 102 -- ls -la /mnt/documents/old-appdata/
#   Umzug (verifiziert an CT 102, v1.4.20):
#     # Host: Paperless-Dataset sicherstellen und dem LXC als mp1 geben (greift erst nach CT-Reboot):
#     zfs list | grep -E 'bulk/(paperless|documents)'        # bulk/paperless muss existieren — sonst pct set: 'directory does not exist'
#     zfs create -o compression=lz4 -o atime=off bulk/paperless   # v1.4.21: erst Dataset anlegen, falls nicht vorhanden (Phase 2.3)
#     pct set 102 --mp1 /bulk/paperless,mp=/mnt/paperless
#     pct reboot 102
#     # im LXC: Compose stoppen, Daten umziehen, Compose korrigieren, neu starten:
#     pct exec 102 -- docker compose -f /opt/paperless/docker-compose.yml down
#     # v1.4.24: rsync im LXC scheitert (unpriv. CT: /mnt/paperless = nobody:nogroup, "Permission denied")
#     # -> besser auf dem HOST rsyncen (Host-Pfade!); rsync auf pve ist vorhanden:
#     rsync -aHAX /bulk/documents/old-appdata/ /bulk/paperless/
#     ls -la /bulk/paperless/
#     pct exec 102 -- ls -la /mnt/paperless/    # Kontrolle im CT: consume/data/export da, Owner 1000:1000
#     pct exec 102 -- sed -i 's#/mnt/documents/old-appdata#/mnt/paperless#g' /opt/paperless/docker-compose.yml
#     pct exec 102 -- grep -n 'mnt/' /opt/paperless/docker-compose.yml      # Kontrolle: media bleibt /mnt/documents/media (korrekt, Beschluss A!)
#     pct exec 102 -- docker compose -f /opt/paperless/docker-compose.yml up -d
#     # v1.4.27 verifiziert nach up -d: /mnt/paperless/{consume,data,export} -> /usr/src/paperless/... ; /mnt/documents/media -> .../media (bleibt, Beschluss A)
#     pct exec 102 -- docker inspect paperless-webserver-1 --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}'
#     # erst nach erfolgreichem Test (WebUI ok, Dokumente sichtbar, Scan landet im Consume):
#     mv /bulk/documents/old-appdata /bulk/documents/old-appdata.bak-$(date +%F)   # v1.4.28: auf dem HOST (im unpriv. LXC: Permission denied)
#   Danach scan.sh: OUT=/mnt/paperless/consume
# v1.4.17: Consume-Pfad ERMITTELN, nicht raten! /usr/src/paperless/consume existiert im LXC nicht,
# wenn Paperless als Docker-Container IM LXC laeuft (dann liegt consume auf LXC-Ebene, z. B. /opt/paperless/consume):
pct exec 102 -- docker ps                                        # v1.4.18: paperless-webserver-1 (+ broker/tika/gotenberg)
pct exec 102 -- docker inspect paperless-webserver-1 --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}' | grep -i consume   # v1.4.27: Name paperless-webserver-1 (aus docker ps)
# Fallback: pct exec 102 -- find / -maxdepth 4 -type d -name consume 2>/dev/null
# ODER paperless laeuft direkt im LXC (kein docker): dann pct exec 102 -- ls -ld /usr/src/paperless/consume
# Scan-Skript anlegen:
pct exec 102 -- bash -c 'cat > /usr/local/bin/scan.sh <<'EOS'   # v1.4.15: heredoc-Delimiter single-quoted
#!/bin/bash
DEV=$(scanimage -L 2>/dev/null | grep -o 'brother4:[a-z0-9;]*' | head -1)   # v1.4.15: single quotes only (Paste-sicher)
OUT=/mnt/paperless/consume   # v1.4.20: nach Umzug auf bulk/paperless (siehe Warnung oben); vorher: ermittelter Mount-Source
scanimage -d "$DEV" --format=pdf --mode Color --resolution 300 -o "$OUT/scan_$(date +%F_%H%M%S).pdf" && echo "OK: $OUT/scan_$(date +%F_%H%M%S).pdf"
EOS
chmod +x /usr/local/bin/scan.sh'
# Test-Scan:
pct exec 102 -- /usr/local/bin/scan.sh
# v1.4.29 Troubleshooting: orange LED blinkt am ADS-1300 = Fehlerzustand (Stau / Deckel offen / ADF leer)
#   -> scanimage haengt dann, kein PDF. Beheben (Stau entfernen, Deckel schliessen, Blatt einlegen),
#   LED muss blau durchgehend leuchten. Diagnose: pct exec 102 -- scanimage -L   und  dmesg | tail -20 (Host)
# v1.4.30: LED gruen dauerhaft = bereit (ADS-1300); orange blinkend NUR bei Scan-Taste = brscan-skey fehlt (kosmetisch, CLI-Scan nutzen)
#   scanimage haengt nach abgebrochenem Scan -> Geraet power-cyclen (USB kurz abziehen/wieder stecken; wg. usbfs-Mount KEIN pct reboot noetig)
#   dann mit timeout + Workaround testen:
#     pct exec 102 -- bash -c 'DEV=$(scanimage -L 2>/dev/null | grep -o "brother4:[a-z0-9;]*" | head -1); timeout 90 env SANE_USB_WORKAROUND=1 scanimage -d "$DEV" --format=pdf -o /mnt/paperless/consume/scan_$(date +%F_%H%M%S).pdf; echo rc=$?'
#   Host bei USB-Fehlern: dmesg | tail -20
# v1.4.31 STROM: ADS-1300 ist USB-C bus-powered; Scannen braucht ~9W DC, Brother verlangt Port mit >=15W (5V/3A).
#   USB-A (max 4,5W) oder nicht-PD-USB-C (7,5W) reichen NICHT -> Symptom: enumeriert, scanimage haengt beim Scan-Start.
#   Diagnose Host: lsusb -v -d 04f9:0706 | grep -E "bMaxPower|bcdUSB"   (bMaxPower: USB3-Einheit 8mA -> 375=3A/15W)
#                   lsusb -t                                            (an welchem Root-Hub/Port haengt er?)
#                   dmesg | grep -i over-current                         (Ueberstrom-Events?)
#                   dmidecode -t baseboard | grep -E "Manufacturer|Product"   (Mainboard; im Inventar 0.0a-1 nachtragen!)
#   Fix: AC-Adapter (Brother PAAD004 USB-C PD 30W) ODER PD-faehigen USB-C-Port (>=15W, meist Rueckseite des Boards) ODER powered USB-Hub mit PD.
# v1.4.33: Stromversorgung ADS-1300 geklaert (Anschluesse, PD) -> siehe Blockquote-Hinweis nach dem Abschlusstest 2.10:
#   EMPFOHLEN: Brother LK-1001CEU (SA-AD-001 am DC-Eingang + C-A-Datenkabel an beliebigen USB-A, port-unabhaengig).
# v1.4.34: orange Fehler-LED (Ausrufezeichen) bei USB-C am Server = "USB-Strom unzureichend" -> Netzteil dauerhaft am DC-Flachstecker, USB-C nur Daten!
# v1.4.35: PSU am DC-Jack, C-C an Server -> weiterhin rc=124 (dmesg: SuperSpeed usb 2-2). Naechstes: C-A-Kabel an USB-A (moeglichst USB2.0) + PSU am DC, Power-Cycle, SANE_USB_WORKAROUND=1.
# v1.4.36: PID-Wechsel 0706<->0709 (USB-Stick im Host-Port = Mass-Storage-Modus!) + error -71 an usb 2-2 -> C-A-Kabel an USB-2.0-A-Port, gutes Datenkabel, KEIN Stick, PSU am DC.
# v1.4.37: USB-2.0-Port usb 1-4 sauber (kein -71), brother4:bus1;dev4 erkannt, Scan aber rc=124 -> pkill scanimage, Power-Cycle (DC+USB), Vorlage im ADF, LED gruen, Minimal-PNM-Scan zuerst.
# v1.4.38: auch PNM-Minimal-Scan rc=124; Scan-Taste 1 -> orange LED. -> pkill scanimage, PSU-Label (5V/3A), bMaxPower, Power-Cycle DC+USB, Vorlage im ADF, dmesg -w waehrend Scan (Reset/over-current?).
# v1.4.39 ROOT CAUSE: Netzteil nur 5V/1A=5W (Scan braucht ~9W, Spec 5V/3A=15W) -> Scan haengt. Fix: SA-AD-001 (LK-1001CEU, 5V/3A) am DC-Jack ODER PD-Hub mit 5V/3A-Downstream.
# v1.4.40 WARNUNG: DC-Eingang NUR 5V! 19V-Netzteil NICHT anschliessen — zerstoert das Geraet sofort. Nur 5V/3A (SA-AD-001) bzw. PD-Hub.
pct exec 102 -- ls -lt /mnt/paperless/consume | head   # v1.4.20; PDF da? -> Paperless importiert (WebUI checken)
```

#### Schritt 7 — optional: Scan-Taste am Gerät (brscan-skey) oder manueller Trigger

```bash
# v1.4.41: brscan-skey im CT 102 — Scan-Taste 1 am ADS-1300 fuehrt dann scan.sh aus
# 1) deb installieren (URL-Muster wie brscan4; Fallback = pub/packages):
cat > /tmp/install-skey.sh <<'EOS'
#!/bin/bash
wget -q -O /tmp/brscan-skey.deb https://download.brother.com/welcome/dlf006652/brscan-skey-0.3.1-2.amd64.deb \
 || wget -q -O /tmp/brscan-skey.deb https://download.brother.com/pub/com/linux/linux/packages/brscan-skey-0.2.4-1.amd64.deb
dpkg -i --force-all /tmp/brscan-skey.deb
EOS
pct push 102 /tmp/install-skey.sh /tmp/install-skey.sh
pct exec 102 -- bash /tmp/install-skey.sh
# 2) Taste auf unser scan.sh umbiegen (scantofile-Skript sichern + ersetzen):
cat > /tmp/scantofile.sh <<'EOS'
#!/bin/sh
exec /usr/local/bin/scan.sh
EOS
pct push 102 /tmp/scantofile.sh /tmp/scantofile.sh
pct exec 102 -- bash -c 'cp -a /opt/brother/scanner/brscan-skey/script/scantofile.sh /opt/brother/scanner/brscan-skey/script/scantofile.sh.bak 2>/dev/null; cp /tmp/scantofile.sh /opt/brother/scanner/brscan-skey/script/scantofile.sh; chmod +x /opt/brother/scanner/brscan-skey/script/scantofile.sh'
#    falls Taste 1 nicht FILE triggert: /opt/brother/scanner/brscan-skey/brscan-skey-net-0.2.0-1.cfg anpassen (IMAGE=/OCR=/EMAIL=/FILE=)
# 3) Daemon als systemd-Service (Autostart nach CT-Neustart):
cat > /tmp/brscan-skey.service <<'EOS'
[Unit]
Description=Brother brscan-skey (Scan-Taste ADS-1300)
After=network.target
[Service]
Type=forking
ExecStart=/opt/brother/scanner/brscan-skey/brscan-skey
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOS
pct push 102 /tmp/brscan-skey.service /etc/systemd/system/brscan-skey.service
pct exec 102 -- systemctl daemon-reload
pct exec 102 -- systemctl enable --now brscan-skey.service
pct exec 102 -- systemctl status brscan-skey.service --no-pager
pct exec 102 -- brscan-skey -l          # Geraet registriert?
# Test: Vorlage in ADF legen, Taste 1 am Geraet druecken -> PDF landet in /mnt/paperless/consume
# v1.4.42 Status: installiert via Fallback-URL (brscan-skey-0.2.4-1), Service aktiv+enabled.
#   Kontrolle: pct exec 102 -- brscan-skey -l   |   pct exec 102 -- systemctl show brscan-skey.service -p NRestarts
#   (bei Restart-Loop: Type=forking in der Unit setzen — 0.2.4 daemonisiert evtl.)
# v1.4.43: NRestarts=5 gemessen -> Unit oben bereits Type=forking + Restart=on-failure (0.2.4 daemonisiert!)
#   danach: pct exec 102 -- systemctl show brscan-skey.service -p ActiveState -p NRestarts   (NRestarts bleibt stehen)
#   und:   pct exec 102 -- brscan-skey -l                                                 (bei USB leer = normal! "USB Not registered"-Quirk — Taste funktioniert trotzdem)
# v1.4.44 verifiziert: NRestarts=0, ActiveState=active, Daemon laeuft (brscan-skey-0.2.4-0)
#   Tasten-Test erst mit 5V/3A-Netzteil (5W-PSU: Tastenscan haengt wie CLI-Scan!)
# manuell/Cron weiter moeglich: pct exec 102 -- /usr/local/bin/scan.sh
```

#### Schritt 8 — Verhalten bei Port-Wechsel / Replug

- Symlink `/dev/brother-ads1300` bleibt stabil (Match auf VID/PID/Serial, nicht auf Port)
- nach Umstecken: `pct reboot 102` (mount löst die neue bus/dev-Nummer beim Start auf)
- Kontrolle: `pct exec 102 -- scanimage -L`

#### ✔ Abschlusstest Scanner (2.10)

- [ ] Host: `ls -l /dev/brother-ads1300` vorhanden; CT: `pct exec 102 -- ls -l /dev/brother-ads1300` sichtbar
- [ ] `pct exec 102 -- scanimage -L` zeigt `brother4:... ADS-1300`
- [ ] Test-Scan landet im Consume und wird von Paperless importiert (WebUI)
- [ ] Scan-Taste 1 am Gerät startet Scan (brscan-skey, Schritt 7)
- [ ] Nach Port-Wechsel + `pct reboot 102` funktioniert der Scan ohne Konfig-Änderung
- [ ] `/etc/pve/lxc/102.conf` ist im vzdump/CT-Backup enthalten

> **Historisch (v1.4.1, nur falls Unraid temporär doch wieder laufen sollte):** Docker-Sidecar auf Unraid mit `devices: [/dev/brother-ads1300:/dev/brother-ads1300]`, gleicher udev-Symlink auf dem Unraid-Host, Scan schreibt in `/mnt/user/appdata/paperless/consume`, nach Replug `docker restart scanner`.
>
> **v1.4.33 – Stromversorgung ADS-1300 (Anschlüsse geklärt, Brother-Spec):**
> - Der ADS-1300 hat genau **2 USB-Buchsen + 1 DC-Stromanschluss (Hohlstecker)** für das optionale Netzteil SA-AD-001.
> - **USB-C (3.2 Gen1)** = einzige **Geräte-Buchse**: Daten zum PC + Bus-Power **5 V/3 A (15 W)**; der PC-Port muss ≥15 W liefern (Brother-Vorgabe).
> - **USB-A (2.0 Host, hinten)** = nur **Host-Ausgang für USB-Stick** (Scan-to-USB, bis 128 GB) — **kein Stromeingang** (Rückspeisung in den Host-Controller verboten, Schadensrisiko) und keine Daten zum PC (Host-zu-Host geht nicht).
> - Darum ist **Daten/Strom über zwei Kabel aufteilen nicht möglich**: am B550M-ITX/ac hat **kein** Port PD (USB-A max 5 V/0,9 A = 4,5 W, Rear-USB-C daten-only ohne PD); in die eine USB-C-Buchse des Scanners passen nicht zwei Stecker; Brother-Spec: „USB-Typ-A-zu-USB-Typ-C-Kabel unterstützen keine USB-Stromversorgung“.
> - **Empfehlung (port-unabhängig, offiziell für PCs ohne 15-W-USB-C):** Brother Legacy-Kit **LK-1001CEU** — Netzteil **SA-AD-001 (5 V/3 A)** in den DC-Anschluss des Scanners (Steckdose), **USB-C→USB-A-Kabel** als Datenleitung an einen beliebigen USB-A-Port des Servers. Der udev-Symlink matcht auf VID:PID → Port-Wechsel am Server egal.
> - Alternativen: powered USB-Hub mit PD-Eingang (Scanner per C-C am Hub, Hub per A/C am Server, PD-Netzteil am Hub) oder PCIe-USB-C-Karte mit PD im Server (ein C-C-Kabel mit ≥15 W).
> - **PAAD004** (USB-C PD 30 W) belegt die einzige Datenbuchse → nur für Scan-to-USB-Stick **ohne** PC bzw. die WLAN-Modelle ADS-1350W/1800W; **nicht** für Direktscan in Paperless.
>
> **v1.4.34 – LED-Deutung + korrekte Verkabelung (Brother-Handbuch „Fehler- und Wartungs-LEDs"):**
> - **Orange LED an der Fehleranzeige (Ausrufezeichen)** bei USB-C-Anschluss am Server = Gerätestatus **„USB-Strom unzureichend"** — der Server-Port liefert <15 W (Brother: USB-C-Port mit ≥15 W ODER AC-Adapter nötig).
> - Deshalb: Netzteil (**SA-AD-001**, Flachstecker) dauerhaft in den **DC-Anschluss hinten am Gerät — nicht in die USB-C-Buchse**; das USB-C-Kabel zum Server dient dann nur der Datenübertragung. Beides gleichzeitig ist vorgesehen (genau das LK-1001C-Design).
> - **Scan-to-USB-Stick mit Netzteil bestanden** (v1.4.34): Gerät und Stromversorgung sind OK — beim Wechsel auf USB-C→Server fehlte nur die dauerhafte Stromversorgung.
> - Falls das vorhandene Netzteil nur einen USB-C-Ausgang hat (z. B. Powerbank/Ladegerät): **LK-1001CEU** bestellen (SA-AD-001 mit Flachstecker, ~25–30 €) ODER powered PD-Hub zwischen Scanner und Server ODER USB-C-PD-Splitter (inoffiziell).
> - LED grün/blau dauerhaft = bereit. Danach Scan-Test: `pct exec 102 -- scanimage -L` → `brother4:...`, dann scan.sh — erwartet rc=0 und PDF in `/mnt/paperless/consume`.
>
> **v1.4.35 – Zwischenstand (PSU am DC-Jack, Scan hängt trotzdem rc=124):**
> - Netzteil hängt an der **Power-Buchse (DC)**, nicht an USB-C — Scan mit C-C-Kabel am Server hängt trotzdem (rc=124), `scanimage -L` erkennt das Gerät aber (`brother4:bus2;dev2`).
> - dmesg: Scanner enumeriert als **„new SuperSpeed USB device … usb 2-2"** → hängt an einem **USB-3-Port**. brscan4/SANE kann an USB-3-Links hängen; außerdem meldet das Gerät bei C-C an schwachbrüstigem Port „USB-Strom unzureichend" (orange Fehler-LED), auch mit DC-Netzteil.
> - **Nächster Schritt (exakt die LK-1001C-Verkabelung):** **C→A-Kabel in einen USB-A-Port** (möglichst USB 2.0 / schwarzer Port, nicht blau), PSU bleibt am DC-Jack. Danach Gerät **power-cyclen** (USB-Kabel abziehen, 5 s warten, wieder stecken — dank usbfs-Mount kein CT-Neustart nötig; `pct reboot 102` schadet nicht).
> - Scan-Test: `timeout 90 env SANE_USB_WORKAROUND=1 scanimage -d "$DEV" --format=pdf --mode Color --resolution 300 -o /mnt/paperless/consume/scan_…pdf` → erwartet rc=0. LED beobachten: grün = bereit; orange am Ausrufezeichen = weiterhin Strom/Link-Problem.
> - Host-Diagnose: `lsusb -t` (Port/Speed), `lsusb -v -d 04f9:0706 | grep -E 'bMaxPower|bcdUSB'`, `dmesg | grep -iE 'over-current|usb 2-2'`. **Paste-Hinweis:** grep-Muster in **einfachen Quotes** (`grep -o 'brother4:[a-z0-9;]*'`) — bei doppelten Quotes landen Backslashes im Befehl.
>
> **v1.4.36 – dmesg-Analyse (Replug-Historie usb 2-2):**
> - Der ADS-1300 meldet sich mit **zwei PIDs**: `0706` = Scanner-Modus, `0709` (bcdDevice 4.04) = **USB-Mass-Storage-Modus** — 0709 erscheint, **solange ein USB-Stick im Host-Port (USB-A) des Scanners steckt** (Scan-to-USB). → Stick bei Server-Betrieb **immer entfernen**, sonst ist das Gerät kein Scanner mehr (udev-Regel und SANE matchen nur 0706).
> - Jeder Replug an **usb 2-2** (10G-Gen2-Port / rear USB-C) zeigt `Device not responding to setup address` und `device not accepting address …, error -71` (EPROTO) — die Enumerierung an diesem Port ist **instabil** (Kabel/Port-Signal; Verdacht: charge-only C-C-Kabel ohne saubere Datenleitungen).
> - **Nächster Schritt:** C→A-Kabel in einen **schwarzen USB-2.0-A-Port** (`lsusb -t`: Bus mit **480M**, nicht 10000M), kurzes gutes **Datenkabel** (kein reines Ladekabel), PSU bleibt an der DC-Buchse, **kein Stick** im Scanner.
> - Kontrolle nach dem Stecken: `lsusb | grep -i brother` → muss `04f9:0706` zeigen und **ohne error -71** enumerieren; `ls -l /dev/brother-ads1300` (udev-Symlink); `pct exec 102 -- scanimage -L` → `brother4:…`; dann Scan-Test `timeout 90 env SANE_USB_WORKAROUND=1 scanimage -d "$DEV" --format=pdf …` → erwartet **rc=0** und PDF in `/mnt/paperless/consume`.
>
> **v1.4.37 – USB-2.0-Port sauber, Scan hängt trotzdem (rc=124):**
> - An **usb 1-4 (Bus 001, 480M, high-speed)** enumeriert der Scanner **ohne error -71** als `04f9:0706`; Symlink `/dev/brother-ads1300 -> bus/usb/001/005` vorhanden; `scanimage -L` → `brother4:bus1;dev4`. → Port 2-2 (rear USB-C/Gen2) war mitursächlich für die -71-Fehler; **USB-2.0-A-Port + C-A-Kabel + PSU am DC ist die richtige Verkabelung** (port-unabhängig dank VID:PID-Symlink).
> - Scan hängt aber weiterhin (rc=124) → Verdacht: **hängende scanimage-Prozesse** aus früheren Timeouts (halten das Device), und/oder Gerät im Fehlerzustand (LED orange = ADF leer / Deckel offen / Stau — **Vorlage einlegen!**), und/oder Gerät braucht nach den PID-Wechseln ein komplettes Power-Cycle.
> - Vorgehen: 1) `pct exec 102 -- pkill -9 scanimage` 2) USB-Kabel **und** DC-Netzteil abziehen, 10 s warten, DC zuerst anschließen, LED **grün** abwarten, dann USB-A-Kabel 3) Vorlage in ADF legen 4) Minimal-Scan zuerst: `timeout 60 scanimage -d "$DEV" --format=pnm -o /tmp/t.pnm` 5) bei Hang: `dmesg -w` auf dem Host live beobachten 6) erst dann voller PDF-Scan nach `/mnt/paperless/consume`.
>
> **v1.4.38 – Minimal-Scan hängt auch (rc=124), Scan-Taste → orange LED:**
> - Auch `scanimage --format=pnm` (ohne PDF/Color/300 dpi) hängt → **nicht** Datenvolumen/Format; der Scan startet/kommuniziert gar nicht.
> - Scan-Taste 1 am Gerät → orange LED = Scan-to-PC-Versuch schlägt fehl (brscan-skey nicht installiert) — kosmetisch, zeigt aber: auch geräteseitig hängt der Scan zum PC.
> - Verdacht: Gerät bricht während des Scans zusammen (USB-Reset/over-current) ODER PSU zu schwach fürs Scannen ODER noch hängende scanimage-Prozesse halten das Device.
> - Nächste Diagnose: 1) `pct exec 102 -- pkill -9 scanimage` 2) PSU-Label lesen (sollte **5 V/3 A** wie SA-AD-001 sein) + Host: `lsusb -v -d 04f9:0706 | grep -E 'bMaxPower|bcdUSB'` (was fordert das Gerät an?) 3) komplettes Power-Cycle (USB **und** DC ab, 10 s, DC zuerst, LED grün, dann USB), **Vorlage in ADF** 4) Scan starten und parallel `dmesg -w` auf dem Host: fliegt das Gerät mitten im Scan raus (disconnect/reset/over-current)? 5) Minimal-Scan ohne `SANE_USB_WORKAROUND`, ggf. `--mode Lineart --resolution 75` 6) optional brscan-skey installieren und Taste 1 testen (anderer Pfad Gerät→PC).
>
> **v1.4.39 – Root Cause: Netzteil zu schwach (5 V/1 A = 5 W):**
> - Das vorhandene Netzteil liefert nur **5 W**. ADS-1300 laut Spec: **DC 5 V/3 A (15 W)**; realer Verbrauch: Ready ~4 W, **Scannen ~9 W**.
> - 5 W reichen für Ready/Enumerierung (deshalb `lsusb`, udev-Symlink, `scanimage -L` ok) — aber **nicht fürs Scannen** → Scan startet und bricht ein, `scanimage` hängt (rc=124), Fehler-LED. USB-2.0-VBUS liefert zusätzlich max. 2,5 W (500 mA) — zusammen immer noch < 9 W.
> - **Fix:** Netzteil mit **5 V/3 A (15 W)** an die DC-Buchse — offiziell **SA-AD-001 aus dem LK-1001CEU** (~25–30 €) — ODER **USB-C-PD-Hub** (PD-Netzteil ≥30 W am Hub-Eingang, Scanner per C-C am Hub, Hub per A/C am Server; Hub muss am Downstream-Port 5 V/3 A liefern) — ODER jedes 5 V/3 A-Netzteil mit passendem Hohlstecker (Polarität/Stecker des SA-AD-001 beachten!).
> - Danach: komplettes Power-Cycle (USB+DC ab, 10 s, DC zuerst, LED **grün**, dann USB), Vorlage im ADF, Scan-Test mit `dmesg -w` parallel → erwartet **rc=0**, PDF in `/mnt/paperless/consume`, WebUI 195 → 196.
> - ⚠️ **Nur 5 V an die DC-Buchse!** Ein 19-V-Netzteil (z. B. Laptop 19 V/2,19 A ≈ 42 W) **zerstört den Scanner sofort** (4-fache Überspannung). Brother-Handbuch: nur das offizielle SA-AD-001 bzw. ein exakt passendes **5 V/3 A**-Netzteil verwenden — „Verwendung nicht unterstützter Netzteile kann zu Schäden am Produkt führen".
>
> **v1.4.42 – brscan-skey installiert (Status):** Paket kam via Fallback-URL (`pub/com/linux/linux/packages/brscan-skey-0.2.4-1.amd64.deb`), `scantofile.sh` → `scan.sh`, systemd-Service `brscan-skey.service` **aktiv + enabled**. Kontrollen: `pct exec 102 -- brscan-skey -l` (Gerät gelistet?) und `systemctl show brscan-skey.service -p NRestarts` — bei Restart-Loop `Type=forking` setzen. **Tasten-Test erst nach 5 V/3 A-Netzteil** — mit dem 5-W-PSU hängt auch der Tastenscan (gleiche Stromversorgung wie CLI).

### ✔ Abschlusstest Phase 2

```bash
zfs list -t snapshot | head -20      # Snapshots werden automatisch erzeugt
vzdump <CTID> --storage <BULK_STORAGE> --mode snapshot  # manueller Test-Backup
pct restore 999 <BACKUP-DATEI> --storage fast   # Restore-Test in eine Test-CT (danach loeschen!)
```
- [ ] Vaultwarden, Paperless, Traccar, Immich, Nextcloud: alle laufen auf Proxmox, Login/Upload/Sync getestet
- [ ] Vaultwarden weiterhin VPN-only (curl-Test wiederholen)
- [ ] Reolink-Clips landen auf `bulk/cameras`
- [ ] vzdump-Restore in Test-CT erfolgreich
- [ ] **rsync-Verifikation des externen Backups leer (keine Differenzen), SHA-256-Stichproben identisch (2.1)**
- [ ] **Alte Unraid-Platten ausgebaut, beschriftet, antistatisch gelagert; Notfall-Rollback dokumentiert (2.1a)**
- [ ] T630-Backup-Job laeuft, Dateien liegen auf dem Hauptserver\n- [ ] Scanner ADS-1300 durchgereicht, Test-Scan landet im Paperless-Consume (siehe 2.10)
- [ ] Unraid stillgelegt (keine laufenden Dienste, Port-Forwards restlos entfernt)

---

## Phase 3 – Finalisierung

### 3.0 Proxmox Backup Server (PBS) — Container-Backups VOR 3.1 (v1.5.0)

**Ziel:** Nicht nur Datei-Daten (restic → Hetzner), sondern die **CTs/VMs als solche** sichern. PBS läuft als eigene VM (`200`, `<PBS_IP>`), Datastore lokal auf `fast-lxc`; der Datastore wird zusätzlich per **restic verschlüsselt** auf die Hetzner Box gespiegelt (eigenes Repo `restic-pbs`). PBS-Admin-UI (Port 8007) nur intern/VPN erreichbar (UDM-Regel wie andere Admin-UIs).

```bash
# 1) PBS-VM anlegen (GUI): ISO proxmox-backup-server-*.iso nach local laden; VM 200:
#    2 CPU, 4 GB RAM, Systemdisk 32G auf fast-lxc, ZWEITE Disk z. B. 300G auf fast-lxc (Datastore)
#    -> nach Installation Web-UI https://<PBS_IP>:8007
# 2) In der PBS-VM: Datastore-Disk formatieren + mounten:
#    lsblk; mkfs.ext4 -L pbs-data /dev/sdb
#    echo "/dev/disk/by-label/pbs-data /mnt/pbs ext4 defaults,nofail 0 2" >> /etc/fstab; mkdir -p /mnt/pbs; mount -a
#    GUI: Datastore "ct-backups" auf /mnt/pbs anlegen
# 3) PBS-User + API-Token: User backup@pve anlegen, Rolle DatastoreAdmin, API-Token "pve-push" anlegen
#    (Secret notieren!), Fingerprint holen:
openssl x509 -in /etc/proxmox-backup/proxy.pem -fingerprint -sha256 -noout
# 4) PVE an PBS anbinden (GUI: Datacenter -> Storage -> Add -> Proxmox Backup Server):
#    Server <PBS_IP>:8007, Datastore ct-backups, Username backup@pve, API-Token (Secret), Fingerprint
#    Kontrolle: pvesm status   -> pbs ONLINE
# 5) Backup-Jobs (GUI: Datacenter -> Backup -> Add): VMIDs 101-107, Storage pbs, Modus snapshot,
#    z. B. taeglich 04:00 Uhr (restic laeuft 03:00 — versetzt lassen)
#    Schnelltest einzelner CT: vzdump 105 --storage pbs --mode snapshot
# 6) PBS-Pflege (GUI Tasks): Verify woechentlich, Prune keep-daily 7 / weekly 4 / monthly 6
# 7) Datastore VERSCHLUESSELT nach Hetzner — restic IN der PBS-VM:
#    apt install -y restic
#    Hetzner-Konsole: Subpath /home/<HETZNER_SUBID>/restic-pbs im Sub-Account freigeben + SSH-Key
#    /etc/restic-env in der PBS-VM: RESTIC_REPOSITORY="sftp:hbx:restic-pbs" + RESTIC_PASSWORD=<gleiche Passphrase>
#    ssh-Alias hbx wie auf pve einrichten; restic init
#    Cron in PBS-VM: 0 5 * * * . /etc/restic-env && restic backup /mnt/pbs --tag pbs && restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
# 8) VOR 3.1: Vollbackup ALLER CTs auf PBS ziehen + Restore-Test:
#    vzdump 101 102 103 104 105 106 107 --storage pbs --mode snapshot
#    pct restore 999 <pbs-backup-file> --storage fast   # Test-CT, danach loeschen
# 9) Hinweis: nach 3.1 (bulk -> backup-Pool auf der Seagate) kann der Datastore dorthin umgezogen werden;
#    PBS-VM selbst bleibt auf fast-lxc (Config klein, landet zusaetzlich im restic-pbs)
```

### 3.1 tank-Mirror aus den freigegebenen Array-Platten + backup-Pool (Beschluss v1.2.0)

Zeitliche Abfolge STRIKT einhalten:
1. 14-Tage-Gate bestanden (2.9a), Daten verifiziert auf `bulk` + extern + Hetzner
2. Zwei alte Array-Platten freigeben -> `tank` als ZFS-Mirror anlegen
3. Daten von `bulk` nach `tank` migrieren und verifizieren (rsync + Scrub)
4. ERST DANACH `bulk` leeren und als dedizierten `backup`-Pool neu anlegen

```bash
# Vorher: Seriennummern der beiden Array-Platten erneut abgleichen!
ls -l /dev/disk/by-id/ | grep -E "<ARRAY_HDD1_ID>|<ARRAY_HDD2_ID>"

# tank-Mirror anlegen (Achtung: ueberschreibt die beiden alten Array-Platten!):
zpool create -o ashift=12 tank mirror /dev/disk/by-id/<ARRAY_HDD1_ID> /dev/disk/by-id/<ARRAY_HDD2_ID>
zfs set compression=lz4 tank
zfs set atime=off tank
zfs create tank/nextcloud tank/paperless tank/immich tank/documents tank/cameras
zpool status -v tank

# Datenmigration bulk -> tank (Dienste vorher stoppen!):
# Erst Dry-Run, dann Echtlauf, dann Verifikation:
rsync -aHAXn --info=progress2 --itemize-changes /bulk/nextcloud/ /tank/nextcloud/
rsync -aHAX --info=progress2 /bulk/nextcloud/ /tank/nextcloud/
rsync -aHAXcn --itemize-changes /bulk/nextcloud/ /tank/nextcloud/   # MUSS leer sein
# (analog fuer alle weiteren Datasets; danach Scrub:)
zpool scrub tank

# Erst wenn ALLES auf tank verifiziert liegt UND Dienste auf tank laufen:
zpool destroy bulk
zpool create -o ashift=12 backup /dev/disk/by-id/<TEMP_HDD_ID>
zfs set compression=lz4 backup
zfs set atime=off backup
zfs create backup/tank-repl
zfs create backup/fast-repl
zpool status -v backup
```

### 3.1a sanoid/syncoid – nächtliche ZFS-Replikation (Beschluss v1.2.0)

```bash
# Installation (Debian/Proxmox-Paketquellen):
apt install -y sanoid syncoid

# /etc/sanoid/sanoid.conf anlegen:
cat > /etc/sanoid/sanoid.conf <<'EOF'
[tank/nextcloud]
use_template = production

[tank/paperless]
use_template = production

[tank/immich]
use_template = production

[tank/documents]
use_template = production

[tank/cameras]
use_template = camera

[fast]
use_template = production

[template_production]
frequently = 0
hourly = 24
daily = 14
monthly = 6

[template_camera]
frequently = 0
hourly = 0
daily = 1
monthly = 0
EOF

# Snapshots sofort testen:
sanoid --take-snapshots
zfs list -t snapshot | head

# Replikation manuell testen (vor dem Cron):
syncoid --recursive tank backup/tank-repl
syncoid fast backup/fast-repl

# Nachtcron einrichten:
echo "15 2 * * * root /usr/sbin/sanoid --take-snapshots && /usr/sbin/syncoid --recursive tank backup/tank-repl && /usr/sbin/syncoid fast backup/fast-repl" \
  > /etc/cron.d/syncoid-nightly
chmod 644 /etc/cron.d/syncoid-nightly

# WICHTIG (Ransomware-Schutz): backup-Pool danach read-only setzen:
zfs set readonly=on backup/tank-repl
zfs set readonly=on backup/fast-repl
# syncoid hebt readonly beim Schreiben kurz auf; vor Manipulation schuetzt es trotzdem.

# Restore-Test aus dem Replikat (PFLICHT, nicht nur Status ablesen):
zfs send backup/tank-repl/nextcloud@autosnap_$(date +%F)* \
  | zfs receive tank/restore-test
ls /tank/restore-test && zfs destroy -r tank/restore-test
```

### 3.1b Externe USB-Platte als lokales Backup-Tier (Beschluss v1.2.0)

Die vorhandene 1-TB-USB-3.0-Platte wird **dauerhaft angeschlossen** und als
zweites lokales restic-Ziel genutzt (schnelle Wiederherstellung ohne Hetzner).
Hinweis: Dauerhaft verbunden = KEINE Offline-Kopie; als Offline-Disziplin gilt
der restic-Historie auf Hetzner plus optionaler monatlicher manueller Pull.

```bash
# Platte formatieren (ACHTUNG: loescht alles, vorher lsblk!):
lsblk
mkfs.ext4 -L usb-backup /dev/<USB_DISK>1
mkdir -p /mnt/usb-backup

# /etc/fstab Eintrag (dauerhaft, mit nofail fuer Robustheit):
echo "/dev/disk/by-uuid/<USB_UUID> /mnt/usb-backup ext4 defaults,nofail,x-systemd.device-timeout=30 0 2" >> /etc/fstab
mount -a

# Zweites restic-Repository initialisieren:
export RESTIC_REPOSITORY="/mnt/usb-backup/restic"
export RESTIC_PASSWORD="<RESTIC_PASSPHRASE>"   # gleiche Passphrase wie Hetzner
restic init

# Backup-Skript erweitern (nach dem Hetzner-Run):
cat >> /usr/local/bin/backup-offsite.sh <<'EOF'
# Lokale USB-Kopie (schnelle Wiederherstellung ohne Cloud):
RESTIC_REPOSITORY=/mnt/usb-backup/restic restic backup /tank/nextcloud /tank/paperless \
  /tank/immich /tank/documents /fast/vmdata --tag usb-local
RESTIC_REPOSITORY=/mnt/usb-backup/restic restic forget --keep-daily 7 --prune
EOF

# OPTIONAL (empfohlen, echte Offline-Kopie): monatlich 10 Min. abziehen
# - Platte abstecken -> separate volle Kopie nicht noetig, Restic-Historie reicht
# - Kalender-Reminder einrichten: "1. des Monats: USB-Platte kurz pruefen + abziehen"
```

### 3.2 Kamera-Dataset aufräumen

```bash
# Alte Aufnahmen automatisch entfernen (Platz!):
cat > /etc/cron.daily/camcleanup <<'EOF'
#!/bin/bash
find /bulk/cameras -type f -mtime +14 -delete
EOF
chmod +x /etc/cron.daily/camcleanup
```

### 3.3 Monitoring/Alarmierung

```bash
# Healthchecks.io (kostenlos): Check anlegen, URL = <HEALTHCHECK_URL>
# Am Ende des Backup-Skripts:
echo 'curl -fsS --retry 3 <HEALTHCHECK_URL> > /dev/null' >> /usr/local/bin/backup-offsite.sh
# -> Bleibt ein Ping aus, kommt eine E-Mail. Damit schlaeft kein silently totes Backup.
```

### 3.4 Alte Platten erst nach ALLEN Pruefungen freigeben

```
# Erst nach 14-taegiger Beobachtung (2.9a) + bestandenem Restore-Drill + nmap-Test:
# - Platten sicher loeschen: blkdiscard (NVMe) bzw. dd/shred (HDD)
# - ODER (Empfehlung) dritte 3-TB-HDD dem Pool zufuehren (siehe 3.1)
# - Externe Backup-Platte als Offline-Kopie weiterverwenden
# - Unraid-USB-Stick archivieren (nicht loeschen - kostet nichts)
```

### 3.5 Externer Port-Scan als Abschlusscheck

```bash
# Von extern (z. B. Handy im Mobilfunk oder VPS):
nmap -Pn -p- <DEINE_WAN_IP>
# Erwartung: nur 443 (und ggf. WireGuard-Port) offen, sonst NICHTS

# Auf dem Hauptserver: offene Dienste pruefen:
ss -tulpn
```

### 3.6 Restore-Drill (der wichtigste Schritt!)

```bash
source /etc/restic-env
restic snapshots
# Nextcloud + Vaultwarden + T630-LXC aus Hetzner-Backup in Test-Umgebung:
restic restore latest --target /tmp/drill --path /bulk/nextcloud
restic restore latest --target /tmp/drill --path /opt/vw/data
# Funktionalitaet pruefen: DB-Import in Test-DB, Vaultwarden-Items lesbar?
rm -rf /tmp/drill
```

### 3.7 Wartung: Paket-Updates (Host UND LXC getrennt!)

**Merksatz: `apt` auf dem pve-Host aktualisiert NUR den Host (Proxmox selbst) — die LXC-Container haben ein eigenes Rootfs und brauchen eigene Updates.** „Zentral" geht nur als Schleife vom Host via `pct exec` (nur laufende CTs; gestoppte vorher starten).

```bash
# A) HOST (Proxmox) — eigener Schritt; Kernel-Update => Host-Reboot planen (Wartungsfenster!)
apt update && DEBIAN_FRONTEND=noninteractive apt full-upgrade -y
pveversion -v
# neuer pve-kernel installiert? -> reboot (alle CTs/VMs fahren mit herunter)

# B) LXC-CONTAINER — Reihenfolge: erst EINEN Test-CT, pruefen, dann den Rest.
pct list                                   # Uebersicht (Status running?)
# pro CT vor dem Upgrade Snapshot (ZFS, billig) als Rollback:
for vmid in 101 102 103 104 105 106 107; do
  pct status $vmid | grep -q running || { echo "CT $vmid gestoppt -> starten oder ueberspringen"; continue; }
  pct snapshot $vmid pre-upgrade-$(date +%F) 2>/dev/null || true
#   ACHTUNG v1.4.46: pct snapshot kann fehlschlagen ("snapshot feature is not available"),
#   wenn ein CT ein Volume auf nicht snapshot-faehigem Storage hat (bei uns 3/7 CTs).
#   Diagnose: pvesm status  +  pct config <vmid> | grep -E 'rootfs|^mp[0-9]+:'
#   Fallback fuer solche CTs (oder alle): vzdump
#     vzdump 101 102 103 104 105 106 107 --mode snapshot --storage <BACKUP_STORAGE>
#   v1.4.47 Ursache geklaert: /bulk ist KEIN registriertes PVE-Storage
#     (pvesm status: bulk-backup=dir, fast-lxc=zfspool, local=dir, local-lvm=lvmthin).
#     CTs mit mp-Bindmount aus /bulk (102,103,104,106) -> pct snapshot "not available";
#     CTs ohne mp (101,105,107) -> Snapshot OK.
#     Fallback konkret: vzdump 102 103 104 106 --mode snapshot --storage bulk-backup
  pct exec $vmid -- bash -c 'DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a apt update && DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a apt full-upgrade -y && apt autoremove --purge -y'
  pct reboot $vmid                         # nach glibc/libc-Update empfohlen; Dienste danach checken!
done
# Kontrolle: keine upgradable Pakete mehr?
for vmid in $(pct list | awk 'NR>1 {print $1}'); do pct exec $vmid -- apt list --upgradable 2>/dev/null | tail -n +2; done

# C) Docker-Images IM CT (z. B. Paperless in CT 102) — von apt NICHT betroffen, separat:
pct exec 102 -- docker compose -f /opt/paperless/docker-compose.yml pull
pct exec 102 -- docker compose -f /opt/paperless/docker-compose.yml up -d
pct exec 102 -- docker ps                  # alle healthy?
```

- `DEBIAN_FRONTEND=noninteractive` + `NEEDRESTART_MODE=a` verhindert Haenger an interaktiven Prompts.
- Nie alle CTs blind mit `-y` upgraden — zuerst einen unkritischen Test-CT, dann den Rest.
- Rollback pro CT: `pct rollback <vmid> pre-upgrade-<DATUM>`.

### ✔ Abschlusstest Phase 3 (Gesamtabnahme)

- [ ] Mirror + Backup-HDD eingebunden, vzdump schreibt auf dediziertes Ziel (getrennt vom Datenpool)
- [ ] Restore-Drill erfolgreich (Nextcloud, Vaultwarden, T630-LXC funktional geprueft)
- [ ] **14-Tage-Beobachtung fehlerfrei (zpool status, SMART, restic-Log, Dienste) – erst DANN Alt-Platten freigeben (3.4)**
- [ ] **nmap von extern zeigt nur 443 (+ ggf. WireGuard), keine weiteren offenen Ports (3.5)**
- [ ] Healthchecks-Ping kommt an (Test-Alarm einmal provoziert)
- [ ] Kamera-Cleanup-Job vorhanden (`ls /etc/cron.daily/camcleanup`)
- [ ] Doku: IP-Plan, Restore-Anleitung, USB-Stick-Verwahrungsorte in Paperless abgelegt
- [ ] Kaltreserve-Futro: Image + Wiederinbetriebnahme-Anleitung (<30 Min) dokumentiert

---

## Phase 4 – KI-Portal Homeserver (externe KI mit kontrolliertem Zugriff)

**Ziel:** Eigene VM auf Proxmox (`ki-portal`, `<KI_IP>` = 192.168.50.10, VLAN 50), auf der ein Portal läuft (MCP-Gateway + Chat-/Web-UI für Mistral). Die KI arbeitet über kuratierte MCP-Tools — sie hat **keinen direkten Zugriff** auf Proxmox/HA und kennt keine Credentials. Voraussetzung: Phase 2 abgeschlossen (Proxmox steht).

### 4.1 Netzwerk: KI-VLAN 50 anlegen (UDM)

- Networks → neues VLAN 50 „KI", Subnetz `192.168.50.0/24` (DHCP aktiv oder statisch für die VM)
- Firewall-Regeln (ergänzend zu den 5 DMZ-Regeln aus 0.5):

| # | Richtung | Regel | Zweck |
|---|---|---|---|
| 1 | WAN → KI-VLAN | **BLOCKIEREN** | keine eingehenden Verbindungen |
| 2 | KI-VLAN → WAN | erlauben | Mistral-API, apt, Updates |
| 3 | KI-VLAN → `<SRV_IP>` | erlauben TCP 8006 | Proxmox-API |
| 4 | KI-VLAN → `<T630_IP>` | erlauben TCP 8123 | Home-Assistant-API |
| 5 | KI-VLAN → `<FUTRO_IP>` | erlauben UDP/TCP 53 | DNS via AdGuard |
| 6 | KI-VLAN → Trusted/IoT/DMZ/Management | **BLOCKIEREN** | kein Sprungbrett |
| 7 | `<WG_NETZ>` → KI-VLAN TCP 443/8080 | erlauben | Portal-UI nur per VPN |

- Proxmox: VM-Netzwerk auf VLAN 50 (VLAN-aware Bridge; GUI: Datacenter → Network)

### 4.2 Proxmox-User + API-Token mit Minimalrechten

```bash
# Auf dem Proxmox-Host (Shell):
pveum user add ai-portal@pve
# Rolle "AIPortal" anlegen (GUI: Datacenter → Permissions → Roles) — NUR:
#   VM.Allocate, VM.Audit, VM.Config.*, VM.Monitor, VM.PowerMgmt,
#   Datastore.Allocate, Datastore.Audit, Datastore.AllocateSpace
#   KEIN Sys.*, KEIN User.*, keine globalen Storage-/Netzwerk-Rechte
pveum aclmod /vms -user ai-portal@pve -role AIPortal      # oder GUI: nur eigener Pool/Pfad
# API-Token mit Privilege Separation + Ablaufdatum:
pveum user token add ai-portal@pve portal-token --privsep 1 --expire 90d
# Ausgabe (Token-ID + Secret) SICHER im Portal-VM hinterlegen — NIEMALS im Chat/Repo/Git!
```

### 4.3 Portal-VM anlegen (Proxmox)

- **VM** (nicht LXC — Docker + MCP laufen in VM sauberer): Debian 12, 2 vCPU, 4 GB RAM, 32 GB Disk auf `fast`
- Statische IP `<KI_IP>` = 192.168.50.10/24, Gateway `<GATEWAY_IP>`, DNS `<FUTRO_IP>`
- SSH nur Key-Auth (wie 1.1), unattended-upgrades, Docker installieren (wie 1.2)

### 4.4 MCP-Gateway + Portal-UI (Docker Compose auf ki-portal)

```bash
mkdir -p ~/ki-portal/{mcp-proxmox,mcp-ha,ui,logs}
cat > ~/ki-portal/docker-compose.yml <<'EOF'
services:
  mcp-proxmox:            # MCP-Server für Proxmox-API (Community-Image oder eigenes MCP-Server-Image)
    image: ghcr.io/<org>/proxmox-mcp:latest
    environment:
      - PROXMOX_HOST=https://<SRV_IP>:8006
      - PROXMOX_TOKEN_ID=ai-portal@pve!portal-token
      - PROXMOX_TOKEN_SECRET=${PROXMOX_TOKEN_SECRET}   # aus .env (chmod 600), nie im Repo
      - PROXMOX_VERIFY_SSL=false                         # self-signed; besser: interne CA hinterlegen
    volumes:
      - ./logs:/var/log/audit
  mcp-ha:                 # MCP-Server für Home Assistant (REST/WebSocket)
    image: ghcr.io/<org>/home-assistant-mcp:latest
    environment:
      - HA_URL=http://<T630_IP>:8123
      - HA_TOKEN=${HA_TOKEN}                             # Long-Lived Token eines dedizierten HA-Users
    volumes:
      - ./logs:/var/log/audit
  portal:                 # Chat-/Web-UI für Mistral (z. B. Vibe-as-a-Service oder MCP-Gateway-UI)
    image: <portal-image>
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      - MISTRAL_API_KEY=${MISTRAL_API_KEY}
      - MCP_SERVERS=http://mcp-proxmox:8000,http://mcp-ha:8001
    volumes:
      - ./logs:/var/log/audit
EOF
# .env mit Secrets (chmod 600): PROXMOX_TOKEN_SECRET, HA_TOKEN, MISTRAL_API_KEY
docker compose up -d
# Portal-UI nur lokal gebunden -> Zugriff per SSH-Tunnel (wie 1.5):
#   ssh -L 8080:127.0.0.1:8080 <USER>@<KI_IP>   dann http://127.0.0.1:8080
```

### 4.5 Aufgaben-Mapping (was die KI darf)

| Aufgabe | Umsetzung über MCP/API | Schutz |
|---|---|---|
| Fehlersuche / -behebung | Proxmox: VM/CT-Status, Task-Logs, Ressourcen; HA: `/api/error_log`, `/api/states` | read-only default; Fix erst nach Freigabe |
| Container/VM erstellen | Proxmox `POST /nodes/{node}/lxc` — nur freigegebene Templates, Pool `bulk`/`fast` | Allowlist + harte Limits im Tool (z. B. max 4 vCPU / 8 GB RAM / 50 GB Disk) |
| HA-Integrationen | HA-Config-Flow via API bzw. Helper-Skripte; Entities über `/api/states` | nur eigene Area; keine Dashboard-Änderung ohne Freigabe |
| HA-Automationen | `POST /api/config/automation/config/{id}` + `automation reload` (oder dediziertes Config-Volume) | Audit-Log + Freigabe vor Aktivierung |

### 4.6 Expose & Zugang

- NPM (auf Futro): Proxy-Host `ki.<DOMAIN>` → `http://<KI_IP>:8080` + Access List „vpn-only" (`<WG_NETZ>`), analog 1.9 — **nie öffentlich**
- Alternativ ohne NPM direkt im VPN: `http://<KI_IP>:8080`

### 4.7 Audit, Backup, Notfall

```bash
# Audit-Log (alle KI-Aktionen mit Zeitstempel) + Portal-Config ins restic-Backup (wie 1.10):
#   Root-Crontab auf ki-portal (`sudo crontab -e`, KEIN Benutzerfeld):
#   0 4 * * * . /etc/restic-env && restic backup ~/ki-portal --tag ki-portal-config >> /var/log/restic-ki.log 2>&1
# Notfall (KI kompromittiert / Fehlverhalten):
#   Proxmox: pveum user token delete ai-portal@pve portal-token   (oder GUI: User → API Tokens)
#   HA:       HA-UI → Profil → Long-Lived Access Tokens → revoke
#   danach:   pvesh stop <KI_VMID>   (VM stoppen)
```

### ✔ Abschlusstest Phase 4

- [ ] Von ki-portal aus sind NUR 8006 (`<SRV_IP>`), 8123 (`<T630_IP>`), 53 (`<FUTRO_IP>`) und WAN erreichbar — Tests gegen Trusted/IoT/DMZ/Management schlagen fehl
- [ ] Portal-UI von extern ohne VPN NICHT erreichbar; mit VPN erreichbar
- [ ] Token `ai-portal@pve!portal-token` hat nur Minimalrechte (Test: User-/Pool-Änderung und fremde Pfade liefern API-403)
- [ ] KI kann CT-Liste lesen, Test-CT aus freigegebenem Template anlegen + wieder löschen (Audit-Log zeigt beides)
- [ ] KI kann HA-Status lesen (`/api/states`) und Test-Automation anlegen (Audit-Log + Freigabe-Flow)
- [ ] Destructive Op (z. B. CT löschen) wird OHNE Freigabe blockiert
- [ ] Audit-Log + Portal-Config landen im restic-Backup; Notfall-Rollback (Token revoken + VM stoppen) dokumentiert und getestet

---

## Backup-Übersicht (3-2-1)

| Stufe | Mechanismus | Ziel | Rhythmus |
|---|---|---|---|
| 1 | ZFS-Snapshots (zfs-auto-snapshot) | lokal (NVMe + HDD) | stündlich/täglich |
| 2 | vzdump aller LXCs (beider Hosts) | backup-HDD im Hauptserver | wöchentlich (So 03:00) |
| 3 | restic verschlüsselt (Key auf USB-Stick) | Hetzner Storage Box | täglich (02:00) |
