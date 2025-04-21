version: "3.8"

```
version: "3.8"

services:
  duplicati:
    image: linuxserver/duplicati
    container_name: duplicati
    environment:
      - PUID=1000                     # Pas dit aan naar je gebruikers-ID
      - PGID=1000                     # Pas dit aan naar je groeps-ID
      - TZ=Europe/Amsterdam
      - SETTINGS_ENCRYPTION_KEY=Trustno1   # ← zelf kiezen en veilig bewaren
      - DUPLICATI__WEBSERVICE_PASSWORD=Trustno1 # <ui password>
    volumes:
      - /volume1/docker/duplicati/config:/config           # Config en database
      - /volume1/docker/duplicati/backups:/backups         # (optioneel) opslag lokaal

    ports:
      - 8200:8200
    restart: unless-stopped
```
