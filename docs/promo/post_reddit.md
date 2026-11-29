<!--
Reddit 精简版（完整译文见 post_en.md）。本段注释是发帖说明，不要贴到 Reddit。

标题（任选其一）：
  1. I made a Kodi add-on that turns your ROM folder into a game gallery (covers, trailers, 4 layouts)
  2. Game Visuals: a game browser for Kodi's RetroPlayer that reads your existing gamelist.xml
  3. Kodi's built-in game browser only shows file names, so I wrote an add-on with covers and trailers

图片：Reddit 文字帖不渲染 Markdown 外链图片。正文里的 [IMAGE n] 是占位符，
在网页版富文本编辑器里删掉占位符，在原位置上传对应文件（都在仓库里）：
  [IMAGE 1] docs/wiki/en/images/user-manual/platform-shelf.jpg
  [IMAGE 2] docs/wiki/en/images/user-manual/layout-a.jpg
  [IMAGE 3] docs/wiki/en/images/user-manual/layout-b.jpg
  [IMAGE 4] docs/wiki/en/images/user-manual/layout-c.jpg
  [IMAGE 5] docs/wiki/en/images/user-manual/layout-d.jpg
  [IMAGE 6] docs/wiki/en/images/user-manual/detail-trailer.jpg
有录屏或 GIF 的话，用它替换 [IMAGE 1]，效果最好。
-->

I run CoreELEC on an old Phicomm N1 TV box. Kodi's RetroPlayer can already run ROMs there, but the built-in game browser only shows file names: no titles, no covers, no descriptions, and big folders take a long time to load. I couldn't find an add-on that fixed this, so I wrote one: **Game Visuals**.

It reads the `gamelist.xml` files already sitting in your ROM folders (the EmulationStation / RecalBox format), shows the artwork, metadata and trailers, and launches the game with RetroPlayer. If you have a ROM folder from EmuELEC or ES-DE, you can point the add-on at it as it is.

[IMAGE 1]

**Platform screen**

Platforms are shown as cards with logo, game count and description, grouped into arcade, console, handheld and computer. Stay on a platform and it plays a random trailer from that platform.

**Four browse layouts**

Trailers start automatically when a game stays selected for a moment.

- **A: Classic two-column** – list on the left; trailer, cover and description on the right.

[IMAGE 2]

- **B: Immersive hero** – full-screen screenshot with a cover carousel at the bottom.

[IMAGE 3]

- **C: Poster wall** – seven covers per row.

[IMAGE 4]

- **D: Retro TV** – trailers play inside an old CRT with scanlines; the game list looks like cartridges.

[IMAGE 5]

You can also keep your skin's own views with the "Kodi default list" option.

**Game details screen**

Press X or hold A on a gamepad (`I` or `C` on a keyboard) to see cover, year, genre, developer, players, rating and description on one page, with the trailer playing.

[IMAGE 6]

**Limitations**

- No built-in scraper. Generate `gamelist.xml` and the media on a PC with a tool such as Skraper, then copy them next to your ROMs. [Guide](https://github.com/yunnysunny/game-visuals/blob/main/docs/wiki/en/gamelist-usage.md).
- Games run in RetroPlayer, so platform support and performance depend on the cores Kodi offers and on your device.
- Needs Kodi 19 or later. I mostly test on Kodi 21 for Windows.

**Install**

Download the zip from [GitHub Releases](https://github.com/yunnysunny/game-visuals/releases) and use **Add-ons → Install from zip file**. Then open **Video add-ons → Game Visuals** and choose "Add games...". Details are in the [user manual](https://github.com/yunnysunny/game-visuals/blob/main/docs/wiki/en/user-manual.md).

Source (MIT): https://github.com/yunnysunny/game-visuals

The first version was a plain Kodi list. The current layouts were redesigned with help from an AI tool. Feedback, bug reports and requests for layouts or missing platform logos are welcome.
