# Will Obzor work on my TV?

**English** | [Čeština](COMPATIBILITY.cs.md)

## What you need

| | |
|---|---|
| **System** | Google TV or Android TV, Android 6.0 or newer |
| **Plex** | A Plex Media Server, and the Plex app installed on the TV |
| **NAS** | Optional. Synology with DSM, for storage, load and downloads |
| **Network** | TV, server and NAS in the same home network is best. Plex also works remotely. |
| **Resolution** | Full HD or 4K |

For the live TV view in Obzor Studio, Android 8.0 or newer is recommended. Older versions use a slower method.

## Tested

| Device | Result |
|---|---|
| One 4K Google TV | Works. This is the TV Obzor is being built on. |

The list will grow before release.

## Should work, not tested yet

These run Google TV or Android TV, so there is no known reason why they shouldn't work.

- **TVs:** Sony, TCL, Philips, Xiaomi, Hisense and other brands, as long as the model has Google TV or Android TV
- **Boxes and sticks:** Google TV Streamer, Chromecast with Google TV, NVIDIA Shield TV, Xiaomi TV Box and TV Stick, Walmart onn. boxes
- **Projectors** with Google TV

The same brand can sell TVs with different systems. Hisense, for example, uses Google TV on some models and VIDAA on others, so check the model rather than the brand.

## Won't work

| Device | System |
|---|---|
| Samsung | Tizen |
| LG | webOS |
| Hisense, some models | VIDAA |
| Roku and TVs with Roku | Roku OS |
| Apple TV | tvOS |
| Newer Amazon Fire TV sticks | Vega OS |

Older Amazon Fire TV devices are based on Android. Obzor has not been tested on them and support is not planned.

## How to check your TV

1. Open **Settings → System → About** on the TV.
2. Look for **Android TV OS version** or **Android version**. It should be 6 or higher.
3. No such item? Then your TV most likely runs a different system.

A quicker hint: if your TV has the Google Play Store, it is a good sign.

## Home button

Some TVs don't let you change the home screen in settings. Obzor has an optional service that makes the Home button open it anyway. How well this works can differ between brands.

## Your TV isn't here?

[Tell me about it](../../issues/new?template=tv.yml). It helps decide what gets tested first.
