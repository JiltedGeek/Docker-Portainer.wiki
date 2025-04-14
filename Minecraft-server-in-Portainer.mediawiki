# Stacks script for creating a Minecraft server as a container in Portainer


`version: "3.8"`

`services:`
  `init-minecraft-dirs:`
    `image: busybox`
    `command: >`
      `sh -c "mkdir -p /data /data/backups /data/minecraft /data/minecraft/world &&`
             `chown -R 1000:1000 /data"`
    `restart: "no"`

  `minecraft-server:`
    `image: itzg/minecraft-server:latest`
    `depends_on:`
      `- init-minecraft-dirs`
    `environment:`
      `EULA: "TRUE"`
      `VERSION: "1.21.4"`
      `TYPE: "VANILLA"`
      `ENABLE_ROLLING_LOGS: "true"`
      `TZ: "Europe/Amsterdam"`
      `SEED: "-5633977550482986697"`
      `DIFFICULTY: "normal"`
      `MODE: "survival"`
    `ports:`
      `- "25565:25565"`
    `volumes:`
      `- /data/minecraft:/data`
      `- /data/minecraft/world:/data/world  # world map op een aparte hostmap`
    `restart: unless-stopped`

`volumes:`
  `minecraft_data:`


***

# Backup of the minecrafte server every day, 7 day retention


 ### Create script in home folder calles backup-minecraft.sh 


`sudo nano backup-minecraft.sh`


### The script


`#!/bin/bash`

`# Instellingen`
`BACKUP_DIR="/home/pi/minecraft_backups"`
`WORLD_DIR="/home/pi/minecraft_data/world"`
`DATE=$(date +'%Y-%m-%d')`
`BACKUP_FILE="$BACKUP_DIR/world-$DATE.tar.gz"`

`# Backup directory aanmaken als die nog niet bestaat`
`mkdir -p "$BACKUP_DIR"`

`# Compressie van de wereldmap`
`tar -czf "$BACKUP_FILE" "$WORLD_DIR"`

`# Alleen de 7 meest recente backups behouden`
`ls -tp "$BACKUP_DIR"/*.tar.gz | grep -v '/$' | tail -n +8 | xargs -r rm --`

`echo "Backup voltooid: $BACKUP_FILE"`


### Make the script executable


`chmod +x backup-minecraft.sh`


***

Schedule the script for everyday at 3:00 (AM) and 7 days a week (removes the first when the 8th is created)

