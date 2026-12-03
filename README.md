#  Monitor Dashboard

[![Docker Image Version](https://img.shields.io/docker/v/bigwolf2000/monitor?label=Docker%20Version)](https://hub.docker.com/r/bigwolf2000/monitor)
[![Docker Pulls](https://img.shields.io/docker/pulls/bigwolf2000/monitor)](https://hub.docker.com/r/bigwolf2000/monitor)
[![GitHub Release](https://img.shields.io/github/v/release/Wolf2000Pi/monitor)](https://github.com/Wolf2000Pi/monitor/releases)
[![GitHub Pre-Release](https://img.shields.io/github/v/release/Wolf2000Pi/monitor?include_prereleases&label=pre-release)](https://github.com/Wolf2000Pi/monitor/releases)
[![Downloads](https://img.shields.io/github/downloads/Wolf2000Pi/monitor/total)](https://github.com/Wolf2000Pi/monitor/releases)

### [Englisch](https://github.com/Wolf2000Pi/monitor/blob/main/README.en.md)
### Monitor ist so ähnlich wie [Monitorr](https://github.com/Monitorr/Monitorr)

![bild3](https://github.com/user-attachments/assets/2509faf2-2b43-4491-81d1-c98f64d181af)

Monitor ist ein Dashboard für Selfhoster
## Docker compose
```
services:
  monitor:
    container_name: monitor
    restart: unless-stopped
    network_mode: host
    image: bigwolf2000/monitor:latest
    dns:
      - 8.8.8.8
      - 1.1.1.1
    dns_search: .
    volumes:
      - imgdata:/app/assets/img
```

Das Volume sorgt dafür, dass hochgeladene Bilder (und die mitgelieferten Logos) ein Docker-Image-Update überleben.

## Installieren
Einen LXC Contaimer unter Proxmox Debian 13
```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/debian.sh)"
apt update && apt upgrade -y
apt install git
```

## 1. Node.js installieren
```
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs -y
```
Läuft auch mit Nodes 24.x
```
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install nodejs -y
```

## 2. Projekt hochladen
```
cd /opt
git clone https://github.com/Wolf2000Pi/monitor.git
cd service-monitor
```
## 3. Dependencies installieren
```
npm install
```
## 4. Config anpassen
Muss nicht gleich geändert werden, kann im Browser auch geädert werden:
http://Deine-IP:3000/settings
```
nano config.json
```
## 5. Starten (mit PM2 für Autostart)
```
npm install -g pm2
pm2 start server.js --name monitor
pm2 startup
pm2 save
```

## Der monitor ist erreichbar unter: http://Deine-IP:3000
# Settings-Seite

## Zugriff: http://Deine-IP:3000/settings

## Features:
- Titel & Logo ändern
- Bilder direkt über die Settings-Seite hochladen (png, jpg, jpeg, gif, ico, svg, webp, max. 5 MB) – die landen automatisch in assets/img
- Refresh Intervall & Timeout
- Services hinzufügen/entfernen
- Benützer Password
- Mehrsprachig: Deutsch, English, Nederlands, Polski, Magyar, Čeština, Slovenčina, Español, Français (Auswahl oben rechts auf allen Seiten, Übersetzungen in `public/i18n.js`)

## Updaten
```
cd /opt/monitor/
npm run update && pm2 restart monitor
```
**Wichtig:** Nach jedem Update muss der Server neu gestartet werden (`pm2 restart monitor`), sonst fehlen neue Funktionen wie die Sprachauswahl. Danach den Browser mit Strg+F5 neu laden.

Dieses Programm wurde teilweise mit OpenCode geschrieben
