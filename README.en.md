# Monitor Dashboard

[![Docker Image Version](https://shields.io)](https://docker.com)
[![Docker Pulls](https://shields.io)](https://docker.com)
[![GitHub Release](https://shields.io)](https://github.com)
[![GitHub Pre-Release](https://shields.io?include_prereleases&label=pre-release)](https://github.com)
[![Downloads](https://shields.io)](https://github.com)

### Monitor is similar to [Monitorr](https://github.com/Monitorr/Monitorr)

![bild3](https://github.com/user-attachments/assets/2509faf2-2b43-4491-81d1-c98f64d181af)

Monitor is a dashboard for self-hosters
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

The volume ensures uploaded images (and the bundled logos) survive a Docker image update.

## Install
An LXC container on Proxmox Debian 13
```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/debian.sh)"
apt update && apt upgrade -y
apt install git
```

## 1. Install Node.js
```
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs -y
```
Also works with Nodes 24.x
```
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install nodejs -y
```
## 2. Upload project
```
cd /opt
git clone https://github.com/Wolf2000Pi/monitor.git
cd service-monitor
```
## 3. Install dependencies
```
npm install
```
## 4. Adjust config
Does not need to be changed immediately, can also be edited in the browser:
http://Your-IP:3000/settings
```
nano config.json
```
## 5. Start (with PM2 for autostart)
```
npm install -g pm2
pm2 start server.js --name monitor
pm2 startup
pm2 save
```

## The monitor is accessible at: http://Your-IP:3000
# Settings page

## Access: http://Your-IP:3000/settings

## Features:
- Change title & logo
- Upload images directly via the settings page (png, jpg, jpeg, gif, ico, svg, webp, max. 5 MB) – they are saved to assets/img automatically
- Refresh interval & timeout
- Add/remove services
- User password
- Multilingual: German, English, Dutch, Polish, Hungarian, Czech, Slovak, Spanish, French (language selector at the top right on all pages, translations in `public/i18n.js`)

## Update
```
cd /opt/monitor/
npm run update && pm2 restart monitor
```
**Important:** After every update, restart the server (`pm2 restart monitor`), otherwise new features such as the language selector will be missing. Then reload the browser with Ctrl+F5.

This program was partially written with OpenCode
