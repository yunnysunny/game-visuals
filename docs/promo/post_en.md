# Kodi can be a retro gaming frontend too: Game Visuals, an open-source add-on

## How I got here

Classic arcade games are a childhood memory for those of us born in the 80s. Mobile games own the mass market now, but as a middle-aged guy, arcade games are still what pulls me in. I have a Phicomm N1 TV box. It is easy to flash, and once flashed it can become a TV box, a Linux server, an OpenWrt side router, an arcade emulator and more. It has another advantage: it can boot an operating system from USB, so switching between several systems is easy. It has a weakness as well: USB power is unstable, and sometimes I had to add external power just to get it to boot from USB. That goes along with a flawed circuit design. On a muggy summer afternoon my N1 suddenly went black and lost power in the middle of a video. I did get it running again, but its USB ports no longer supplied any power at all; when I plugged in a mouse to test, even the mouse's light stayed off. Two things were lucky, though: with the USB port connected to a PC, the box could still be flashed; and with a powered USB hub plugged in, devices on the hub would work, although that trick did not help with booting an external operating system from USB.

Until then I had been using the N1 as a dual-system box, TV system plus EmuELEC: the TV system lived on the internal flash and EmuELEC booted from USB. Now I had well and truly cut off one of my own arms. Later I stumbled on a community-made dual-system image for the N1 that flashes both the TV system and CoreELEC to the internal storage and switches between them with a built-in app. I figured that since EmuELEC is built on CoreELEC, I could install CoreELEC and turn it into a gaming system with a few tweaks.

That turned out to be naive. EmuELEC is an OS image built from heavily modified CoreELEC source, and getting the same result on an installed CoreELEC is simply not possible, because once CoreELEC is installed its system files are read-only and cannot be changed.

CoreELEC did leave me one thing to hold on to: its built-in RetroPlayer can run game ROMs through emulator add-ons. But the game UI that comes with it is very basic. It only shows file names; game titles, covers and descriptions are not displayed at all. On top of that it performs badly: if a folder holds a lot of ROM files, it freezes for a while before the file list loads. All in all, a frustrating experience.

At first I did not want to build anything myself. Surely someone in the community had the same need. I searched for a long time and found nothing that was up to the job. Only then did the idea come: if all else fails, write one myself. After some thought I named it **Game Visuals**. After a good deal of reading I finally had a working add-on. At first it looked like this:

![list.png (960×485)](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.8.0/resources/screenshots/list.png)

Pretty bare, and a long way behind a classic game frontend like EmulationStation. But it was practical: it reads the `gamelist.xml` already sitting in your ROM folder and shows the covers, screenshots and descriptions, so the ROM folder you used in EmuELEC can be brought over and parsed as it is.

![view_modes.png (854×430)](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.8.0/resources/screenshots/view_modes.png)

Recently AI has been shining. It is not only good at coding; it can now produce impressive UI designs too. That reminded me of my game-visuals, so I had an AI redesign it, and I think the result looks pretty good. Along the way it also added trailer video playback, so there is not much of a gap left between it and EmulationStation. First comes the platform selection screen. It thoughtfully sorts the platforms into four categories: arcade, console, handheld and computer. When you select a platform, it plays a random trailer or shows a cover image from one of the games in that platform's folder.

![Platform screen](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/en/images/user-manual/platform-shelf.jpg)

Opening a platform shows the list of its games. The list comes in four layouts for you to choose from:

- **A: Classic two-column** – list on the left; trailer, cover and description on the right.

  ![Layout A](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/en/images/user-manual/layout-a.jpg)

- **B: Immersive hero** – the screenshot fills the background, with a cover carousel at the bottom. Good on a TV.

  ![Layout B](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/en/images/user-manual/layout-b.jpg)

- **C: Poster wall** – seven covers per row. Looks best in folders with complete cover art.

  ![Layout C](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/en/images/user-manual/layout-c.jpg)

- **D: Retro TV** – trailers play inside an old TV with scanlines, and the game list is styled as cartridges.

  ![Layout D](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/en/images/user-manual/layout-d.jpg)

If you do not like the custom screens, you can switch back to the Kodi default list and keep using your skin's own views.

The new version also adds a separate game details screen. Hold the A button on a gamepad (on a PC, right-click) to bring up the details of a single game: cover, year, genre, developer, players, rating and description on one page. If the game has a trailer it plays automatically, and you can watch it full screen.

![Game details](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/en/images/user-manual/detail-trailer.jpg)


## Limitations

- The add-on has **no built-in scraper**. Covers, descriptions and trailers have to be generated on a PC first with a tool such as [Skraper](https://www.skraper.net/), then copied into the ROM folder together with `gamelist.xml`. [Here is a step-by-step guide with screenshots](https://github.com/yunnysunny/game-visuals/blob/main/docs/wiki/en/gamelist-usage.md).
- Games run in Kodi's built-in RetroPlayer, so which platforms you can play and how smoothly they run depend on the emulator cores Kodi provides and on your device's performance.
- Kodi 19 or later is required. I mainly use and test it on Kodi 21 for Windows.

## Installation

1. Download the latest `plugin.video.game-visuals-x.y.z.zip` from [GitHub Releases](https://github.com/yunnysunny/game-visuals/releases) (currently v0.9.1).
2. In Kodi, turn on "Unknown sources" under **Settings → System → Add-ons**.
3. Go to **Add-ons → Install from zip file** and select the zip you just downloaded.
4. Open **Add-ons → Video add-ons → Game Visuals**, choose "Add games..." and point it at your ROM folder.

The first time you start a game for a platform, Kodi asks you to install a matching emulator core; pick one as prompted. See the [user manual](https://github.com/yunnysunny/game-visuals/blob/main/docs/wiki/en/user-manual.md) for more details.

## Links

- Project: <https://github.com/yunnysunny/game-visuals>
- License: MIT

The add-on is still being updated. Next I plan to add a default ROM base path and a customizable information panel. If you run into problems, or want a particular layout or a logo for some platform, you are welcome to open an issue on GitHub. If you find it useful, a star is the best support.
