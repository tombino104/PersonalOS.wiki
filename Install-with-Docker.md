# Install with Docker

Docker is a free tool that runs apps in a tidy box. If you have a computer, a Raspberry Pi or a server with Docker installed, this is the way.

## You need

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose (it comes with Docker Desktop).
- Git, to download the project (or download the files from GitHub as a zip).

## Steps

1. Download the project:

   ```
   git clone https://github.com/tombino104/PersonalOS.git
   cd PersonalOS
   ```

2. Start it:

   ```
   docker compose up -d --build
   ```

   The first time this takes a few minutes, because it builds the app.

3. Open this address in your browser:

   ```
   http://127.0.0.1:47213
   ```

4. The first page asks for a **one-time setup code**. It is a small safety lock so nobody else can create your account. You find the code in the file `data/setup-code.txt` inside the project folder.
5. Enter the code. A few welcome screens follow and end with the creation of your account: a name and a password, typed twice.

Go on with [your first steps](First-steps).

## Good to know

- The app listens only on the machine it runs on (`127.0.0.1`). To open it from your phone, use a private network such as Tailscale. See [Use it on your phone](On-your-phone).
- Your data is in the `data` folder inside the project. A backup is a copy of that folder.
- The app restarts by itself after a reboot.
- To change the port, set `HOST_PORT` (for example `HOST_PORT=8080 docker compose up -d`).

## Updating

```
git pull
docker compose up -d --build
```

Your data stays in the `data` folder and is never deleted by an update.

## Ready-made image

If you prefer not to build it, there is a ready image for normal computers and for Raspberry Pi: `ghcr.io/tombino104/personalos`.
