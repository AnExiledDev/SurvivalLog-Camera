Name: Camera
Summary: Turn the camera all the way around your character, tilt it, raise it and zoom in for real, and it stays where you put it instead of snapping back every time you take the stairs, close a menu or leave build mode. Hold the middle mouse button to orbit. Works on expeditions too, and every key can be changed or turned off.

Description (BBCode):
[center][img]https://sldb.core-directive.com/media/save/1-save-safe.png[/img][/center]

Survival Log's camera looks at your character from one fixed angle and snaps back to them whenever they take the stairs, a menu closes or build mode ends. Camera lets you move it the way most games do, and keeps it where you put it. It only moves the camera. It never changes your character, the world or a save.

[size=5]Main features[/size]
[list]
[*][b]Orbit[/b]: hold the middle mouse button and drag to turn the camera all the way around your character and tilt it. The game's rotate keys, Period (.) and Comma (,), turn it smoothly too.[/*]
[*][b]Tilt[/b]: Insert tilts the view steeper, Delete flatter.[/*]
[*][b]Height[/b]: PageUp lifts the camera, PageDown lowers it.[/*]
[*][b]Reset[/b]: Home resets the angle, height and zoom to default.[/*]
[*][b]Real zoom[/b]: the scroll wheel moves the camera toward or away from your character instead of stretching the lens. You set how close and how far it can go, and how fast it scrolls.[/*]
[*][b]Zoom stays put[/b]: without the mod, the game puts your zoom back to an older setting whenever it re-centers the camera on your character, for example when they take stairs or a ladder. Camera keeps the zoom you chose.[/*]
[*][b]No more snapping[/b]: once you have moved the camera off your character, only the center camera key and the camera button on the screen bring it back. Stairs and ladders, closing an object menu, leaving build mode after moving or placing something, and the game's rotate keys all leave the camera where it is, on any floor. Cutscenes, photo mode, the tutorial and travelling to another map still move it like they normally do.[/*]
[*][b]Works on expeditions[/b]: orbit, tilt, raise and zoom work while exploring.[/*]
[*][b]Photo mode and cutscenes[/b]: photo mode, cutscenes and the death camera use the game's view, and yours comes back afterwards. Build mode keeps your view.[/*]
[/list]
Every key can be changed or turned off in the config. The keys do nothing while you type, while a menu is open or while you rebind a key. A key the game or another Survival Log mod already uses is turned off, so one key never does two things. Works alongside Time Control.

Camera adds no data to your save and does not edit game files. You can remove it at any time.

Works in English and Chinese. On Mod Manager's Mods screen, the settings show in English, Chinese, Korean, Japanese, Russian, French and Spanish. Korean, Japanese, Russian, French and Spanish are machine translations and need Exiled's Toolkit 0.47.0 or later (0.53.1 for Spanish). The game has no French pack, so to get French, pick it in the Toolkit's Language setting.

[size=5]Known issues[/size]
[list]
[*]With OnlyCenterKeyFollows off, leaving build mode only keeps the view while you were looking at another floor.[/*]
[*]Once you have moved the camera off your character, the game's rotate keys orbit the view instead of sending the camera back to your character.[/*]
[*]A game event the mod doesn't know about can still move the camera to another floor or map.[/*]
[*]By default, dragging with the middle mouse button turns the camera and no longer pans it. Set MouseButton to Right or None to pan with the middle button again.[/*]
[*]Photo mode, cutscenes and the death camera use the game's camera.[/*]
[*]The camera keys do nothing the whole time the crafting table or the codex is open, even when you aren't typing in its search box.[/*]
[*]The game counts at most five notches per scroll step, so on a fast wheel high ScrollSpeed values can zoom no further than lower ones.[/*]
[/list]

[center][img]https://sldb.core-directive.com/img/mods-banner.jpg[/img]
[size=4][url=https://www.nexusmods.com/survivallog/mods/73]Get Mod Manager[/url] to set up all your mods in game  |  [url=https://sldb.core-directive.com/en/]Open the Survival Log wiki[/url] for items, recipes and maps[/size][/center]

[size=5]Requirements[/size]
[list]
[*]Survival Log 1.3.25706. A game update can break it until the mod is updated.[/*]
[*][url=https://www.nexusmods.com/survivallog/mods/12]BepInEx for Survival Log[/url] (BepInEx 6.0.0-be.788, IL2CPP). Install it first.[/*]
[*][url=https://www.nexusmods.com/survivallog/mods/61]Exiled's Toolkit[/url] 0.19.0 or newer. Camera does not load without it. It applies settings changed on the Mod Manager's Mods screen without restarting the game, and keeps the camera keys quiet while you type in another mod's window.[/*]
[*]Optional: [url=https://www.nexusmods.com/survivallog/mods/73]Mod Manager[/url]. With it, you can change every setting in game on its Mods screen and see what each one does, without opening the config file.[/*]
[/list]

[size=5]Installation[/size]
[list=1]
[*]Install [url=https://www.nexusmods.com/survivallog/mods/12]BepInEx[/url] [i](if no other mods were installed before, start the game once so BepInEx finishes setup, then quit)[/i].[/*]
[*]Install Exiled's Toolkit the same way. Download its zip and extract it into the game folder.[/*]
[*]Download the zip from the Files tab.[/*]
[*]Extract it into the game folder (the folder with [font=Courier New]SurvivalLog.exe[/font]). The zip holds a BepInEx folder, so the DLL lands in the right place. When asked, merge the folders. The result should be:
[code]C:\Program Files (x86)\Steam\steamapps\common\Survival Log\BepInEx\plugins\Camera.dll[/code][/*]
[/list]

[size=5]Uninstall[/size]
Delete [font=Courier New]Camera.dll[/font] from the [font=Courier New]BepInEx\plugins[/font] folder.

[size=5]Configuration[/size]
To change keys, limits or speeds, or turn off any feature, use the Mod Manager's Mods screen in game, or edit [font=Courier New]BepInEx\config\com.dev.survivallog.camera.cfg[/font] while the game is closed. Changes on the Mods screen take effect at once. The cfg file explains each setting in English and Chinese, and [url=https://github.com/AnExiledDev/SurvivalLog-Camera/blob/main/CONFIG.md]CONFIG.md[/url] lists every setting.

[size=5]Feedback[/size]
Found a bug or have an idea? Come say hi in the [url=https://discord.gg/pDrQtqbZgb]unofficial modding Discord for Survival Log[/url], or post in this page's Posts tab. For bugs, please include [font=Courier New]BepInEx\LogOutput.log[/font] and [font=Courier New]BepInEx\camera.log[/font].
To reach me directly, message [b]exiled.dev[/b] on Discord. You can find me in the [url=https://discord.gg/pDrQtqbZgb]unofficial modding Discord[/url] and the [url=https://discord.gg/MZGg4gQAUe]official Survival Log Discord[/url]. I'm also on X as [url=https://x.com/AnExiledDev]@AnExiledDev[/url]. My mods are on the [url=https://steamcommunity.com/id/AnExiledDev/myworkshopfiles?appid=4164790]Steam Workshop[/url] too.

[size=5]Source and license[/size]
Open source under MIT: [url=https://github.com/AnExiledDev/SurvivalLog-Camera]github.com/AnExiledDev/SurvivalLog-Camera[/url]

[line]
[size=5]简体中文[/size]

Survival Log 的镜头从一个固定的角度看着你的角色，而且每当角色走楼梯、菜单关闭或规划模式结束时，都会跳回角色身上。Camera 让你像大多数游戏那样移动镜头，并把镜头留在你放的位置。它只移动镜头，从不改动你的角色、世界或存档。

[size=5]主要功能[/size]
[list]
[*][b]环绕[/b]：按住鼠标中键拖动，让镜头绕着角色转一整圈并倾斜。游戏的镜头转向键 Period（.）和 Comma（,）也能平滑转动。[/*]
[*][b]倾斜[/b]：Insert 让视角变陡，Delete 让视角变平。[/*]
[*][b]高度[/b]：PageUp 升高镜头，PageDown 降低镜头。[/*]
[*][b]重置[/b]：Home 把角度、高度和缩放恢复默认。[/*]
[*][b]真正的缩放[/b]：滚轮让镜头本身靠近或远离角色，而不是拉伸视野角度。最近、最远能到哪里，以及滚动速度，都由你来设置。[/*]
[*][b]缩放保持不变[/b]：没装模组时，游戏每次把镜头重新对准角色（比如角色走楼梯或爬梯子）都会把缩放恢复成旧的设置。Camera 会保留你选的缩放。[/*]
[*][b]不再跳回[/b]：一旦你把镜头从角色身上移开，只有镜头跟随键和屏幕上的镜头按钮能把它带回来。走楼梯或爬梯子、关闭物件菜单、移动或摆放物件后退出规划模式，以及游戏的镜头转向键，都会让镜头留在原处，在任何楼层都一样。过场动画、拍照模式、新手引导和前往其他地图时，镜头仍会照常移动。[/*]
[*][b]外出探索时也能用[/b]：探索时可以环绕、倾斜、升降和缩放镜头。[/*]
[*][b]拍照模式和过场动画[/b]：拍照模式、过场动画和死亡镜头使用游戏的视角，结束后你的视角会回来。规划模式保留你的视角。[/*]
[/list]
每个按键都可以在配置中修改或关闭。打字时、菜单打开时或重新绑定按键时，按键不起作用。游戏或其他 Survival Log 模组已经在用的键会被关闭，一个键不会同时做两件事。可以和 Time Control 一起使用。

Camera 不会往存档里写入数据，也不会修改游戏文件。你可以随时移除它。

支持英文和中文。在 Mod Manager 的「模组」界面，设置支持英文、中文、韩文、日文、俄文、法文和西班牙文。韩文、日文、俄文、法文和西班牙文是机器翻译，需要 Exiled's Toolkit 0.47.0 或更高版本（西班牙文需要 0.53.1）。游戏没有法语翻译包，想用法语请在 Toolkit 的「Language」设置中选择。

[size=5]已知问题[/size]
[list]
[*]关闭 OnlyCenterKeyFollows 时，退出规划模式只在你查看其他楼层时才保留视角。[/*]
[*]一旦你把镜头从角色身上移开，游戏的镜头转向键会环绕视角，而不是把镜头送回角色身上。[/*]
[*]模组不知道的游戏事件仍可能把镜头移到其他楼层或地图。[/*]
[*]默认情况下，按住鼠标中键拖动会转动镜头，不再平移镜头。把 MouseButton 设为 Right 或 None，中键拖动就能重新平移。[/*]
[*]拍照模式、过场动画和死亡镜头使用游戏的镜头。[/*]
[*]制作台或图鉴打开期间，镜头按键会一直不起作用，即使你没在搜索框里打字。[/*]
[*]游戏每次滚动最多只算五格，所以在一次会滚好几格的滚轮上，ScrollSpeed 调高也可能不会缩放得更多。[/*]
[/list]

[url=https://www.nexusmods.com/survivallog/mods/73]获取 Mod Manager[/url]，在游戏里设置所有模组。[url=https://sldb.core-directive.com/zh/]打开 Survival Log 维基[/url]，物品、配方、地图一查就有。

[size=5]前置要求[/size]
[list]
[*]Survival Log 1.3.25706。游戏更新后模组可能暂时失效，直到模组更新为止。[/*]
[*][url=https://www.nexusmods.com/survivallog/mods/12]BepInEx for Survival Log[/url]（BepInEx 6.0.0-be.788，IL2CPP），请先安装。[/*]
[*][url=https://www.nexusmods.com/survivallog/mods/61]Exiled's Toolkit[/url] 0.19.0 或更新版本。没有它本模组不会加载。有了它，在 Mod Manager 的「模组」界面改的设置不用重启游戏就能生效，在其他模组的窗口里打字时，镜头按键也不会起作用。[/*]
[*]可选：[url=https://www.nexusmods.com/survivallog/mods/73]Mod Manager[/url]。装了它，可以在游戏里它的「模组」界面修改每项设置，并看到每项的说明，不用打开配置文件。[/*]
[/list]

[size=5]安装[/size]
[list=1]
[*]安装 [url=https://www.nexusmods.com/survivallog/mods/12]BepInEx[/url] [i]（如果之前没有装过其他模组，先启动一次游戏，让 BepInEx 完成初始化，然后退出）[/i]。[/*]
[*]用同样的方式安装 Exiled's Toolkit，下载它的压缩包并解压到游戏目录。[/*]
[*]在「文件」页下载压缩包。[/*]
[*]把压缩包解压到游戏目录（[font=Courier New]SurvivalLog.exe[/font] 所在的文件夹）。压缩包里带有 BepInEx 文件夹，DLL 会自动放到正确位置。如果提示合并文件夹，选择合并。解压后应为：
[code]C:\Program Files (x86)\Steam\steamapps\common\Survival Log\BepInEx\plugins\Camera.dll[/code][/*]
[/list]

[size=5]卸载[/size]
从 [font=Courier New]BepInEx\plugins[/font] 文件夹中删除 [font=Courier New]Camera.dll[/font]。

[size=5]配置[/size]
如需修改按键、限制或速度，或关闭任何一项功能，可以在游戏内 Mod Manager 的「模组」界面修改，也可以在游戏关闭时编辑 [font=Courier New]BepInEx\config\com.dev.survivallog.camera.cfg[/font]。在「模组」界面的改动立即生效。配置文件中每项设置都有中文说明，完整说明见 [url=https://github.com/AnExiledDev/SurvivalLog-Camera/blob/main/CONFIG.md]CONFIG.md[/url]（英文）。

[size=5]反馈[/size]
发现 bug 或有好点子？欢迎来 [url=https://discord.gg/pDrQtqbZgb]Survival Log 非官方模组 Discord[/url] 打个招呼，或在本页的「Posts」标签里发帖。报告 bug 时，请附上 [font=Courier New]BepInEx\LogOutput.log[/font] 和 [font=Courier New]BepInEx\camera.log[/font]。
想直接联系我，可以在 Discord 上给 [b]exiled.dev[/b] 发消息，我在 [url=https://discord.gg/pDrQtqbZgb]Survival Log 非官方模组 Discord[/url] 和 [url=https://discord.gg/MZGg4gQAUe]Survival Log 官方 Discord[/url] 里。也可以在 X 上找我：[url=https://x.com/AnExiledDev]@AnExiledDev[/url]。我的模组也发布在 [url=https://steamcommunity.com/id/AnExiledDev/myworkshopfiles?appid=4164790]Steam 创意工坊[/url]。

[size=5]源代码与许可[/size]
基于 MIT 许可开源：[url=https://github.com/AnExiledDev/SurvivalLog-Camera]github.com/AnExiledDev/SurvivalLog-Camera[/url]
