# OpenHAB
https://www.openhab.org/docs/installation/docker.html
```console
sudo mkdir -p /opt/docker/openhab/{userdata,addons}
sudo chown -R 9001:9001 /opt/docker/openhab
cd /opt/docker/openhab

docker compose pull
docker compose up -d

#Debug:
#docker logs -f openhab
#Ctrl+c
#sudo ss -lntp | grep 8080
#http://docker.horck.net:8080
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
