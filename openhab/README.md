# OpenHAB
https://www.openhab.org/docs/installation/docker.html
sudo mkdir -p /opt/docker/openhab/{conf,userdata,addons}
sudo chown -R 9001:9001 /opt/docker/openhab

sudo tee /opt/docker/openhab/compose.yaml \<\<EOF
services:
  openhab:
    image: openhab/openhab:5.2.3
    container\_name: openhab
    restart: unless-stopped

    network_mode: host

    environment:
      USER_ID: "9001"
      GROUP_ID: "9001"
      CRYPTO_POLICY: unlimited
      EXTRA_JAVA_OPTS: >-
        -Duser.timezone=Europe/Berlin
        -Dorg.jupnp.network.useInterfaces=enp1s0
        -Dorg.jupnp.network.useAddresses=192.168.10.15

    volumes:
      - ./conf:/openhab/conf
      - ./userdata:/openhab/userdata
      - ./addons:/openhab/addons

    security_opt:
      - no-new-privileges:true
EOF

cd /opt/docker/openhab
docker compose pull
docker compose up -d

docker logs -f openhab
#Ctrl+c

sudo ss -lntp | grep 8080

http://docker.horck.net:8080

