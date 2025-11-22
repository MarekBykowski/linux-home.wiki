This guide describes how to install Home Assistant, Mosquitto MQTT, and Zigbee2MQTT using Docker on Ubuntu 24.04. It uses a `.env` file so the Zigbee dongle path does not need to be hardcoded in docker-compose.yml.

# 1. Requirements

- Ubuntu 24.04 (Noble)
- Docker CE installed
- Zigbee 3.0 USB dongle
- Terminal access

# 2. Check Zigbee dongle path

Connect your Zigbee USB dongle and run:

```
ls -l /dev/serial/by-id/
```

Example output:

```
usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_V2_XXXXXXXX
```

Copy the full path.

# 3. Create folder structure

```
mkdir -p ~/ha/homeassistant
mkdir -p ~/ha/mosquitto/config
mkdir -p ~/ha/mosquitto/data
mkdir -p ~/ha/mosquitto/log
mkdir -p ~/ha/zigbee2mqtt/data
cd ~/ha
```

# 4. Create `.env` file for variable support

Create file:

```
.env
```

Content:

```
YOUR_DONGLE_ID=/dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_V2_XXXXXXXX
```

Replace the value with your actual dongle path from step 2.

Docker Compose automatically loads `.env` files located in the same directory as docker-compose.yml.

# 5. Create docker-compose.yml

```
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
    image: ghcr.io/koenkk/zigbee2mqtt:latest                          
    container_name: zigbee2mqtt                                       
    restart: unless-stopped                                           
    volumes:                                                          
      - ./zigbee2mqtt/data:/app/data                                  
      - /run/udev:/run/udev:ro                                        
    devices:                                                          
      - "${YOUR_DONGLE_ID}:/dev/ttyACM0"                              
    ports:                                                            
      - "8080:8080"                                                   
    environment:                                                      
      - TZ=Europe/Warsaw                                              
```

# 6. Create Mosquitto configuration

File:

```
~/ha/mosquitto/config/mosquitto.conf
```

Content:

```
persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log

listener 1883
allow_anonymous true

listener 9001
protocol websockets
```

# 7. Create Zigbee2MQTT configuration

File:

```
~/ha/zigbee2mqtt/data/configuration.yaml
```

Content:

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

To generate a strong Zigbee key:

```
openssl rand -hex 16
```

# 8. Start all services

```
cd ~/ha
docker compose pull
docker compose up -d
```

# 9. Access interfaces

Home Assistant:
```
http://YOUR_IP:8123
```

Zigbee2MQTT:
```
http://YOUR_IP:8080
```

# 10. Add MQTT integration in Home Assistant

1. Go to Settings → Devices & Services  
2. Add Integration  
3. Select **MQTT**  
4. Home Assistant will auto-detect Mosquitto  
5. Zigbee2MQTT entities will be discovered automatically

# 11. Pair Zigbee devices

Open Zigbee2MQTT UI:

1. Enable **Permit join**  
2. Put the device into pairing mode  
3. Wait until it appears  
4. Disable **Permit join**

# 12. Useful commands

Logs:

```
docker logs -f homeassistant
docker logs -f mosquitto
docker logs -f zigbee2mqtt
```

Restart all:

```
docker compose up -d
```

Stop all:

```
docker compose down
```

# 13. Backup

Backup these directories:

- `~/ha/homeassistant`
- `~/ha/zigbee2mqtt/data`
- `~/ha/mosquitto/data`

# 14. Troubleshooting

## Zigbee2MQTT cannot open serial port

- Check:
  ```
  ls -l /dev/serial/by-id/
  ```
- Ensure ZHA integration in Home Assistant is disabled  
- Confirm `.env` contains the correct dongle path  
- Ensure docker-compose.yml uses `${YOUR_DONGLE_ID}`

## Devices do not pair

- Move device closer to dongle  
- Reset the device  
- Use Zigbee channels 15, 20, or 25

## Devices do not show in Home Assistant

Check MQTT discovery:

```
mosquitto_sub -h YOUR_IP -t "zigbee2mqtt/#" -v
```

Check logs:

```
docker logs -f zigbee2mqtt
```