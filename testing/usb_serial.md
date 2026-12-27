# USB-serial adapter

Status: draft, 2026-11, updated 2026-12

A USB-serial adapter (also called a USB-UART or USB-TTL adapter) turns a microcontroller's serial pin into a serial
port on a computer. On the AP30 it reads the `TX` test pad, which is very probably the SoC's UART1 transmit line
(GPIO2_16). That line carries three things [AP30, [board_ap30.md](../hardware/board_ap30.md#test-pads)]:

- the boot loader's banner at 115200 baud, 8N1;
- the stock firmware's crash dumps;
- the commands the firmware sends to the Bluetooth chip.

The adapter is cheap, and it gives every future test image a console. The one rule that matters: **it must use
3.3 V logic, never 5 V.**

Tags: as in [README.md](README.md).

## Contents

- [What it answers for the AP30](#what-it-answers-for-the-ap30)
- [Choosing an adapter](#choosing-an-adapter)
- [Connecting to the `TX` pad](#connecting-to-the-tx-pad)
- [Software](#software)
- [The boot loader console](#the-boot-loader-console)
- [Capturing the Bluetooth link](#capturing-the-bluetooth-link)
- [Common mistakes](#common-mistakes)
- [Safety](#safety)
- [Sources](#sources)

## What it answers for the AP30

| Check | What you learn | Status |
|---|---|---|
| [Boot loader console](#the-boot-loader-console) | whether `TX` is the console; the loader's banner (boot device, IDB address) | open |
| [Bluetooth link](#capturing-the-bluetooth-link) | the commands the SoC sends to the Bluetooth chip in each stock action | open |
| Test-image console | text output of any bare-metal test image | future |

Only one direction is available: there is **no `RX` pad** [AP30], so the adapter listens; it doesn't send.

## Choosing an adapter

All of these work at 115200 baud. What matters is the logic level and the build.

| Chip family | Notes |
|---|---|
| Silicon Labs CP2102 / CP2104 | 3.3 V logic on most modules; reliable drivers on every OS |
| WCH CH340 / CH343 | very cheap; many modules have a **5 V / 3.3 V jumper or switch**: set it to 3.3 V |
| FTDI FT232R / FT231X | well supported; some modules have a level jumper. Beware of counterfeit chips, which some driver versions refuse |
| Prolific PL2303 | works, but counterfeits are common and current Windows drivers reject them; prefer another chip |

| Band | What you get |
|---|---|
| very low | a bare module with header pins and a level jumper; sometimes a set of jumper wires |
| low | a cased cable with a known 3.3 V level, or a multi-voltage adapter (1.8 / 3.3 / 5 V) |
| medium | a debug probe that also does SWD / JTAG; not needed for the AP30 checks |

**Checking the level of your adapter:** plug it into the computer with nothing else connected and measure its `TX`
pin to its `GND` with the multimeter. Idle TX sits at the logic level: about 3.3 V is correct; about 5 V means the
jumper is on 5 V or it's a 5 V-only adapter. (We don't connect the adapter's TX to the AP30, but the reading tells
you the level of the whole adapter.)

## Connecting to the `TX` pad

The `TX` pad is a solid, bare-copper pad on board side B, next to a single `G` (ground) pad [AP30, photo in
[board_ap30.md](../hardware/board_ap30.md#test-pads)].

Wiring, only two wires:

```
  adapter GND  ─────────────  G pad on the AP30
  adapter RX   ─────────────  TX pad on the AP30
  adapter TX   (not connected)
  adapter VCC / 3V3 / 5V   (not connected)
```

- **Adapter RX goes to AP30 TX** (one side's transmit to the other's receive).
- **Leave the adapter's TX and power pins unconnected.** The adapter's TX idles high, and a high level on a pin of an
  unpowered SoC can feed it through its protection diodes. That half-powers the chip and can stop it booting
  properly. The adapter's VCC pin must never meet the board: the AP30 has its own supply.
- Connect GND first, then RX.

Three ways to make the contact, from easiest to most solid:

| Method | How | Good for |
|---|---|---|
| Hand-held pogo pin or needle probe | a spring-loaded test pin on a wire, held on the pad during boot | a one-off look at the banner |
| Probe clamped in a helping-hands arm | the same pin, held by a clamp, resting on the pad | several boots in a row |
| **Tack wire** | a thin wire (wire-wrap wire, 30 AWG) soldered to the pad, taped down for strain relief | anything longer: Bluetooth captures, test images |

Tack-wire soldering is in [hand_tools.md](hand_tools.md#tack-wires). The `TX` pad is bare copper: a touch of flux
helps the solder take.

## Software

Any serial terminal works. Settings: **115200 baud, 8 data bits, no parity, 1 stop bit (8N1), no flow control**.

| OS | Tool | Command or setting |
|---|---|---|
| Linux | `picocom` | `picocom -b 115200 /dev/ttyUSB0` (exit: Ctrl-A Ctrl-X). Add `--logfile boot.log` to save. Your user needs the `dialout` (or `uucp`) group for the device |
| Linux / macOS | `screen` | `screen /dev/ttyUSB0 115200` (macOS: `/dev/tty.usbserial-…`); exit: Ctrl-A K |
| Linux / macOS / Windows | `pyserial`'s miniterm | `python3 -m serial.tools.miniterm /dev/ttyUSB0 115200` |
| Windows | PuTTY | Connection type **Serial**, the adapter's COM port (Device Manager), speed 115200 |

Finding the device: on Linux run `dmesg | tail` after plugging the adapter in (it shows `ttyUSB0` or `ttyACM0`); on
Windows look under "Ports (COM & LPT)" in Device Manager.

## The boot loader console

**Question:** is `TX` the boot loader's console, and what does the loader print? Expect hundreds of lines: after the banner
it prints one for every storage command [AP30, code]. The loader's code prints a banner
with lines such as "Boot Release Time", `BootDevType=` and `IDBAddr=` at 115200 8N1 on UART1's transmit line [AP30,
loader analysis; [boot_loader.md](../firmware/boot_loader.md)]. It has not been seen on the device yet.

1. Player off, case open, board side B up.
2. Connect GND and RX as above. Start the terminal with logging on.
3. Power the player on (Power key, or plug in USB).
4. Expect readable text within the first second. Save the log.
5. Also try a boot into loader USB mode (D-pad Right + Power with USB in;
   [recovery.md](../guides/recovery.md)): the loader may print more on that path.

| What you see | Meaning | Next step |
|---|---|---|
| readable text | `TX` is the console; the baud rate is right | save the log; it answers the question |
| garbage characters | right line, wrong settings | check 115200 8N1; check the adapter's ground |
| a few garbage bytes, then nothing | possibly the Bluetooth traffic only, or a different baud rate | try a boot with Bluetooth off; try 1500000 and 57600 |
| nothing at all | no contact, or `TX` is not this line | check GND; re-seat the probe; check continuity ([multimeter.md](multimeter.md#tx-pad-to-the-bluetooth-chip)) |

## Capturing the Bluetooth link

**Question:** what does the firmware send to the Bluetooth chip for each action? The SoC talks to the JieLi chip
over UART1 at 115200 8N1 [AP30, [bluetooth.md](../hardware/bluetooth.md)]. The `TX` pad shows only the SoC → JieLi
direction; the JieLi's replies travel on the SoC's RX line, which has no pad.

1. Set up as for the boot console, with a tack wire (captures take minutes).
2. Start logging. If your terminal can, log in hex (`picocom` with `--imap spchex,nrmhex,8bithex`, or a
   logic analyser with a UART decoder, [logic_analyser.md](logic_analyser.md)); the link carries binary bytes, not
   only text.
3. Do one action at a time and note the time of each: enter Bluetooth, scan, pair, start playback, pause, change
   volume, press a button on the headphones, leave Bluetooth.
4. Save the log with your action list.

The SoC's reply direction (JieLi → SoC) needs a probe on the JieLi's TX pin or a via on that trace; a logic
analyser can record both lines at once.

## Common mistakes

- **RX and TX swapped.** The adapter's RX goes to the board's `TX`.
- **No common ground.** Without the GND wire, you get garbage or nothing.
- **A 5 V adapter.** Its TX isn't connected here, but a 5 V adapter is a risk the day someone connects it; set the
  jumper to 3.3 V once and label the adapter.
- **Connecting the adapter's power pin** "to power the board": never; the AP30 has its own supply.
- **The terminal opened after the boot.** The loader banner appears in the first second; start logging first, then
  power on.

## Safety

- 3.3 V logic only. A 5 V signal on an SoC pin can damage it.
- The tack wire must not short to a neighbouring pad: check with the meter (continuity from the wire to `G` should be
  open, apart from what the line itself shows) before powering on.
- Tape the wire down. A wire that's pulled can lift the pad off the board, and a lifted pad is hard to repair.

## Sources

- Pads and UART: [board_ap30.md](../hardware/board_ap30.md#test-pads), [bluetooth.md](../hardware/bluetooth.md),
  [boot_loader.md](../firmware/boot_loader.md).
- [pyserial miniterm](https://pyserial.readthedocs.io/en/latest/tools.html#module-serial.tools.miniterm),
  [picocom](https://github.com/npat-efault/picocom).
