<p align="center"><img src="media/banner.png" alt="Obzor, one calm home screen for Google TV and Android TV. Coming Q1 2027." width="100%"></p>

<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.cs.md">Čeština</a></p>

Obzor replaces the home screen on your TV with a single page: what you are watching in Plex, your apps, and how your home server is doing. No ads, no recommendations you didn't ask for, no menus to get lost in.

**It comes out in the first quarter of 2027.** Until then, this is the waiting room. There is nothing to download yet. You can read what is already done, check whether your TV will work, and get a ping when it's ready.

> **Want to know when it's out?** Click **Watch → Custom → Releases** at the top of this page. GitHub will email you the day the first public version appears.

## What it looks like

<img src="media/home.png" alt="Home screen with a featured film, a Continue watching button and a row of apps" width="100%">

<p align="center"><a href="media/obzor.mp4?raw=true"><b>Download the one-minute video</b></a> (4 MB)</p>

| Rows from your library | Details, without leaving the screen |
|---|---|
| <img src="media/rows.png" alt="Rows of posters"> | <img src="media/details.png" alt="Side panel with film details, cast and playback options"> |

<sub>Screenshots from my own TV. The video and the Obzor Studio pictures use made-up films and apps. Film artwork and app logos belong to their owners.</sub>

## What it does

**Your films first**
- Continue watching, recently added films and shows, picks for tonight, top rated, and films under an hour and a half
- Hold OK on any title for the plot, cast, ratings, picture and sound quality, and what time it would end if you started now
- Search your library by typing or by voice

**One screen, one remote**
- Everything works with the arrows, OK and Back
- Your apps sit in a dock you can reorder right on the TV
- Accent colours follow the film on screen

**Your home server at a glance**
- Synology NAS storage, processor and memory, plus active downloads
- If something goes offline, Obzor says so instead of showing old numbers

<img src="media/status.png" alt="Recently added shows and a row with NAS, Plex and network status" width="100%">

**A screensaver worth leaving on**
- Slow pictures from your library, a wall of posters, or a large clock
- Dims itself at night

<img src="media/screensaver.png" alt="Screensaver with a landscape from a film, its title and a large clock" width="100%">

## Make it yours with Obzor Studio

<img src="media/studio.gif" alt="Obzor Studio in a browser. Clicking a look on the left changes the TV preview on the right" width="100%">

Your TV hosts its own editor. Open its address on a computer or phone in the same network, type the code from the TV, and start changing things. Nothing to install.

- 15 ready-made looks and more than 130 options: colours, type, layout, tile shapes, animations, snow, sounds, even your own CSS
- See the real TV screen in the browser, live, while you edit
- Share a look with a friend as a short code or a file

<img src="media/looks.png" alt="Six different looks: Cinema, Paper, Neon, Christmas, Noir and Ocean" width="100%">

## Will it work on my TV?

Obzor needs **Google TV or Android TV with Android 6.0 or newer**.

| | |
|---|---|
| **Should work** | TVs with Google TV or Android TV, for example from Sony, TCL, Philips, Xiaomi and Hisense. Boxes and sticks such as Google TV Streamer, Chromecast with Google TV, NVIDIA Shield TV and Xiaomi TV Box. |
| **Won't work** | Samsung (Tizen), LG (webOS), Roku, Apple TV, Hisense with VIDAA, Amazon Fire TV with Vega OS. These don't run Android TV apps. |

So far it has been tested on one 4K TV, so treat the first row as an expectation, not a promise. [Full compatibility list and how to check your TV](COMPATIBILITY.md)

You also need a **Plex Media Server** and the Plex app on your TV. A **Synology NAS** is optional.

## Release notes

Obzor is in private development and already runs on a real TV. The latest development version is **1.5.2**. Recent versions added the live TV view, English and moving effects. [Read all release notes](CHANGELOG.md)

## Questions

**How much will it cost?** Not decided yet. It will be announced here.

**Which languages?** English and Czech.

**Does it send my data anywhere?** Obzor has no ads and no analytics. It talks to Plex, to your NAS if you connect one, and to Open-Meteo for the weather. Sign-in details stay encrypted on your TV.

**Does it play the films itself?** No. Playback opens in the Plex app.

**Can I go back to the original home screen?** Yes. Obzor is a normal app, so you can turn it off or uninstall it.

## Have an idea, or an unusual TV?

[Tell me about your TV or your idea](../../issues/new/choose). It helps decide what gets tested first.

<sub>Obzor is an independent project. It is not made, endorsed or supported by Plex, Synology or Google. Their names and trademarks belong to their owners.</sub>
