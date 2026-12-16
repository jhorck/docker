# Ubuntu server
These are my personal notes for installing Docker on Ubuntu server 26.04 on a N100 mini PC with 6x 2.5Gbe LAN.

Create a bootable USB flash drive with an ISO from https://ubuntu.com/download/server<br>
Boot from the USB drive and install Ubuntu server on the target. Boot the target and continue below.
## Expand disk
```console
lsblk
sudo lvextend -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv 
```
## Sensors
```console
sudo apt install lm-sensors sysstat
sudo sensors-detect 
```
## Monitor NVMe
```console
sudo apt install nvme-cli smartmontools
sudo nvme smart-log /dev/nvme0
sudo smartctl -a /dev/nvme0
systemctl status fstrim.timer
```
## Vim
```console
sudo apt install vim
tee ~/.vimrc <<EOF
set mouse=
set ttymouse=
EOF

sudo cp ~/.vimrc /root/.vimrc
```
## Network
```console
sudo hostnamectl set-hostname docker
sudo hostnamectl set-chassis server
sudo tee /etc/netplan/00-installer-config.yaml <<EOF
network:
  version: 2
  ethernets:
    enp1s0:
      match:
        macaddress: a8:b8:e0:03:ee:fb
      set-name: enp1s0

      dhcp4: false
      dhcp6: false
      accept-ra: true

      addresses:
        - 192.168.10.15/24
        - fd38:9ee0:7a3b:10::15/64

      routes:
        - to: default
          via: 192.168.10.1

      nameservers:
        addresses:
          - 192.168.10.1
          - fd38:9ee0:7a3b:10::1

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
EOF

sudo netplan generate
sudo netplan try
sudo netplan apply
```
## Timezone
```console
sudo timedatectl set-timezone Europe/Berlin
sudo timedatectl set-ntp true
date
```
# Docker
https://docs.docker.com/engine/install/ubuntu/
```console
git clone https://github.com/jhorck/docker.git /opt/docker
```
```console
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
## Add the repository to Apt sources
```console
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```
## Install docker
```console
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
## Use docker logdriver
```console
sudo cp /opt/docker/etc/docker/daemon.json /etc/docker/daemon.json
sudo usermod -aG docker $USER
#docker run hello-world
```
# TLS via Nginx
```console
sudo apt update
sudo apt install nginx
sudo mkdir -p /etc/ssl/horck.net
```
```console
sudo rm /etc/nginx/sites-enabled/default
sudo rm /etc/nginx/sites-available/default
sudo rmdir /etc/nginx/sites-available
sudo ln -s /opt/docker/etc/nginx/sites-available \
  /etc/nginx/sites-available
```
On router:
```console
scp /etc/acme/horck.net\_ecc/fullchain.cer \
  john@192.168.10.15:/home/john/fullchain.pem

scp /etc/acme/horck.net\_ecc/horck.net.key \
  john@192.168.10.15:/home/john/privkey.pem
```
Install with correct rights:
```console
sudo install -o root -g root -m 644 \
  /home/john/fullchain.pem /etc/ssl/horck.net/fullchain.pem

sudo install -o root -g 1883 -m 640 \
  /home/john/privkey.pem /etc/ssl/horck.net/privkey.pem

#rights needed for mosquitto
sudo chown root:1883 /etc/ssl/horck.net
sudo chmod 750 /etc/ssl/horck.net

rm /home/john/fullchain.pem /home/john/privkey.pem
```
# Automatic certificate updates
```console
sudo adduser --disabled-password --gecos "" certsync
sudo install -d -o certsync -g certsync -m 700 \
  /home/certsync/.ssh

sudo install -d -o certsync -g certsync -m 700 \
  /home/certsync/incoming

sudo deluser certsync users
```
Check:
```console
sudo ls -ld /home/certsync \
  /home/certsync/.ssh \
  /home/certsync/incoming

id certsync
```
On router:
```console
mkdir -p /root/.ssh
chmod 700 /root/.ssh

dropbearkey -t ed25519 \
  -f /root/.ssh/certsync_ed25519

# And copy the public code: ssh-ed25519 AAAA..
```
On docker server:
```console
sudo install -o certsync -g certsync -m 600 \
  /dev/null /home/certsync/.ssh/authorized_keys

echo 'ssh-ed25519 AAAA.. root@router' \
  | sudo tee -a /home/certsync/.ssh/authorized_keys > /dev/null

#check rights:
#sudo ls -la /home/certsync/.ssh/
```
On router:
```console
chmod 600 /root/.ssh/certsync_ed25519

ssh -i /root/.ssh/certsync_ed25519 \
  certsync@192.168.10.15 \
  'id'
```
On docker server:
```console
sudo cp /opt/docker/usr/local/sbin/install-horck-certificates /usr/local/sbin/install-horck-certificates
sudo chmod 750 /usr/local/sbin/install-horck-certificates
sudo chown root:root /usr/local/sbin/install-horck-certificates

sudo visudo -f /etc/sudoers.d/certsync
#add:
certsync ALL=(root) NOPASSWD: /usr/local/sbin/install-horck-certificates

#check:
sudo visudo -c
```
Test on router:
```console
scp -i /root/.ssh/certsync_ed25519 \
  /etc/acme/horck.net_ecc/fullchain.cer \
  certsync@192.168.10.15:/home/certsync/incoming/fullchain.pem

scp -i /root/.ssh/certsync_ed25519 \
  /etc/acme/horck.net_ecc/horck.net.key \
  certsync@192.168.10.15:/home/certsync/incoming/privkey.pem
```
Next on docker server:
```console
sudo -u certsync sudo /usr/local/sbin/install-horck-certificates
```

# NFS share
On docker server:
```console
sudo apt update
sudo apt install nfs-kernel-server ktls-utils

sudo systemctl enable --now tlshd

#check
#systemctl status tlshd
```
On client:
```console
sudo apt update
sudo apt install nfs-common ktls-utils

sudo systemctl enable --now tlshd

#check
#systemctl status tlshd
```
Add config
```console
sudo vi /etc/exports
#add
/opt/docker 192.168.10.142(rw,sync,fsid=0,no_subtree_check,root_squash,xprtsec=tls)

sudo vi /etc/nfs.conf
#change
[nfsd]
vers3=n
vers4=y
vers4.0=n
vers4.1=y
vers4.2=y
udp=n
tcp=y
```
Activate export
```console
sudo exportfs -rav

sudo exportfs -v

sudo systemctl restart nfs-kernel-server
sudo systemctl status nfs-kernel-server --no-pager
```
Mount
```console
sudo umount /mnt
sudo mkdir -p /mnt/docker

#grep -nE 'nfs|docker' /etc/fstab

sudo vi /etc/fstab
#add
docker.horck.net:/ /mnt/docker nfs4 vers=4.1,proto=tcp,sec=sys,xprtsec=tls,_netdev,nofail,x-systemd.automount 0 0

sudo systemctl daemon-reload
sudo systemctl start mnt-docker.automount
```
