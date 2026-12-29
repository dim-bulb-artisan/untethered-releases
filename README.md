# Untethered (test version)

A chat app for Windows 10 and 11. It connects **PC to PC**. We run no server that keeps your chats.
Everything is **end-to-end encrypted**: your internet provider and the helper servers cannot read it.

It has private chats, big files, voice and video calls, screen sharing, and groups with channels and voice rooms.
(It was called **Chatapp** before. It is the same app, and your old chats move along.)

This is a **test version** made by one person. Some things will go wrong. Please tell me when they do.

## 1. Get it

1. Download **`Untethered.exe`** from the **Releases** page.
2. Check that it is the right file. Open PowerShell in the download folder and run:

   ```powershell
   Get-FileHash .\Untethered.exe -Algorithm SHA256
   ```

   The long code must be the same as the one I sent you. If it is different, do not start it.

Windows may say **"Windows protected your PC"**, because the app has no paid signature. Click **More info**, then **Run anyway**.
**Windows 11 only:** if "Smart App Control" is on, Windows may block the app and show no such button. Tell me first, and do not turn anything off.

## 2. You have the old Chatapp already

1. In the old app: Settings > **Backup** > make a backup. Remember its password.
   (The backup holds your friend ID, friends and private chats. It does **not** hold groups.)
2. Close the old app.
3. Put `Untethered.exe` **into the same folder as the old `Chatapp.exe`** and start it there.
4. Click **Install**. The next page says **Your chats were found**. Look at the folder there, and click **Install** again.
   If it does not find them, click **Choose the old folder**.

Your chats are copied and checked first. Only then the old folder is switched off. You keep your friend ID.
After that, use only Untethered. If you start the old app by mistake, it says **"Chatapp is already running"**.
It is not running: your chats have moved, and the old app may not open them any more. Click OK.

## 3. You are new

1. Start `Untethered.exe` and click **Install**. You can choose another folder there.
2. On the page **Your chats**, click **I am new**. The app makes your own friend ID.
3. If Windows asks about the **Firewall**, choose **Private networks**.

## 4. Add a friend

1. Settings > **My account** > **Copy my ID**, and send it to your friend.
2. Click **Add a friend**, paste the ID of your friend, and click **Add friend**.
3. **Both** have to add or accept each other. Then the two PCs can connect directly.

## Good to know

- **Updates:** the app looks for a new version once a day and asks before it installs anything. You can switch that off in
  Settings > About. It takes only updates that carry my signature.
- **Same version for everybody.** An old Chatapp cannot do everything with this version, and it cannot read new invite links.
- **Your friends have to be online.** A message to somebody who is offline waits on your PC and goes out when both are online.
- **Limits:** 20 people in a group, 8 in a voice room.
- **IP address:** only **friends** (both of you added each other) connect directly, so only they can see your IP address.
  With everybody else, also in a group, the connection goes over a relay server.
- **The helper servers** belong to the company n0. They help PCs find each other and pass packets on when there is no direct way.
  They can see your IP address, your ID and when you are online. They **cannot** read messages, files, calls or names.
- **A relay is slow.** If a call says **Relay**, video and screen sharing look worse.
- **Never send your `data` folder to anybody**, not even to me.

## Remove it

Windows Settings > Apps > Untethered > Uninstall. It asks whether your chats go, too.

## Something went wrong?

Tell me: what you did, what you expected, what happened, and the time. A screenshot helps.
What to test: **`TEST-GUIDE.md`**.
