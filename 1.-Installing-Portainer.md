# Stap voor stap: Portainer op een Raspberry Pi via Docker

***

### 1. Zorg dat Docker draait op je Pi

Als je dat nog niet gedaan hebt:


`curl -sSL https://get.docker.com | sh`

`sudo usermod -aG docker $USER`


Daarna even opnieuw inloggen of rebooten.


***

### 2. Maak een volume voor Portainer data


`docker volume create portainer_data`


***

### 3. Start Portainer met de juiste ARM-image


`docker run -d \`

  `-p 8000:8000 \`

  `-p 9443:9443 \`

  `--name portainer \`

  `--restart=always \`

  `-v /var/run/docker.sock:/var/run/docker.sock \`

  `-v portainer_data:/data \`

  `portainer/portainer-ce:linux-arm`


🔒 Poort 9443 is voor HTTPS toegang, dus je kunt veilig inloggen op https://<IP-van-je-raspberry>:9443.


***

### 4. Open Portainer

Ga naar je browser en typ:


`https://<IP-van-je-raspberry>:9443`


De eerste keer maak je een admin-account aan.

✅ Klaar!

Vanaf nu kun je al je containers lekker klikken en slepen via die fancy GUI. 😄