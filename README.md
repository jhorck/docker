# Ubuntu server
## Expand disk
lsblk
sudo lvextend -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv 

## Sensors
sudo apt install lm-sensors sysstat
sudo sensors-detect 

## Monitor NVMe
sudo apt install nvme-cli smartmontools
sudo nvme smart-log /dev/nvme0
sudo smartctl -a /dev/nvme0
systemctl status fstrim.timer

## Vim
sudo apt install vim
tee ~/.vimrc \<\<EOF
set mouse=
set ttymouse=
EOF

sudo cp ~/.vimrc /root/.vimrc

## Network
sudo hostnamectl set-hostname docker
sudo hostnamectl set-chassis server
sudo vi /etc/netplan/00-installer-config.yaml
#add:
network:
  version: 2
  ethernets:
    enp1s0:
      match:
        macaddress: a8:b8:e0:03:ee:fb
      set-name: enp1s0

      dhcp4: true
      dhcp6: false
      accept-ra: true

      addresses:
        - fd38:9ee0:7a3b:10::15/64

    enp2s0:
      optional: true
      accept-ra: true

    enp3s0:
      optional: true
      accept-ra: true

    enp4s0:
      optional: true
      accept-ra: true

    enp5s0:
      optional: true
      accept-ra: true

    enp7s0:
      optional: true
      accept-ra: true


sudo netplan generate
sudo netplan try
sudo netplan apply

## Timezone
sudo timedatectl set-timezone Europe/Berlin
sudo timedatectl set-ntp true
date

# Docker
#https://docs.docker.com/engine/install/ubuntu/
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

## Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources \<\<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU\_CODENAME:-$VERSION\_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

## Install docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

## Use docker logdriver
sudo tee /etc/docker/daemon.json \<\<EOF
{
  "log-driver": "local",
  "live-restore": true,
  "storage-driver": "overlay2"
}
EOF

sudo usermod -aG docker $USER
#docker run hello-world

# TLS
sudo apt update
sudo apt install nginx

sudo mkdir -p /etc/ssl/horck.net

#from router:
scp /etc/acme/horck.net\_ecc/fullchain.cer \
  john@192.168.10.15:/home/john/fullchain.pem

scp /etc/acme/horck.net\_ecc/horck.net.key \
  john@192.168.10.15:/home/john/privkey.pem

#install with correct rights:
sudo install -o root -g root -m 644 \
  /home/john/fullchain.pem /etc/ssl/horck.net/fullchain.pem

sudo install -o root -g 1883 -m 640 \
  /home/john/privkey.pem /etc/ssl/horck.net/privkey.pem

sudo chown root:1883 /etc/ssl/horck.net
sudo chmod 750 /etc/ssl/horck.net

rm /home/john/fullchain.pem /home/john/privkey.pem

#on router:
uci add dhcp domain
uci set dhcp.@domain[-1].name='openhab.horck.net'
uci set dhcp.@domain[-1].ip='192.168.10.15'

uci add dhcp domain
uci set dhcp.@domain[-1].name='mqtt.horck.net'
uci set dhcp.@domain[-1].ip='192.168.10.15'

uci commit dhcp
/etc/init.d/dnsmasq restart

uci add dhcp domain
uci set dhcp.@domain[-1].name='openhab.horck.net'
uci set dhcp.@domain[-1].ip='fd38:9ee0:7a3b:10::15'

uci add dhcp domain
uci set dhcp.@domain[-1].name='mqtt.horck.net'
uci set dhcp.@domain[-1].ip='fd38:9ee0:7a3b:10::15'

uci commit dhcp
/etc/init.d/dnsmasq restart

#configure reverse proxy for openHAB:
sudo tee /etc/nginx/sites-available/openhab \<\<EOF
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server\_name openhab.horck.net;

    ssl_certificate     /etc/ssl/horck.net/fullchain.pem;
    ssl_certificate_key /etc/ssl/horck.net/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        # WebSocket-ondersteuning voor openHAB
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 3600s;
        proxy_buffering off;
    }
}

server {
    listen 80;
    listen [::]:80;
    server\_name openhab.horck.net;

    return 301 https://$host$request_uri;
}
EOF

sudo ln -s /etc/nginx/sites-available/openhab \
    /etc/nginx/sites-enabled/openhab

sudo nginx -t

sudo systemctl reload nginx

sudo ss -lntp | grep ':443'

https://openhab.horck.net/

