version: "3.8"
services:
  dashy:
    image: lissy93/dashy:latest
    container_name: dashy
    ports:
      - "8080:8080"  # Dashy draait standaard op 8080
    volumes:
      - dashy_data:/app/user-data
    restart: unless-stopped

volumes:
  dashy_data: