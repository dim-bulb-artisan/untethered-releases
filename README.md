# Chatapp (test build, working name)

A chat app for Windows that runs **PC to PC**. There is no server. Messages, files and voice calls go
straight between the two PCs and are **end-to-end encrypted**.

This is an early **test build** (`voice-test-1`). It is made by one person and is not finished.
It has text chat, big file sending, and **1-to-1 voice calls**. Video, screen sharing and groups are not built yet.

## Get it

1. Download **`Chatapp.exe`** and **`SHA256.txt`** from the **Releases** page.
2. Check the file is not damaged or changed. Open PowerShell in the download folder and run:

   ```powershell
   Get-FileHash .\Chatapp.exe -Algorithm SHA256
   ```

   The long code must be the same as in `SHA256.txt` **and** the same as the one the sender
   messaged you. If it is different, do not run it.
3. Put `Chatapp.exe` in **its own folder**, for example `Documents\Chatapp`.
   The app saves your chats and your key in a `data` folder **next to the exe**.
   Do not put it on the Desktop or in Downloads with other files.

## First start

- Windows may show **"Windows protected your PC"** (SmartScreen). The file is not signed yet.
  Click **More info**, then **Run anyway**.
- Windows may ask about the **Firewall**. Choose **Private networks** (and Public if you play on a public network).
  Without this the app cannot connect to your friend.
- The app makes **your own friend ID** the first time. Nothing from anybody else is inside the exe.

## Add your friend

1. Settings > **My account** > **Copy my ID** (or **Invite link and QR code** there).
2. Send your ID to your friend. Click **Add a friend** (top of the chat list), paste their ID and press **Add friend**.
3. Open the chat. Type something to test.

## Voice call

- Click the **phone icon** in the chat header. Your friend gets a popup and a ringtone.
- Use **headphones** for the first try (no echo).
- Settings > **Voice & video**: choose microphone and speakers, test the mic meter, set a push-to-talk key.
- **Windows must allow microphone access for desktop apps:** Windows Settings > Privacy > Microphone >
  *Let desktop apps access your microphone* = On.

See **`TEST-GUIDE.md`** for a short list of things to try and what to send back.

## What is saved, what others can see

- Your chats, friends and key are saved **encrypted** in `data\main` (locked with your PC's TPM chip, or Windows DPAPI).
  This folder only works on your PC and your Windows account. **Never send it to anybody.**
- Your friend ID is public (like a phone number). The exe does not contain it.
- When two PCs connect **directly**, each side can see the other's IP address. If the router blocks a direct path, the
  traffic goes through a public relay instead and the relay cannot read it.
- The app only uses the network to talk to the friends you added (and a free public lookup service to find them).

## Remove it

Close the app and delete its folder. If you turned on "open chatapp:// links" in Settings > My account, turn it off first
(it adds one entry in the Windows registry under your user only).

## Problems?

Tell the sender what you did, what you expected, and what happened. A screenshot helps.
Do **not** send the `data` folder.
