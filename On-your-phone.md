# Use it on your phone

The app can sit on your phone's home screen like any other app. It opens full screen, with its own icon. Your data stays on your own server: the phone only shows it.

## 1. Let the phone reach your server

The app is not on the public internet, so the phone needs a private way in. The simplest is **Tailscale**, a free app that links your devices as if they were on the same home network, wherever you are.

1. Create a free Tailscale account.
2. Install Tailscale on the machine that runs Personal OS (on umbrelOS it is in the App Store) and on your phone. Sign in with the same account on both.
3. In the Tailscale admin page, turn on **MagicDNS** and **HTTPS Certificates**. This gives your server a safe `https://` address, which phones need to install the app and to receive reminders.
4. On the machine that runs the app, run the command below. Replace the number with the port your app uses (`47213` with Docker; on umbrelOS, the port of the app's address):

   ```
   tailscale serve --bg http://127.0.0.1:47213
   ```

5. The command prints an address like `https://your-machine.your-network.ts.net`. Open it on your phone, with Tailscale turned on.

Never use "Funnel" for this: it would open the app to the whole internet.

## 2. Add it to the home screen

- **iPhone:** open the address in **Safari**, tap **Share**, then **Add to Home Screen**.
- **Android:** open it in **Chrome**, then choose **Install app** (or **Add to Home screen**) from the menu.

## 3. The evening reminder (optional)

In **Settings > Activities** you can switch on a reminder: **one notification a day**, at the time you choose, and only if that day's report is not finished yet. The text is always the same and never shows a score.

- On an iPhone you need iOS 16.4 or later, and the app must be opened from the home screen icon.
- Each device switches the reminder on by itself.
- If the server was off at the chosen time, a reminder up to three hours late is still sent. Later ones are skipped.

## If it does not work

See [Something is not working](Troubleshooting).
