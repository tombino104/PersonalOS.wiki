# Something is not working

## I forgot my password

With Docker, run this in the project folder and follow the questions:

```
docker compose exec personal-os python -m app.cli reset-password
```

On umbrelOS there is no simple button for this yet: ask in an [issue](https://github.com/tombino104/PersonalOS/issues). As a last resort, the login page has a "start over" link, but that **erases all data**.

## The setup page asks for a code (Docker)

The code is in the file `data/setup-code.txt` in the project folder. After five wrong codes the page locks for 15 minutes.

## Saving fails with "request origin not allowed"

This happens when you open the app from an address it does not know, for example a new Tailscale address. Ask the app to accept it by adding the address to the setting `ALLOWED_ORIGINS` (see `.env.example` in the project, then restart the app).

## My phone cannot open the app

- Is Tailscale turned on, on both the phone and the machine that runs the app?
- Did you use the `https://` address printed by `tailscale serve`, and not `127.0.0.1`? That one only works on the machine itself.
- Is the app running? With Docker: `docker compose ps`.

## I cannot add it to the home screen, or no reminder arrives

Phones only allow this over **https**. See [Use it on your phone](On-your-phone). On an iPhone, open it in Safari for the first install, and for reminders open it from the home screen icon (iOS 16.4 or later).

## My steps do not appear

See the checklist in [Send your daily steps from an iPhone](Steps-from-your-iPhone): is the token copied correctly, is Tailscale on, did the shortcut run?

## A day looks wrong

Yesterday can still be corrected until the next evening. Older days are read-only on purpose. If you need to change them, restore from a backup.

## Still stuck

Open an [issue on GitHub](https://github.com/tombino104/PersonalOS/issues) and say what you did, what you expected and what you saw. Do not paste passwords or personal data.
