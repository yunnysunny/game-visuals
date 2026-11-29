# Kodi 也能当复古游戏前端：开源插件 Game Visuals（游戏画廊）

## 改造历程
经典街机游戏是 80 后一代的童年回忆，现在虽然手游取代了大众游戏市场，但是作为一个“中登”最吸引人的还是街机游戏。我手里有一个 N1 机顶盒，它刷机方便，刷完后可以将其轻松转变为电视机顶盒、Linux 服务器、openwrt 旁路由、街机模拟器等。况且它还有一个优势，通过 USB 就可以启动操作系统，这样可以轻松切换多个系统。不过它也有弱点，USB 供电不稳定，有时候为了让 USB 能启动系统，不得不给 USB 外加电源。与此对应的是其有缺陷的电路设计，在一个闷热的夏天的下午，我的 N1 在视频播放的过程中突然黑屏掉电了，虽然我最终将其重新启动起来了，但是发现它的 USB 完全没有供电了，插入鼠标测试后鼠标的灯都不亮了。不过还有两个不幸中的万幸：通过将 USB 口连接到电脑，其还可以进行刷机；在 USB 口上插入 USB Hub，并给其供电可以让 Hub 上的设备工作，但是不能将此招用于 USB 启动外置操作系统。

我之前是将 N1 作为电视机顶盒 + EmuELEC 双系统来用的，闪存中刷入的是电视系统，然后通过 USB 启动 EmuELEC 系统。现在好了彻底自断一臂了。后来我无意中发现了一个网友自制的 N1 双系统，可以将电视系统和 CoreELEC 同时刷入到闪存中，然后通过内置程序进行切换。我心想 EmuELEC 就是基于 CoreELEC 研发的，我装个 CoreELEC 应该稍加改造就能变成游戏系统吧。

后来发现我把这个事情想简单了，EmuELEC 是将 CoreELEC 的源码做了大量修改后打出来的操作系统镜像，单纯想在安装好的 CoreELEC 上做出来跟其一样的效果是不可能的，因为 CoreELEC 系统安装完后系统文件根本就是只读的，不让改。

不过 CoreELEC 还给我留了点念想，其系统中自带的 RetroPlayer 可以通过模拟器插件来运行游戏 ROM 。不过它自带的游戏 UI 相当简陋，只能显示出来文件名，至于游戏名称、封面、简介都不能显示出来，更不用说其性能很拉胯，如果一个目录下有大量的 ROM 文件，其会卡死一段时间才能加载出来文件列表，总之非常糟心。

我一开始还不想自己折腾，想着社区里面肯定有跟我一样的需求，结果找了半天没有找到一个能打的。最后我才冒出来一个想法，实在不行自己开发一个吧，斟酌再三后我给他起名 **Game Visuals（游戏画廊）**。经过一番资料查询，我终于做出来了一个可用的插件出来。一开始它长这样:

![list.png (960×485)](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.8.0/resources/screenshots/list.png)

确实简陋了些，比起 EmulationStation 这种经典游戏前端，逊色了不少。但是功能还是挺人性化的，读取 ROM 目录里现成的 `gamelist.xml`，把封面、截图、简介都展示出来，直接将你在 EmuELEC 中用的 ROM 目录拿过来就能解析。

![view_modes.png (854×430)](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.8.0/resources/screenshots/view_modes.png)

最近一些时日，AI 大放异彩，其不光在编码领域大展身手了，在 UI 设计这块也能出惊艳的设计稿了，然后我就想起来我的 game-visual 了，于是让 AI 重新设计了一版，我看还挺好看。顺便它还帮我加上了游戏片花视频播放的功能，这下子跟 EmulationStation 已经没啥差距了。首先是游戏平台选择界面，它细心的将游戏平台分为街机、家用机、掌机、电脑四类，选择每一个平台时，随机播放该平台目录下的某一个游戏的片花或者封面图。

![平台展示界面](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/zh/images/user-manual/platform-shelf.jpg)

点击进入某个游戏平台后展示该平台下的游戏列表，这个列表做了四种布局，供你选择

- **A：经典双栏**——左边列表，右边片花、封面和简介。

  ![布局 A](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/zh/images/user-manual/layout-a.jpg)

- **B：沉浸式大图**——截图铺满背景，底部封面轮播，适合放在电视上。

  ![布局 B](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/zh/images/user-manual/layout-b.jpg)

- **C：海报墙**——每行 7 个封面，封面齐全的目录看着最舒服。

  ![布局 C](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/zh/images/user-manual/layout-c.jpg)

- **D：复古电视**——片花在一台带扫描线的老电视里播放，游戏列表做成了卡带的样子。

  ![布局 D](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/zh/images/user-manual/layout-d.jpg)

不喜欢自定义界面，也可以切回 Kodi 默认列表，继续用皮肤自带的视图。

同时新版还增加了单独的游戏详情页，通过长按手柄中的 A 键（电脑上操作的话是右键鼠标）即可唤起单个游戏的详情页：封面、年份、类型、开发商、人数、评分、简介集中在一页，配了片花会自动播放，还能全屏看。

![游戏详情页](https://cdn.jsdelivr.net/gh/yunnysunny/game-visuals@v0.9.1/docs/wiki/zh/images/user-manual/detail-trailer.jpg)


## 一些限制

- 插件**不带刮削功能**。封面、简介、片花需要先在电脑上用 [Skraper](https://www.skraper.net/) 之类的工具生成，再连同 `gamelist.xml` 一起放进 ROM 目录，[这里有图文步骤](https://github.com/yunnysunny/game-visuals/blob/main/docs/wiki/zh/gamelist-usage.md)。
- 游戏靠 Kodi 自带的 RetroPlayer 运行，能玩哪些平台、流畅度如何，取决于 Kodi 提供的模拟器核心和你的设备性能。
- 需要 Kodi 19 或更高版本。我自己主要在 Windows 版 Kodi 21 上使用和测试。

## 安装

1. 到 [GitHub Releases](https://github.com/yunnysunny/game-visuals/releases) 下载最新的 `plugin.video.game-visuals-x.y.z.zip`（目前是 v0.9.1）。
2. 在 Kodi 的 **设置 → 系统 → 插件** 里打开「未知来源」。
3. **插件 → 从 zip 文件安装**，选择刚下载的 zip。
4. 进入 **插件 → 视频插件 → Game Visuals**，选择「添加游戏...」，指向你的 ROM 目录。

第一次启动某个平台的游戏时，Kodi 会提示安装对应的模拟器核心，按提示选一个即可。更详细的说明见[使用手册](https://github.com/yunnysunny/game-visuals/blob/main/docs/wiki/zh/user-manual.md)。

## 链接

- 项目地址：<https://github.com/yunnysunny/game-visuals>
- 开源协议：MIT

插件还在持续更新，接下来打算做默认 ROM 根目录和可自定义的信息面板。用着有问题，或者想要某种布局、某个平台的图标，欢迎到 GitHub 提 issue；觉得有用的话，点个 Star 就是最大的支持。
