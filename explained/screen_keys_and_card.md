# Screen, keys and memory card

Status: draft, 2027-01

Some habits of the AP30 come from its parts and not from its firmware: smearing and torn pictures, keys that share one wire, and a
card that must not be pulled while it is being written. The technical side is in [Display](../hardware/display.md),
[Input](../hardware/input.md) and [Storage](../hardware/storage.md).

## The screen

**Why does fast movement smear?** Liquid crystals turn slowly. Small screens of this kind usually need 25 to 35 thousandths of a second to change and
change back, and longer in the cold. The screen shows a new picture about every 17 thousandths of a second (59.95 times a second [AP30, device
test, one unit]), so a fast object leaves a trail. No firmware can change that.

**Why does a moving picture sometimes look torn?** The screen redraws itself from its own memory, line by line, at its own pace. As far as we know, the
chip can't see which line it is at: its screen connection has no input for that signal [TRM]. If a new picture arrives in the middle, the top and bottom don't match.
Sending the picture in the screen's own direction, once per screen period, avoids most of this: in a test that left a tear about
5 % of the time [AP30, device test with a custom image, one unit]. Sending it at the screen's own speed as well should remove almost all of the rest (calculated,
not tested yet). The official firmware writes across
the screen's own direction instead [AP30].

**Why do the brightness levels look so close together?** The eye doesn't see brightness evenly. Half the light looks like about three
quarters as bright. The official levels switch the light on for 15, 20, 30, 40 and 60 % of the time [AP30, code], which looks like at most
46, 52, 62, 69 and 82 % of what the screen could do (calculated). The low levels are probably darker still, because the light needs a moment to start [?]. So the brightest level still leaves something unused.

**Does the screen wear out?** The lights of a similar screen lose half their brightness after about 20,000 hours at full power [?]. At
four hours a day that is more than 13 years.

## Keys and wheel

**Eight keys, one wire.** All keys except Power share one input. Each key pulls it to a different voltage, and the chip works out the key from
that [AP30]. If you hold two of them, the player sees only one. The voltage also takes some thousandths of a second to settle, so the firmware has to wait
a moment before it decides; otherwise one key could be taken for its neighbour.

**The wheel has no end and no position.** It has 12 clicks per turn and only reports movement, through two contacts [AP30, device test, one unit]. The contacts
bounce: one click gave up to 7 extra signals on one contact, and once 39 on the other [AP30, device test, one unit]. The firmware therefore looks at both contacts thousands of times a
second and doesn't count every signal. When the official firmware misses steps in a fast spin, that comes from the firmware: it keeps
only one step waiting [AP30].

## The memory card and the internal storage

**Why is pulling the card risky?** Flash memory can't change a small piece in place. The card writes the new data somewhere else, moves older data
along and then erases a large block. If the power goes away in the middle, it can damage data that nobody was writing to, in the worst case the card's own
directory of where everything is. Reading alone is much less risky, but the card may be tidying up
on its own. It is safest to switch the player off before you take the card out.

**Why can writing pause?** The same tidying takes time. Writing 1 KB to the internal storage took about 6 thousandths of a second on average and
95 at the longest we saw [AP30, device test with a custom image, one unit].

**Does the internal storage wear out?** By the data sheet of the part we believe it is, each block can be rewritten 100,000 times [DS, ?]. Most
memory cards use denser memory that lasts for far fewer rewrites. For a card that mostly plays music this hardly matters.

## Sources

- [Display](../hardware/display.md), [Input](../hardware/input.md), [Storage](../hardware/storage.md) with their sources and
  measurements.
- Screen speed and life: data sheets of similar 2-inch screens, not of this one.
- Flash memory: general behaviour of this kind of memory and the SD card standard.
