# Send your daily steps from an iPhone

The **Health** plugin shows one number a day: your steps. It is a mirror next to your habits. It never enters your scores and never ticks a habit for you.

Apple Health keeps its data only on the iPhone, so the phone has to send the number. You can do it for free with the **Shortcuts** app that is already on your iPhone. No other app is needed.

> **Known problem on umbrelOS:** the umbrelOS login stands in front of the app and a shortcut cannot sign in, so the phone is stopped before it reaches Personal OS. Until this is solved, sending steps works only if the app is reached without the umbrelOS login (for example with Docker on your own machine).
>
> These steps have not been tested on every iPhone and iOS version. Button names may differ a little. If something does not match, open an issue and say what you see.

## 1. In Personal OS

1. Turn on the plugin in **Settings > Plugins**, then open **More > Health**.
2. In the card **Connect your phone**, type a name such as "iPhone" and press **Create token**.
3. **Copy the token right away.** It is shown only once. The card also shows the address to send to, which ends with `/api/v1/ingest/health`.

The token can only write steps. It cannot read anything, and it works for this plugin alone. You can revoke it from the same page at any time.

Use the same `https://` address you use to open the app on your phone (see [Use it on your phone](On-your-phone)).

## 2. In Shortcuts on your iPhone

1. Open **Shortcuts**, go to **Shortcuts** and tap **+** to make a new one. Call it "Steps".
2. Add **Find Health Samples**. Set Type to **Steps** and Start Date to **is today**.
3. Add **Calculate Statistics** and choose **Sum**.
4. Add **Get Contents of URL** and set it up:
   - URL: the address copied from the app.
   - Method: **POST**.
   - Headers: name `Authorization`, value `Bearer ` (with a space) followed by your token.
   - Request Body: **JSON**. Add a field of type **Number** called `steps`, and as its value pick the result of Calculate Statistics.
5. Tap **play** once. iOS asks permission to read your Steps and to send data to the address. Allow both.
6. Go back to **More > Health**. You should see today with your number.

## 3. Make it run every evening

1. In Shortcuts open **Automation**, tap **+** and choose **Time of Day**.
2. Pick a time between **11:00 pm and 11:45 pm**, every day. The shortcut sends today's steps, so it must run before midnight.
3. Choose your "Steps" shortcut and set it to **Run Immediately**, so it does not ask each time.

## Good to know

- **The highest number wins.** If a day is sent twice, the app keeps the larger count, so sending again is harmless.
- **Tailscale must be on** when the shortcut runs, or the phone cannot reach the app.
- **Check the number.** If you also wear an Apple Watch, steps can be counted twice. Compare with the Health app. If it is too high, filter by device in the "Find Health Samples" action.
- **A day without data stays empty.** It is never shown as zero.
- Steps are stored in your database, so they are part of your backups and your export. They are never sent anywhere else.
