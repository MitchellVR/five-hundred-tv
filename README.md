# 500 — TV edition

The 500 card game for phones, plus a TV table view.

- **Phones:** https://mitchellvr.github.io/five-hundred-tv/ — each player holds their own hand.
- **TV:** the LG TV app (`com.mitchellvr.fivehundred`, v2.13.0) hosts the table. Everyone scans the QR code on the TV to join. The TV shows the scores, bids and the cards played, never anyone's hand.
- **Review:** 🔍 Review on a phone or the TV opens it on every screen at once (TV and all phones) and shows every trick of the current hand (Trick 1, 2, 3 …): who led, what each person played, who won it.
- **Turn off the TV:** press **📱 Turn off TV** on the TV (bottom bar or ☰ Menu), or just switch the TV off mid-game. That phone runs the game from then on, everyone else reconnects to it, and the TV can be turned off.
- **Changing the host:** on a phone, ☰ Menu → **Ask to be the host**. The host (the TV or a phone) gets a big Yes / No. On yes, the game moves to that phone and everyone stays at the table.
- **Someone leaves:** 8 seconds after a phone goes quiet, the computer plays that hand. When the person comes back to the game link, they get their seat back.
- **Host leaves:** another player's phone picks up the table by itself within about 8 seconds, and everyone reconnects to it.
- **Learn to play:** ☰ Menu or the home screen → 🎓 Learn to play: 23 short pages with tabs (Goal, Cards, Bidding, Blind, Play, Scoring, Tips), sample hands and beginner cues.
- **Your turn:** your whole screen glows gold.

The original game at https://github.com/MitchellVR/five-hundred is unchanged.

## Rebuilding the TV app after changing index.html
From this folder:
```
python tv/build_tv.py index.html tv/app/index.html
```
Then copy `peerjs.min.js` (https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js) and `qrcode.js` (https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.js) into `tv/app`, raise the version in `tv/app/appinfo.json`, and run:
```
ares-package tv/app
ares-install --device "LG Home" com.mitchellvr.fivehundred_<version>_all.ipk
```
The `tv/add_*.py` scripts are the changes made to the original game's index.html; `tv/chain.sh` applies them in order and builds the TV app's page.
