# Derry Simulator

![Derry Simulator](preview.jpg)

A satirical 2.5D isometric browser game set in Derry/Londonderry, Northern Ireland. Stack 20 pallets to build a bonfire — solo or in up to 8-player co-op.

## Play here
**https://derrysimulator.app**

Free, with no account needed. It runs in the browser on phones, tablets and computers.

## Features
- Solo play, or online co-op for up to 8 players with a room code
- A home of your own that is kept between games. Which one depends on where your character is from. Do it up, stash cash and gear in it, and leave a stolen car outside
- 50 achievements to keep, eight of which unlock something new to wear
- Every game ends with a front page of The Pothole Gazette about what you did, which you can save or share
- Pubs, shops, a hospital, a data centre and Maydown Meats, where you get £1 for every press of the button. You can eat the meat too, but you will wake up in Altnagelvin
- Keyboard and mouse or touch controls
- Can be installed as an app, with its own icon
- Solo Play works with no internet once the game has been opened online
- Graphics settings in the pause menu: Auto, Light, High or Ultra (Ultra adds reflections and more, and needs a strong device)
- Your scores, character, achievements and home are saved on your device

## Install it as an app
- **Android:** open the game in Chrome, then choose Install app or Add to Home screen from the menu.
- **Windows:** open it in Chrome or Edge and use the install button in the address bar.
- **iPhone and iPad:** open it in Safari, tap Share, then Add to Home Screen. Open it from there once while online so it can save itself.

## Controls

| Keyboard and mouse | Action |
|---|---|
| WASD | Move |
| Shift | Sprint and barge |
| E | Interact |
| 1 to 0 | Items (1 is always Shout) |
| Click | Use or throw what you hold |
| Space | Melee, hold to kick |
| Q | Dodge roll, or hop out of a vehicle |
| X | Drop weapon |
| R / G | Eat / drop food |
| F | Roman candle |
| H | Horn, or siren in a police vehicle |
| T | Phone |
| Tab | City map |
| M / N | Mute / music |
| V / C | PvP on or off / quick chat (co-op) |
| L | Show or hide the controls |
| P | Performance stats |
| Esc | Pause |

On a touch screen, drag with your left thumb to move and use the buttons on the right. The full list is under **Controls** on the main menu.

## Co-op will not connect on the same Wi-Fi?
If one of you is on a Windows PC, Windows may be hiding it from other devices. On your own home Wi-Fi, open **Settings > Network & internet > Wi-Fi** on the PC, open your network's properties and choose **Private network**. Leave public and shared Wi-Fi on Public.

If that does not help, turn off any VPN, or put one device on mobile data.

## Found a bug?
Pause the game, tap **Bug report**, and paste the copied text into an [issue](https://github.com/GS45634592349/Derry-Simulator/issues) with a line about what happened. Issues are public, so read it over first.

## Disclaimer
This is a satirical fan project. None of the included locations, businesses, or organisations are affiliated with, endorse, or sponsor this game. This game does not endorse violence or sectarianism.

## Privacy Policy
*Last updated: 28 December 2026*

This policy covers Derry Simulator, a free browser game made by one person (GS45634592349, "I" below).

**In short:** there are no accounts, ads or cookies in the game. Your progress is saved on your own device and I never see it. A simple counter tells me how many people visit and start a game, without identifying anyone. Co-op is optional, and it uses a few outside services that can see your IP address.

### What is saved on your device
The game saves these in your browser's storage. They are not sent to me.

- Your high score, tallest bonfire, character, strength and fitness levels, achievements, home (what is in it and any car outside), and display settings. A spare copy is kept in case the first one is damaged.
- A copy of the game itself, so Solo Play works with no internet.
- The player name you last used in co-op.
- A random ID that lets you rejoin a co-op room after a refresh. It goes when you close the tab.
- A freeze report, only if the game locks up. It says what the game was doing, any errors, your graphics settings and speed, plus your screen size and browser type. It stays on your device unless you copy it and share it yourself.

The Bug report button in the pause menu copies the same kind of details to your clipboard. Nothing is sent unless you paste it somewhere yourself.

The front page at the end of a game is made on your device, using a picture of your character. It goes nowhere unless you save or share it yourself.

The game may ask your browser not to clear this data when your device runs low on space.

To delete all of this, clear the site data for the game in your browser settings. This also deletes your progress.

### Hosting
The game is at derrysimulator.app, which is hosted on GitHub Pages. GitHub logs visitors' IP addresses for security, whether or not they have a GitHub account. I cannot see those logs. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Visitor counter
The game uses [GoatCounter](https://www.goatcounter.com) to count visits, so I can see how many people are playing. It sends a count when you open the game, and when you start a solo game, host a co-op game or join one. It does not use cookies or save anything on your device.

- **What is sent:** which of those four things happened, your screen size and, when you open the game, the page that linked you here if your browser shares it. As with any web request, GoatCounter also receives your IP address, browser type and language.
- **What I can see:** totals by day and hour, with country, language, browser, system, screen size and linking site. I cannot see your IP address or tell who you are.
- **What GoatCounter does with your IP address:** it uses it to work out your country and to avoid counting you twice, for up to 8 hours. It does not store it.
- **What is never sent:** your player name, room code, scores or anything you do in a game.

Its servers are in Finland and Germany. See the [GoatCounter privacy policy](https://www.goatcounter.com/help/privacy). If you would rather not be counted, a content blocker that blocks `goatcounter.com` stops it, and the game works the same.

### Solo Play
Solo Play does not contact any of the co-op services below.

### Co-op (optional, up to 8 players)
Opening the Host Co-op or Join Co-op screen, or an invite link, loads the PeerJS library. This normally comes from the same place as the game, and from an outside site only if that copy cannot be loaded. Hosting or joining a room then connects you to the other players. I do not run any of these services:

| Service | What it is for | What it can see |
|---|---|---|
| unpkg, or jsDelivr if unpkg fails | Backup for downloading the PeerJS library, only if the game's own copy fails | Your IP address and browser type |
| PeerJS server | Matching your room code to the host | Your IP address, the room code and connection details |
| Google STUN servers | Helping players' devices find each other | Your IP address |

Their own policies apply: [jsDelivr](https://jsdelivr.com/privacy-policy-jsdelivr-net), [PeerJS server](https://github.com/peers/peerjs-server/blob/master/PRIVACY.md) and [Google](https://policies.google.com/privacy).

Once connected, the game runs directly between players' devices over an encrypted WebRTC connection. **Other players in the room may be able to see your IP address**, so only share your room code with people you trust.

Players in the room also receive your player name, your character's appearance and levels, your home in the game, and what you do in the game, including quick chat messages. There is no voice chat and no free typing. The name is up to you, so please do not use your real one if you would rather keep it private.

### Links to other sites
The game links to GitHub and Ko-fi. Nothing is sent to them until you open a link. If you support the game, Ko-fi and its payment provider (PayPal or Stripe) handle the payment. They share some of your details with me: your display name, email address and any message, your legal name and, for card payments, the address linked to the card and limited bank details. I never see your full card number. Ko-fi explains this in [What information do supporters share?](https://help.ko-fi.com/hc/en-us/articles/360009392953-Supporting-a-Creator-Public-and-Private-Options)

### Children
The game does not ask for anyone's age or real name. Children should check with a parent or guardian before playing co-op, because of the IP address point above.

### What I hold
If you have only played the game, I hold nothing that identifies you, only the visitor totals described above. The only details I could have are ones from a Ko-fi payment or a message you chose to send, and I only use them for that. Emails to contact@derrysimulator.app are forwarded by name.com to my Gmail inbox, so both services handle them. The [Information Commissioner's Office](https://ico.org.uk/) explains your data protection rights in the UK.

### Changes
If the game changes how it handles data, I will update this policy and the date at the top.

## Contact & Takedown Requests
For enquiries, copyright, or removal requests, please contact: `contact@derrysimulator.app`

## AI Disclosure
This project was developed with AI coding assistance (including Claude) alongside manual direction, testing, and iteration.

## Copyright
© 2026 GS45634592349. All rights reserved.

This does not cover [PeerJS](https://peerjs.com) (`peerjs.min.js`), which is included under the MIT licence. Its copyright notice and licence are at the top of that file.

## Support the Project
Enjoying the game? You can support future updates by buying me a pint!

[![Buy Me a Pint](https://img.shields.io/badge/Buy%20Me%20a%20Pint-%F0%9F%8D%BA-FFDD00?style=for-the-badge)](https://ko-fi.com/derrysimulatorgame)
