

***

### ⚙️ 1. Check je Raspberry Pi architectuur

Plex heeft niet altijd een image voor ARM. Gebruik dit alternatief:

👉 linuxserver/plex ondersteunt ARMv7 en ARM64 (dus perfect voor Pi 3, 4 of 5).

***

### 📁 2. Zorg voor deze mappen op je Pi

Bijvoorbeeld:


`mkdir -p /home/pi/plex/config`

`mkdir -p /home/pi/plex/tv`

`mkdir -p /home/pi/plex/movies`


Zet je media (of symlinks) in /home/pi/plex/tv en /home/pi/plex/movies.

***

### 🧱 3. Maak een nieuwe container in Portainer

Ga naar Containers → Add container

Vul in:

`Name: plex`

`Image: linuxserver/plex:latest`

Scroll naar Advanced container settings:

Ga naar Volumes en voeg toe:

`Klik op “Bind” in plaats van “Volume”` (zit rechts van die blauwe knop bij Writable / Read-only)

![image](https://github.com/user-attachments/assets/8150efb8-b044-422d-983b-e0f067eaf51d)



Dan verandert het veld onderaan en mág je zelf het pad typen

Typ dan bijvoorbeeld:


`/home/pi/plex/config` bij Host-path

`/config` bij Container-path


Herhaal dat daarna voor:


`/home/pi/plex/tv` → `/tv`

`/home/pi/plex/movies` → `/movies`


Bij Network → kies eventueel host (voor automatische DLNA/upnp ontdekking)

Onder Env variables voeg toe:


`PUID=1000 (gebruik id in terminal om je user ID te checken)`

`PGID=1000 (zelfde als hierboven voor group)`

`VERSION=latest`

`TZ=Europe/Amsterdam (voor correcte tijdzone)`

`/tv          → /home/pi/plex/tv`

`/movies      → /home/pi/plex/movies`


Bij Network → kies eventueel host (voor automatische DLNA/upnp ontdekking)

`Onder Env variables voeg toe:`

`PUID=1000 (gebruik id in terminal om je user ID te checken)`

`PGID=1000 (zelfde als hierboven voor group)`

`VERSION=latest`

`TZ=Europe/Amsterdam (voor correcte tijdzone)`


Poorten hoef je niet in te stellen als je host-netwerk gebruikt. Anders expose je:


***

### 🟢 4. Start container en open Plex
Ga naar:


`http://<ip-van-je-raspberry>:32400/web`


Koppel je Plex account, voeg je bibliotheken toe, en streamen maar 🔥