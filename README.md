# ddclient in a Docker Container
Container managed by Linuxserver https://hub.docker.com/r/linuxserver/ddclient

Docker Composed simply used from the website, default config files in the ddclient folder.

## Installation
```shell
git clone link of this repo
```

## Config
```shell
cd folder-with-this-repo-in--it/ddclient
cp ddclient.conf.example ddclient.conf
vim ddclient.conf
```
change the config file acording to your needs. 
See the config comments and the ddclient info sites:
https://github.com/ddclient/ddclient?tab=readme-ov-file
https://ddclient.net/

## Starting the container
```shell
cd folder-with-this-repo-in--it
```
```shell
docker compose up --pull always
```
```shell
[+] Running 1/1
 ✔ ddclient Pulled                                                                                                                                                                       11.4s 
[+] Running 1/0
 ✔ Container ddclient  Created                                                                                                                                                            0.0s 
Attaching to ddclient
ddclient  | [migrations] started
ddclient  | [migrations] no migrations found
ddclient  | usermod: no changes
ddclient  | ───────────────────────────────────────
ddclient  | 
ddclient  |       ██╗     ███████╗██╗ ██████╗
ddclient  |       ██║     ██╔════╝██║██╔═══██╗
ddclient  |       ██║     ███████╗██║██║   ██║
ddclient  |       ██║     ╚════██║██║██║   ██║
ddclient  |       ███████╗███████║██║╚██████╔╝
ddclient  |       ╚══════╝╚══════╝╚═╝ ╚═════╝
ddclient  | 
ddclient  |    Brought to you by linuxserver.io
ddclient  | ───────────────────────────────────────
ddclient  | 
ddclient  | To support LSIO projects visit:
ddclient  | https://www.linuxserver.io/donate/
ddclient  | 
ddclient  | ───────────────────────────────────────
ddclient  | GID/UID
ddclient  | ───────────────────────────────────────
ddclient  | 
ddclient  | User UID:    1000
ddclient  | User GID:    1000
ddclient  | ───────────────────────────────────────
ddclient  | Linuxserver.io version: v4.0.0-ls211
ddclient  | Build-date: 2095-99-19T96:76:17+00:00
ddclient  | ───────────────────────────────────────
ddclient  |     
ddclient  | [custom-init] No custom files found, skipping...
ddclient  | Setting up watches.
ddclient  | Watches established.
ddclient  | [ls.io-init] done.
ddclient  | INFO:    [cloudflare][subdomain.yourdomain.de]> getting Cloudflare Zone ID
ddclient  | INFO:    [cloudflare][subdomain.yourdomain.de]> Zone ID is lsdkfjsldfljsldflksjldj3elsdkf3d
ddclient  | INFO:    [cloudflare][subdomain.yourdomain.de]> setting IPv4 address to 300.222.111.000
ddclient  | SUCCESS: [cloudflare][subdomain.yourdomain.de]> IPv4 address set to 300.222.111.000
```
# Qnap Nas
### Qnap needs to be special, because ofcourse it needs to be

If you, like me are the prey of the shiny exterior of these maschines, and realized to late that the software is pure shit and nothing works on it. than this is the part for you.

https://youtu.be/q-tKfBoI7m0?si=t4EYyo8SCej0051K

use the ```docker-compose.qnap-nas.yml``` and modify the PUID and GUID to the one of your docker user, its shit but if you dont do it the container user will have no right in its own container and cant start the ddclient.

I hate qnap.




