# 500 — TV edition

The 500 card game for phones, plus a TV table view.

- **Phones:** https://mitchellvr.github.io/five-hundred-tv/ — each player holds their own hand.
- **TV:** the LG TV app (`com.mitchellvr.fivehundred`, v2.0.2) hosts the table. Everyone scans the QR code on the TV to join. The TV shows the scores, bids and the cards played, never anyone's hand.
- **Trick review:** 🔍 Tricks on a phone, or 🔍 Review tricks on the TV, shows every trick of the current hand (Trick 1, 2, 3 …): who led, what each person played, who won it.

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
`tv/add_review.py` is the script that added trick review to the original game's index.html.
