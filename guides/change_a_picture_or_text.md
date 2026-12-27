# Change a picture or a text: step by step

Status: draft, 2026-12

This is the beginner's path to a modified firmware file: change the start picture or a word in the menu, look at the result on your
computer, and only then think about the player. It uses one public tool and names every command. The background, and
the rules that a file must follow, are in [Modifying images and strings](modifying_resources.md).

You need the official update file `HIFIYF18.IMG` (V1.7.8) or `HIFIYF23.IMG` (V1.8.3), your own copy
([where to get it](../overview/firmware_releases.md#where-they-come-from)), and Python 3.9 or newer. You don't need a player for
steps 1 to 5.

> **Warning**
> Installing a modified file replaces the firmware in both places where the player keeps it. If it does not start, only the
> [recovery procedure](recovery.md) helps. Do steps 1 to 5 as often as you like; read step 6 before you copy anything to a player.

## Step 1: get the tool

[hidizs-ap30-game-emu](https://github.com/nkahoang/hidizs-ap30-game-emu) (MIT licence, by another AP30 owner) contains
`tools/rknanofw.py`, which takes AP30 update files apart and puts them together again. Download the repository, or clone it:

```
git clone https://github.com/nkahoang/hidizs-ap30-game-emu
cd hidizs-ap30-game-emu
```

Put your `HIFIYF18.IMG` into this folder. On some systems the command is `python` and not `python3`.

## Step 2: take the file apart, and test the tool

```
python3 tools/rknanofw.py unpack HIFIYF18.IMG work
python3 tools/rknanofw.py pack work test.IMG
```

Now compare `test.IMG` with the original. They must be the same, byte for byte: `cmp HIFIYF18.IMG test.IMG` prints nothing (Linux, macOS);
on Windows, `fc /b HIFIYF18.IMG test.IMG` finds no differences. We checked this for the official files 5.0.0, V1.7.8 and V1.8.3 with the tool's
version of 2026-12-06 [AP30]. If your files differ, stop here.

The folder `work` now has the pictures in `work/images` and the texts in `work/menu.bin`.

## Step 3: change a picture

`work/images` holds 478 BMP pictures. Each name starts with the picture's number, then the maker's own name and the position
on the screen. Some of them, by their names [AP30]; only picture 0 was changed and
seen on the screen here:

| Numbers | Pictures |
|---|---|
| 0 | the start screen (`POWERON0`), 296 × 240 |
| 2 | the goodbye screen (`POWEROFF0`), 296 × 240 |
| 3 | background of the USB screen |
| 4-8 | the charging screen, one per battery level |
| 9, 10 | message and question boxes |
| 13 | low battery |
| 336-436 | the volume picture, one for each level from 0 to 100 |

Many pictures belong to functions that the AP30 does not have, such as radio, video and recording. Changing those shows nothing.

Rules:

* Keep the **width, the height and the file name**.
* Save as an uncompressed **24-bit BMP**.
* The player has 65,536 colours, so soft gradients show steps.

## Step 4: change a text

The tool does not edit texts, but this short script does. It works with V1.7.8 and V1.8.3, and it stops if it does not find the
record. Save it as `text.py`:

```python
import struct, sys

path, language, record, new = sys.argv[1], int(sys.argv[2]), int(sys.argv[3]), sys.argv[4]
SIZE, TEXT = 0x112, 0x4A          # size of a record, start of its text
data = bytearray(open(path, "rb").read())
at = struct.unpack_from("<I", data, 2 + 4 * language)[0] + record * SIZE
if struct.unpack_from("<H", data, at)[0] != record:
    sys.exit("record not found: another firmware version?")
old = data[at + TEXT:at + SIZE].decode("utf-16-le").split("\0")[0]
raw = new.encode("utf-16-le")
if len(raw) > 198:
    sys.exit("too long: 99 characters at most")
data[at + TEXT:at + SIZE] = raw.ljust(SIZE - TEXT, b"\0")
open(path, "wb").write(data)
print(repr(old), "->", repr(new))
```

Language 2 is English ([all 21 numbers](../firmware/ui_and_settings.md#the-21-languages)). This changes the name of the internal
storage in **Files**:

```
python3 text.py work/menu.bin 2 71 "My storage"
```

It prints `'Internal' -> 'My storage'`. Some records to start with, all in V1.7.8 [AP30]:

| Record | English text |
|---|---|
| 0 | Music |
| 3 | E-book |
| 53 | Please wait… |
| 54 | Low battery! |
| 71 | Internal (in Files) |
| 73 | SD Card |
| 81-85, 87, 89 | the Library menu: Now playing, All Music, Artist, Album, Genre, Directory List, Favorites |
| 124-306 | the Settings menus and the game list; the numbers are in the [Settings tree](../firmware/ui_and_settings.md#the-settings-tree-v178) |

A long text can run over the edge of its place on the screen. The same word can exist more than once: "Internal" is in records 46, 71 and 72, and only
one of them is the one that you see in Files. If your change does not show, look for a second record with the same text.

## Step 5: build the file and look at it

```
python3 tools/rknanofw.py pack work ECHOMINI.IMG
python3 tools/rknanofw.py info ECHOMINI.IMG
```

`pack` says how many pictures changed. `info` must say `(ok)` behind the checksum.

Then start it in the [ap30emu](https://ap30emu.ensui.dev) emulator:

```
mkdir mystate
ap30emu ECHOMINI.IMG --persist mystate
```

The player asks for a language on its first start. Walk to the place that you changed. A file that hangs or looks wrong here has no
business on a player. The emulator is not the real thing, so a good result here is a good sign and not a guarantee. What to look at, and
what a good result does not prove: [Try a changed firmware](https://ap30emu.ensui.dev/guide/try_a_firmware).

## Step 6: before you put it on a player

Do these first, in this order:

1. Read the [safety rules](README.md) and [Installing firmware](installing_firmware.md#installing-a-custom-image).
2. Make a [backup](backup.md).
3. Practise the way back once, with a player that still works: [recovery](recovery.md#enter-loader-usb-mode-with-the-buttons).

If you can't do 2 and 3, stay with the emulator. If you can, the file installs like an official update, under the name `ECHOMINI.IMG`
[AP30, done on one unit with a changed start picture]. To go back, install the official file in the same way.

## Not covered here

* **Letters:** a character that the fonts don't have stays empty. Changing fonts is untested on the player [?].
  See [Fonts](modifying_resources.md#fonts).
* **Colours of text and lists** are part of the program code and not of the pictures [?].
* **Sharing:** a modified firmware file still contains Hidizs' software. Share your pictures and your list of changes, not the file.

## Sources

* [AP30] unpack and repack of 5.0.0, V1.7.8 and V1.8.3 with the tool above; a V1.7.8 file with a changed start picture and
  changed texts (records 71 and 82) run in ap30emu, where all three changes showed [inferred from emulation]; the record layout from
  [Resource blobs](../formats/resources.md#string-and-menu-table-strtbl).
* [WEB] <https://github.com/nkahoang/hidizs-ap30-game-emu>, version of 2026-12-06.
