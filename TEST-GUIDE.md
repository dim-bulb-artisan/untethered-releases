# Test guide: voice call (about 20-30 minutes)

Thank you for testing. You do not need to be an expert. Write down what you see or hear, short and simple is fine.

**Before you start:** both people use the **same build** (`voice-test-1`, same SHA-256). Both use **headphones** for tests 1-6.
Both have added each other (see README). Tell each other when you are ready.

## Tests

1. **Ring and answer.** Person A clicks the phone icon. Does B see a popup and hear a ringtone? B clicks Accept.
   Does it connect? How many seconds until you can talk?
2. **Sound quality.** Talk for 1 minute. Can you hear each other clearly? Any robot voice, cutting out, crackle?
3. **Direct or Relay.** Look at the call bar. It says **Direct** or **Relay** and shows a delay in ms. Write both words and numbers
   (both sides).
4. **Delay (feel).** Count "1, 2, 3" back and forth. Rate: **1** = like a phone call, **2** = small delay, **3** = clear lag (talking over each other),
   **4** = very bad. Also try a quick clap or desk tap: B says "tap" when B hears it. How long did it take (guess: half a second? one second?).
5. **Mute and deafen.** Click the mic and headphone buttons. Does the other side notice? Does the button show the right state?
6. **Hang up.** A hangs up, then call again and B hangs up. Is the chat line right ("Call, 2 min")? Does the other side stop at once?
7. **Decline and missed.** A calls, B clicks Decline. Then A calls and B does nothing for 45 seconds. What do both sides see in the chat?
8. **Chat during a call.** Send a text and a small file while you talk. Does the voice stay smooth?
9. **Push-to-talk.** Settings > Voice & video: turn on push-to-talk, set a key (a mouse side button or F-key is good), start a call.
   Does your voice only go out while you hold the key? Is the end of the sentence cut? The key still types elsewhere: that is normal.
10. **Speakers (optional).** One side takes off headphones and uses speakers. Is there **echo** (do you hear yourself)? Try Settings >
    Voice & video > echo setting Low / Medium / High. Write which is best.
11. **Longer call (optional).** Stay in the call 10-20 minutes. Does it cut out or get slower?
12. **While gaming (optional).** Only with a normal game (not a game with strict anti-cheat on the first try). Start a call, play 5 minutes.
    Any FPS drop or voice problem?

## What to send back

Copy this and fill it in (both people):

```
Windows version:
Internet (home wifi / mobile data / name of ISP):
Headphones / speakers / Bluetooth:
Test 1 ring + connect time:
Test 2 sound quality:
Test 3 Direct or Relay, ms:
Test 4 delay rating 1-4, tap delay:
Test 5 mute / deafen:
Test 6 hang up:
Test 7 decline / missed:
Test 8 chat during call:
Test 9 push-to-talk:
Test 10 echo (Low / Medium / High):
Test 11 long call:
Test 12 game:
Anything strange, crash or error text (screenshot):
```

Do **not** send the `data` folder or any file from it.
