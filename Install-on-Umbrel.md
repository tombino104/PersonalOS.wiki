# Install on umbrelOS

[umbrelOS](https://umbrel.com) is a home server system. Personal OS is available through a **community app store**, which is a list of extra apps you add by hand.

## Steps

1. Open your umbrelOS home screen and go to the **App Store**.
2. Click the menu at the top right and choose **Community App Stores**.
3. Add this address:

   ```
   https://github.com/tombino104/personalos-umbrel-store
   ```

4. The store now appears in the list. Open it and install **Personal OS**.
5. Open Personal OS from your umbrelOS home screen. umbrelOS asks for your umbrelOS password first. That is normal: it is the first lock.
6. A few welcome screens follow. The last one asks you to create your account: a name and a password, typed twice. No other code is needed.

That is it. Go on with [your first steps](First-steps).

## Updating

When a new version is out, umbrelOS shows an update for the app, like for any other app. Your data is never deleted by an update.

## Where your data is

Everything is saved in one folder, which you can see in the umbrelOS Files app:

```
Apps / tombino104-personal-os / data
```

A backup is just a copy of this folder. The app also makes a backup for you every night. See [Backups and your data](Backups-and-your-data).

## Two logins?

Yes: umbrelOS has its own login in front, and Personal OS has its own login behind it. It is a bit more typing, but it means your personal data is behind two doors.

## Using it away from home

Install the **Tailscale** app from the umbrelOS App Store, install Tailscale on your phone too, and sign in with the same account on both. Then follow [Use it on your phone](On-your-phone).
