# Mosquitto
https://github.com/eclipse-mosquitto/mosquitto/blob/master/docker/generic/README.md
sudo mkdir -p /opt/docker/mosquitto/{config,data,log}
sudo chown -R $USER:$USER /opt/docker/mosquitto

tee /opt/docker/mosquitto/config/mosquitto.conf \<\<EOF
# MQTT listener
listener 1883 0.0.0.0
protocol mqtt

# Authentication
allow\_anonymous false
password\_file /mosquitto/config/passwordfile

# Persistence
persistence true
persistence\_location /mosquitto/data/

# Logging
log\_dest stdout
log\_type error
log\_type warning
log\_type notice
connection\_messages true
EOF

## Create MQTT user
docker run --rm -it \
  -v /opt/docker/mosquitto/config:/mosquitto/config \
  eclipse-mosquitto:2 \
  mosquitto\_passwd -c /mosquitto/config/passwordfile mqttuser

#enter password

sudo chmod 600 /opt/docker/mosquitto/config/passwordfile
sudo chown 1883:1883 /opt/docker/mosquitto/config/passwordfile

## Config docker compose
sudo tee /opt/docker/mosquitto/compose.yaml \<\<EOF
services:
  mosquitto:
    image: eclipse-mosquitto:2
    container\_name: mosquitto
    restart: unless-stopped

    ports:
      - "192.168.10.15:1883:1883"

    volumes:
      - ./config:/mosquitto/config
      - ./data:/mosquitto/data
      - ./log:/mosquitto/log
      - /etc/ssl/horck.net:/etc/ssl/horck.net:ro

    security_opt:
      - no-new-privileges:true
EOF

## Restart container
cd /opt/docker/mosquitto
docker compose up -d


## TLS
Enable volume /etc/ssl/horck.net in compose file
cd /opt/docker/mosquitto
docker compose up -d

docker exec mosquitto ls -l /etc/ssl/horck.net/

docker exec mosquitto id mosquitto

docker exec mosquitto ps

sudo vi /opt/docker/mosquitto/config/mosquitto.conf
#add:
# MQTT listener
listener 8883 0.0.0.0
protocol mqtt
certfile /etc/ssl/horck.net/fullchain.pem
keyfile /etc/ssl/horck.net/privkey.pem

sudo vi /opt/docker/mosquitto/compose.yaml
ports:
  - "192.168.10.15:1883:1883"
  - "192.168.10.15:8883:8883"

cd /opt/docker/mosquitto
docker compose up -d --force-recreate

sudo ss -lntp | grep -E '1883|8883'

docker logs --tail 50 mosquitto

