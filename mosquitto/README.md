# Mosquitto
https://github.com/eclipse-mosquitto/mosquitto/blob/master/docker/generic/README.md

## Create MQTT user & password
```console
cd /opt/docker/mosquitto
docker run --rm -it \
  -v /opt/docker/mosquitto/config:/mosquitto/config \
  eclipse-mosquitto:2 \
  mosquitto_passwd -c /mosquitto/config/passwordfile mqttuser

sudo chmod 600 /opt/docker/mosquitto/config/passwordfile
sudo chown 1883:1883 /opt/docker/mosquitto/config/passwordfile
```
Start Mosquitto:
```console
docker compose up -d

#Debug:
#docker exec mosquitto ls -l /etc/ssl/horck.net/
#docker exec mosquitto id mosquitto
#docker exec mosquitto ps
#sudo ss -lntp | grep -E '1883|8883'
#docker logs --tail 50 mosquitto
```
## DNS
On router:
```console
uci add dhcp domain
uci set dhcp.@domain[-1].name='mqtt.horck.net'
uci set dhcp.@domain[-1].ip='192.168.10.15'

uci add dhcp domain
uci set dhcp.@domain[-1].name='mqtt.horck.net'
uci set dhcp.@domain[-1].ip='fd38:9ee0:7a3b:10::15'

uci commit dhcp
/etc/init.d/dnsmasq restart
```
