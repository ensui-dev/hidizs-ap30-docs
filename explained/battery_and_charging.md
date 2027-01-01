# Battery life and charging

Status: draft, 2027-01

The AP30 plays for about 10 hours on the 3.5 mm jack. The balanced jack and the screen shorten that the most. The battery
is a 1200 mAh cell, almost certainly of the kind that is charged to 4.35 V instead of 4.2 V [?]. As far as we know, no firmware
can set the charging current or the voltage at which charging ends. The technical side is in [Power](../hardware/power.md).

## How long it plays

Reviewers measured these times [WEB]. The current is calculated: about 1176 mAh of the 1200 can be used before the player
switches off, divided by the time.

| Output | Measured time | Average current (calculated) |
|---|---|---|
| 3.5 mm | 9.6 to 11.2 h | 105 to 122 mA |
| 4.4 mm balanced | 7.4 to 8.5 h | 138 to 159 mA |
| Bluetooth | 7 h or more | up to 168 mA |

Volume, file types and screen time were not the same in these tests, so compare them roughly.

## What costs the most

* **The screen.** At the default brightness (level 4 of 5, light on 40 % of the time [AP30, code]) the light alone takes roughly 24 to 32 mA
  (calculated from a similar screen's data, not measured [?]). Left on all the time, it would turn 10.5 hours into a little over 8. A short screen timeout is the
  simplest way to longer battery life.
* **The balanced jack.** It costs about 26 to 40 mA more than the 3.5 mm jack (calculated from each reviewer's two times).
* **Small savings add up slowly.** At 112 mA, saving 1 mA gives about 6 minutes, 10 mA about one hour.

## Why the battery display is only rough

The player has no chip that counts the charge. It measures the voltage and guesses the rest from that [AP30].

* In the middle of the charge the voltage hardly changes: about 3 mV for each percent between 45 % and 20 % (from the curves
  of two similar cells). One step of the measurement is about 5 mV, so even a good display is only right to about 5 points there.
* Below about 5 % the voltage drops quickly. The last bars go faster than the first.
* In the cold the cell's resistance rises, so the voltage drops more under load and the player switches off earlier. At 0 °C such cells
  give about 80 to 90 % of their charge.
* With the cable in, the measured voltage is about 0.1 to 0.14 V too high [AP30, device tests, one unit], so it says little about
  the charge. The official firmware shows an animation and no level while it charges [AP30].

## Charging

* **The charger probably decides alone.** If it is the part we think it is [?], it sets its own current and stops by itself. It also
  charges before any firmware runs. The official firmware reads whether it is charging, and switches one line whose purpose is not known; it may
  turn the charger on and off [AP30, ?]. The cell also has a protection board of its own.
* **How long it takes.** Some reviewers report about 1 hour; one measured 3 to 4 hours from a computer's USB port [WEB]. If the charger is
  the part we think it is [?], a stronger power supply doesn't speed it up, and 1 hour is too short for a full charge: it would get too hot to hold its full current, and a
  charge would take about 1.75 to 2.5 hours (calculated). Nobody has measured it with a meter yet; [USB power meter](../testing/usb_power_meter.md)
  says how.
* **It gets warm, and that is normal.** A simple charger turns the difference between the cable's and the battery's voltage into heat, up to about 1 W.
  A player that stays cooler, for example with the screen off,
  can charge a little faster.
* **"Full" can mean "stopped".** The official firmware takes "no longer charging" as full. A charger that stopped because the cell was too hot
  would probably look the same [?].
* **No charging in USB DAC mode** with the official firmware. That is read from its code [AP30] and stated by the maker [WEB]; the reason is not known.

## Storing the player

Don't store it empty. When the player has switched itself off with a low battery, about 2 % is probably left (from
the curves of similar cells). The cell
loses 1 to 3 % a month by itself, and the electronics take a little more, so after about **two to four weeks** the protection board
may disconnect the cell (calculated; the current when switched off has not been measured). Charge it to about half before you put
it away for longer.

The maker's "60 days of standby" would need an average of about 0.8 mA (calculated). We have not checked that claim.

## Sources

- Reviews: see [what users say](../community/user_feedback.md) and [Sources](../overview/sources.md).
- Measurements and firmware facts: [Power](../hardware/power.md), [Display](../hardware/display.md#backlight).
- Cell behaviour: published voltage curves of two other 4.35 V cells, and general data on lithium-ion cells. The exact
  curve of the AP30's own cell is not published.
