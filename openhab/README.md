# OpenHAB
https://www.openhab.org/docs/installation/docker.html
```console
sudo mkdir -p /opt/docker/openhab/{userdata,addons}
sudo chown -R 9001:9001 /opt/docker/openhab
cd /opt/docker/openhab
```
## Secrets
```console
sudo install -o 9001 -g 9001 -m 600 /dev/null .env
sudo vi .env
#add
MQTT_USERNAME=mqttuser
MQTT_PASSWORD=...
HUE_APPLICATION_KEY=...

#Hue key: see the console commands at the top of conf/things/hue.things
#Karaf console: docker exec -it openhab /openhab/runtime/bin/client
```
After changing .env recreate the container:
```console
docker compose pull
docker compose up -d

#Debug:
#docker logs -f openhab
#Ctrl+c
#sudo ss -lntp | grep 8080
#http://docker.horck.net:8080
```
## Homer smart card
The Homer config.yml on the router is public, so the OpenHAB tile has no apikey.
nginx adds an admin token, only for Homer's origins, to:
- GET /rest/systeminfo
- GET /rest/things?summary=true

Never widen this to the full /rest/things: that answer includes the thing config (Hue key, MQTT login).

Create the API token in openHAB (http://docker.horck.net:8080) as admin: profile → API tokens, name `nginx` (letters only, no dash).

Do this before the reverse proxy, otherwise `nginx -t` fails:
```console
sudo install -d -o root -g root -m 700 /etc/nginx/secrets
sudo install -o root -g root -m 600 /dev/null /etc/nginx/secrets/openhab-homer.conf
sudo vi /etc/nginx/secrets/openhab-homer.conf
#add
set $homer_openhab_auth "Bearer oh.nginx.xxxxx";
```
Disable CORS in openHAB itself (commenting the line out is not enough):
```console
grep -n '^org.openhab.cors' conf/services/runtime.cfg
#must show:
202:org.openhab.cors:enable=false
```
Check after the reverse proxy is active:
```console
#200:
#curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://homer.horck.net' https://openhab.horck.net/rest/systeminfo
#curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://homer.horck.net' 'https://openhab.horck.net/rest/things?summary=true'
#401:
#curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://homer.horck.net' https://openhab.horck.net/rest/things
#curl -s -o /dev/null -w '%{http_code}\n' https://openhab.horck.net/rest/systeminfo
```
## Reverse proxy
```console
sudo ln -s /etc/nginx/sites-available/openhab \
    /etc/nginx/sites-enabled/openhab

sudo nginx -t
sudo systemctl reload nginx

#sudo ss -lntp | grep ':443'
```
## DNS
On router:
```console
uci add dhcp domain
uci set dhcp.@domain[-1].name='openhab.horck.net'
uci set dhcp.@domain[-1].ip='192.168.10.15'

uci add dhcp domain
uci set dhcp.@domain[-1].name='openhab.horck.net'
uci set dhcp.@domain[-1].ip='fd38:9ee0:7a3b:10::15'

uci commit dhcp
/etc/init.d/dnsmasq restart
```
https://openhab.horck.net/
