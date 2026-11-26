*Pick your options and get a ready setup file to copy.*

Copy one file, start it.

Most people need no server. Start on your phone, and move to a server later with a backup file. If you would like Life Is on a computer at home, read on.

Life Is on your own computer is free, with every part included. It runs in Docker, a free program that keeps Life Is and everything it needs in one tidy box.



## Before you start

1. Install **Docker Desktop** (Windows, Mac) or **Docker Engine** (Linux) from docker.com, and open it once.
2. Make a folder for Life Is, such as `Documents/lifeis`.

## Make your setup file

The whole setup is one file, `docker-compose.yml`: where your records live, and who can open it.

The [setup builder on the website](https://lifeis.living/docs/install) writes this file for you from your choices. The simplest setup, kept by Docker and open on this computer only, is:

```yaml
services:
  lifeis:
    image: ghcr.io/lconthehub/lifeis:latest
    ports: ["127.0.0.1:8020:8008"]
    volumes: [lifeis_data:/data, lifeis_keys:/keys]
    restart: unless-stopped
volumes:
  lifeis_data:
  lifeis_keys:
```

## Start it

1. Save the file above as `docker-compose.yml` in your Life Is folder.
2. Open a terminal in that folder and run `docker compose up -d`.
3. On this computer, open http://localhost:8020 and make your account.

## What the choices mean

### Where your records are kept

**Kept by Docker** is the simplest: Docker looks after two named stores. Never run `docker compose down -v`: the `-v` deletes them.

**In folders you choose** puts your records where you can see them and copy them. Pick one folder for the records and another for the keys. Keep both: one is no use without the other.

### Who can open it

**This computer only** is the safest, and the default.

**Other devices on my home network** lets a phone or tablet at home open it, at this computer's address.

**A web address of its own** adds a small web server (Caddy) that gets a certificate by itself, so Life Is opens at `https://` your address from anywhere. The address must already point at this computer, and ports 80 and 443 must reach it. Life Is is then on the public internet, behind your password. The first account is still made on this computer itself.

## Updating

Run these two in the folder with your setup file. Your records stay.

`docker compose pull`

`docker compose up -d`

Life Is saves a copy of its database by itself before each upgrade.

## What's next

[Get started](Get-started): make your account and do the three things worth doing on day one.
