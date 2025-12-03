```
# Reset UFW to a clean state (safe)
sudo ufw --force reset

# Set default policy: deny all incoming, allow outgoing
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (VERY IMPORTANT)
sudo ufw allow 22/tcp

# Allow Home Assistant Web UI
sudo ufw allow 8123/tcp

# Allow Mosquitto MQTT
sudo ufw allow 1883/tcp
sudo ufw allow 9001/tcp

# Allow Zigbee2MQTT Frontend
sudo ufw allow 8080/tcp

# Allow Frigate
sudo ufw allow 5000/tcp
sudo ufw allow 8554/tcp
sudo ufw allow 8555/tcp
sudo ufw allow 8555/udp

# Allow Jellyfin (host networking)
sudo ufw allow 8096/tcp      # main HTTP UI
sudo ufw allow 8920/tcp      # HTTPS (only if you enable it)
sudo ufw allow 1900/udp      # DLNA/SSDP discovery
sudo ufw allow 7359/udp      # service discovery

# (Optional) allow LAN-to-LAN full access (recommended)
sudo ufw allow from 192.168.0.0/24

# Enable firewall
sudo ufw enable
```