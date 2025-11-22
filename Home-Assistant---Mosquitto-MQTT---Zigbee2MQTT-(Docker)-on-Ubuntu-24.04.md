This guide describes how to install Home Assistant, Mosquitto MQTT, and Zigbee2MQTT using Docker on Ubuntu 24.04. It uses **vim** for all configuration files.

# 1. Requirements

- Ubuntu 24.04 (Noble)
- Docker CE installed
- Zigbee 3.0 USB dongle
- Terminal access
- You use **vim**

# 2. Check Zigbee dongle path

Connect your USB Zigbee dongle and run:

```
ls -l /dev/serial/by-id/
```

Example output:

```
usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_V2_XXXXXXXX
```

Copy this full path. You will need it in docker-compose.

# 3. Create folder structure

```
mkdir -p ~/ha/homeassistant
mkdir -p ~/ha/mosquitto/config
mkdir -p ~/ha/mosquitto/data
mkdir -p ~/ha/mosquitto/log
mkdir -p ~/ha/zigbee2mqtt/data
cd ~/ha
```

# 4. Create docker-compose.yml (with vim)

```
vim docker-compose.yml
```

Press **i** to enter insert mode and paste the following:

```
version: "3.8"

services:
  homeassistant:
    image: ghcr.io/home-assistant/home-assistant:stable
    container_name: homeassistant
    restart: unless-stopped
    volumes:
      - ./homeassistant:/config
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "8123:8123"

  mosquitto:
    image: eclipse-mosquitto:2
    container_name: mosquitto
    restart: unless-stopped
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - ./mosquitto/data:/mosquitto/data
      - ./mosquitto/log:/mosquitto/log
    ports:
      - "1883:1883"
      - "9001:9001"

  zigbee2mqtt:
    image: koenkk/zigbee2mqtt:stable
    container_name: zigbee2mqtt
    restart: unless-stopped
    volumes:
      - ./zigbee2mqtt/data:/app/data
    devices:
      - "/dev/serial/by-id/YOUR_DONGLE_ID:/dev/ttyACM0"
    ports:
      - "8080:8080"
    environment:
      - TZ=Europe/Warsaw
```

Replace `YOUR_DONGLE_ID` with the actual path from step 2.

Press **Esc**, then type:

```
:wq
```

# 5. Create Mosquitto configuration (with vim)

```
vim ~/ha/mosquitto/config/mosquitto.conf
```

Paste:

```
persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log

listener 1883
allow_anonymous true

listener 9001
protocol websockets
```

Save with:

```
Esc :wq
```

# 6. Create Zigbee2MQTT configuration (with vim)

```
vim ~/ha/zigbee2mqtt/data/configuration.yaml
```

Paste:

```
homeassistant: true
permit_join: false

mqtt:
  base_topic: zigbee2mqtt
  server: "mqtt://mosquitto:1883"

serial:
  port: /dev/ttyACM0

advanced:
  pan_id: 6754
  channel: 15
  network_key:
    - 1
    - 3
    - 5
    - 7
    - 9
    - 11
    - 13
    - 15
    - 2
    - 4
    - 6
    - 8
    - 10
    - 12
    - 14
    - 16

frontend:
  port: 8080
  host: 0.0.0.0
```

Save:

```
Esc :wq
```

To generate a secure key:

```
openssl rand -hex 16
```

# 7. Start all Docker services

```
cd ~/ha
docker compose pull
docker compose up -d
```

# 8. Access interfaces

Home Assistant:
```
http://YOUR_IP:8123
```

Zigbee2MQTT:
```
http://YOUR_IP:8080
```

# 9. Add MQTT integration in Home Assistant

1. Open Home Assistant  
2. Go to Settings → Devices & Services  
3. Click "Add Integration"  
4. Choose **MQTT**  
5. It should auto-detect Mosquitto  
6. Zigbee2MQTT devices will appear automatically

# 10. Pair Zigbee devices

In Zigbee2MQTT UI:

1. Set **Permit join → ON**  
2. Put the device in pairing mode  
3. Wait for detection  
4. Set **Permit join → OFF**

# 11. Useful commands

View logs:

```
docker logs -f homeassistant
docker logs -f mosquitto
docker logs -f zigbee2mqtt
```

Restart containers:

```
docker compose up -d
```

Stop containers:

```
docker compose down
```

# 12. Backup

Backup these folders:

- `~/ha/homeassistant`
- `~/ha/zigbee2mqtt/data`
- `~/ha/mosquitto/data`

# 13. Common problems and fixes

## Zigbee2MQTT cannot open serial port

- Check dongle path:
  ```
  ls -l /dev/serial/by-id/
  ```
- Ensure ZHA in Home Assistant is disabled  
- Confirm correct device mapping in docker-compose

## Zigbee devices do not pair

- Hold device next to dongle  
- Reset the device  
- Try Zigbee channels: **15**, **20**, **25**

## Home Assistant does not see devices

Test MQTT:

```
mosquitto_sub -h YOUR_IP -t "zigbee2mqtt/#" -v
```

Check logs:

```
docker logs -f zigbee2mqtt
```

# End of Guide
