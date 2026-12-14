# Dockge
https://github.com/louislam/dockge/blob/master/README.md
```console
sudo mkdir -p /opt/docker/dockge/data
sudo chown -R john:john /opt/docker/dockge
cd /opt/docker/dockge

docker compose config
docker compose up -d

#docker compose ps
#docker compose logs --tail 50
#sudo ss -lntp | grep 5001
```
## Reverse proxy
```console
sudo ln -s /etc/nginx/sites-available/dockge \
  /etc/nginx/sites-enabled/dockge

sudo nginx -t
sudo systemctl reload nginx
```
## DNS
On router:
```console
uci add dhcp domain
uci set dhcp.@domain[-1].name='dockge.horck.net'
uci set dhcp.@domain[-1].ip='192.168.10.15'

uci add dhcp domain
uci set dhcp.@domain[-1].name='dockge.horck.net'
uci set dhcp.@domain[-1].ip='fd38:9ee0:7a3b:10::15'

uci commit dhcp
/etc/init.d/dnsmasq restart
```
https://dockge.horck.net/
