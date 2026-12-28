# Seven Snows

*A New York Winter*

![The main menu: the big tree on the plaza at night](screenshots/menu.jpg)

A cosy first-person game for Windows. You arrive in New York with a key, a cold room and one week. Walk the block, get to know the neighbours, work, warm up in the diner, and see how the week ends.

## Download and install

1. Open the [latest release](../../releases/latest).
2. Download **both** zip files and `Install.cmd` into the same folder.
3. Double-click `Install.cmd`. It unpacks the game and puts a shortcut on your desktop.

**By hand:** unpack both zip files into the *same* folder, then open `NYWinter.exe`.

Windows may warn about an unknown publisher, because the game is not signed. The release lists SHA-256 checksums, so you can check your download.

The first start takes longer, while the game prepares its pictures for your graphics card.

## What you need

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Graphics | A card with DirectX 12; 6 GB of video memory recommended |
| Memory | 16 GB |
| Disk | 6 GB free, SSD recommended |

Made and tested on **one** laptop with an RTX 4050 (6 GB). Other computers have not been tested. If it runs slowly, lower *Settings > Display > Graphics quality*, and keep DLSS on if you have an RTX card.

## Controls

| Key | Does | Key | Does |
|---|---|---|---|
| W A S D | Walk | M | Map |
| Shift | Jog | T | Phone |
| Mouse | Look | H | Notebook |
| E | Use, talk | C | Camera |
| B | Bag | G | Snowball |
| Esc | Menu | | |

Keyboard keys can be changed in *Settings > Keyboard*. Xbox-type controllers work too. PlayStation controllers are not supported directly yet: add the game to Steam as a non-Steam game and start it from there with Steam Input on (not tested).

## Pictures

| | |
|---|---|
| ![Plaza](screenshots/plaza.jpg) | ![Corliss Place](screenshots/corliss-place.jpg) |
| ![Diner](screenshots/diner.jpg) | ![Midtown](screenshots/midtown.jpg) |
| ![Rooftop bar](screenshots/rooftop-bar.jpg) | |

## Saves and removing the game

Saves are in `%LOCALAPPDATA%\NYWinter\Saved`. To remove the game, delete its folder (`%LOCALAPPDATA%\Programs\Seven Snows` if you used `Install.cmd`), the desktop shortcut and, if you want, the saves.

## Known issues

See the [changelog](CHANGELOG.md). Found a bug? Open an issue and tell us your graphics card, what you did and what happened.

## Licence

Free to download and play. It is not open source: see [LICENSE](LICENSE.txt) and [CREDITS](CREDITS.md).
