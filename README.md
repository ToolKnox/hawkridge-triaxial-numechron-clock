# Triaxial Numechron Mechanical Digital Clock

![Photo of the finished triaxial numechron clock reading 12:35: hour, ten-minute and minute digits on three printed wheels that turn on three different axes](images/cover.jpg)

A mechanical digital clock with a twist: the hour, ten-minute and minute digits ride on three printed wheels that turn on three different axes (X, Y and Z), yet line up to read the time through one window. A single 28BYJ-48 stepper and an Arduino Nano advance the minutes; the tens and hours follow through printed gears.

Remix of [Triaxial Numechron Clock](https://www.instructables.com/Triaxial-Numechron-Clock/) by shiura, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The sketch the guide loads is the author's `numechron.ino`, unchanged, in `source/upstream/files/`. It compiles for the Arduino Nano and needs no extra libraries, but Hawkridge has not yet run it on a physical build. The 31 print files are in `print-files/`. The original files are in `source/upstream/`: the STL files and the sketch in `files/`, and the author's step photos in `images/`.

This clock shows the time as large printed digits, but the hour, ten-minute and minute digits sit on three different wheels
that turn on three different axes (X, Y and Z). The minute wheel turns once per ten minutes; printed driver gears carry the
tens of minutes and the hours along. One 28BYJ-48 stepper motor does all the work, driven by an Arduino Nano through a ULN2003
driver board and powered from a USB charger. You set the hours and tens of minutes by hand and the minutes with the reset button.

Plan a weekend. Every part fits a 180 x 180 mm bed. Print the digits in a colour that contrasts with the wheels.

### What you need

The Bill of Material lists every part with links. In short: an Arduino Nano, a 5 V 28BYJ-48 stepper with its ULN2003 driver
board, six female-female jumper wires, a USB cable that fits your Nano and a 5 V USB charger, twelve M2 x 10 mm self-tapping
pan head screws and two M2 washers, PLA in two colours, optional super glue, and as tools a soldering iron with temperature control (for welding
the digits on), small screwdrivers and a hobby knife.

### 1. Load the sketch onto the Nano

1. Install the Arduino IDE (version 2) from https://www.arduino.cc/en/software. The sketch needs no extra libraries.
2. Download `numechron.ino` from this repository (folder `source/upstream/files`) and open it.
3. Choose board **Arduino Nano**. Most Nano clones need **Processor: ATmega328P (Old Bootloader)**; if the upload times out,
   switch between the two processor options. Upload.
4. Leave `COMPENSATION_SECONDS` at 0 for now; you tune it in step 8.

The sketch drives the motor on pins D7, D6, D5 and D4, moves 1536 steps per minute and switches the coils off between moves so
the motor stays cool. Right after power-up or reset it moves one minute.

### 2. Print the parts

Print every part in the orientation of the file. Only `10min-rotor.stl` needs supports.

Main set (wheel colour unless noted):

| Part | Qty | Notes |
|---|---|---|
| frame-base | 1 | |
| frame-left | 1 | |
| frame-right | 1 | |
| 1min-rotor | 1 | |
| 1min-holder-1 | 1 | or one of the optional front-panel versions below |
| 1min-holder-2 | 1 | |
| 10min-rotor | 1 | supports |
| 10min-driver | 1 | |
| 10min-axis | 1 | |
| 10min-adjustor | 1 | |
| hour-wheel | 1 | |
| hour-driver | 1 | |
| hour-axis | 1 | |
| hour-adjustor | 1 | |
| adjustor-endcap-2copies | 1 | two end caps in one file |
| int-gear | 1 | |
| motor-gear | 1 | has a 1 mm collar for a tight fit on the motor shaft |
| all-digits-and-front-frame | 1 | digit colour |

Clean every part before assembly: cut away blobs, strings and elephant foot on the axles, in the bearing holes and on the sliding
faces with the hobby knife. The clock only runs if every wheel turns freely.

Optional parts:

- `digits-hour`, `digits-10min`, `digits-1min`, `front-frame` and `colon`: the same digits as separate files, so each can have
  its own colour. Use them instead of `all-digits-and-front-frame`.
- `colon-base-optional`: goes behind the colon when the right frame is printed in a different colour from the rotors.
- `1min-holder-1-full-opaque`, `1min-holder-1-partial-opaque`, `1min-holder-1-full-honeycomb`,
  `1min-holder-1-partial-honeycomb`: front panels that hide the mechanism and the unused digits; each replaces `1min-holder-1`.
  The designer tested only some of them.
- 80 % version: print every part at 80 %, but use `frame-base-for-80percent-print` and `motor-gear-for-80percent-print` (also at
  80 %) because the motor does not shrink. If `1min-holder-1` comes out too thin at 80 %, use `1min-holder-1-thicker`.

### 3. Attach the digits

The digits look alike, and 6 and 9 are easy to swap (their shapes differ slightly). The back of each digit is curved to match
its wheel: hour, tens and ones digits have different curvature. Lay out each set in order before you fix anything.

1. Place each digit over its pair of holes on the rotor; the holes are arranged so the digit hides them. Check the position of
   every digit on a wheel before you fix any.
2. Weld each digit on: set the soldering iron to about 250 C, use a spare tip, and melt the peg into the hole from behind. This
   is quick and neat. Super glue also works.
3. Work in a ventilated place and do not breathe the fumes.

### 4. Assemble the right frame unit

1. Fit `int-gear` and `hour-driver` into their hole in `frame-right`.
2. Fit the two adjustors (`10min-adjustor` and `hour-adjustor`) to the frame and close them with the end caps.
3. Mount `1min-rotor` on the frame with `1min-holder-1` and `1min-holder-2`.
4. Turn everything by hand: each part must rotate smoothly. Remove material where anything rubs.

### 5. Assemble the tens of minutes

1. Join `10min-driver` and `10min-rotor`. The keys between the parts are trapezoidal, so they only fit one way round.
2. Align the two markers on the gears so they face each other.
3. Make sure `10min-adjustor` sits on the 10-minute driver.

### 6. Final assembly

1. Fix the motor to the base frame with two M2 x 10 screws, each with an M2 washer under the head (the motor's ear holes
   are 4.2 mm, wider than the screw head). The screws go into 2 mm holes about 11 mm deep; drive them gently, and if one
   spins without gripping, put a drop of super glue in the hole and let it set. Press `motor-gear` onto the motor shaft.
2. Assemble the hour rotor (`hour-wheel`, `hour-axis`) with `frame-left`.
3. Fit the right frame unit and the left frame unit on `frame-base`. Screw them on from below with six M2 x 10 screws through
   the counterbored holes in the base (2 mm holes, 4 mm counterbores; the frames have 1.8 mm pilot holes about 10 mm deep).
   Drive self-tapping screws gently so the pilots do not split.
4. Fit the minute holder screw (one M2 x 10) and finally attach the front frame with the digits window (two M2 x 10). One screw
   is spare.
5. Turn the minute wheel slowly by hand through a full ten minutes and past the hour: the tens and the hour must step over
   cleanly. If something catches, find the rubbing part before you power it.

### 7. Wire and power it

| From (Nano) | To (ULN2003 board) |
|---|---|
| D7 | IN1 |
| D6 | IN2 |
| D5 | IN3 |
| D4 | IN4 |
| 5V | + (5-12 V pin) |
| GND | - |

Plug the motor into the white socket on the driver board. Power the Nano through its USB socket from the 5 V charger. If the
wheels turn the wrong way, change the line `int port[4] = {7, 6, 5, 4};` to `int port[4] = {4, 5, 6, 7};` and upload again.

The designer also published a small case for the Nano and the driver board: https://www.thingiverse.com/thing:5145523
(CC BY-NC-SA). It is optional and not part of this package.

### 8. Set the time and tune the rate

1. Turn the hour and ten-minute rotors forward by hand to the current time. Turn forward only.
2. The minute wheel moves one minute every time the Nano resets. Press the reset button on the Nano until the minute digit is
   right, and press it once more when the real minute changes. Reset also re-centres a minute digit that sits slightly off.
3. After 24 hours compare the clock with an accurate clock. Enter the error in seconds as `COMPENSATION_SECONDS` at the top of
   the sketch: a positive number if the clock gained (ran fast), negative if it lost. Upload again and set the time.
4. The Nano's millisecond counter wraps after about 49.7 days. At that moment the clock skips about one minute; correct it with
   the reset button.

### Troubleshooting

- **Motor hums but the wheels do not move.** Something binds: turn the minute wheel by hand to find it, clean the part, and check
  that `motor-gear` grips the motor shaft.
- **Minute digit stops between two numbers.** Press reset once to move it on, then align it. If it drifts again, check that the
  minute rotor turns freely in its holders.
- **Tens or hours do not follow.** Check the marker alignment from step 5 and that the adjustors sit on their drivers.
- **Motor turns backwards.** Swap the pin order in the sketch (step 7).
- **Upload fails.** Switch the processor between **ATmega328P** and **ATmega328P (Old Bootloader)**, and use a data-capable USB cable.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-triaxial-numechron-clock/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=triaxial-numechron-clock)
- [Bill of Material (PDF)](docs/Triaxial%20Numechron%20Mechanical%20Digital%20Clock%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Triaxial%20Numechron%20Mechanical%20Digital%20Clock%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 31 print files (STL): the 18 main parts, 3 parts for the 80 % version and 10 optional parts (separate digits, colon, colon base and front panels), unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructables, published 2023-10-28, last modified 2023-11-19`): the STL files and the sketch `numechron.ino` in `files/`, and the author's step photos in `images/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and the licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: shiura, Triaxial Numechron Clock - https://www.instructables.com/Triaxial-Numechron-Clock/ (`Instructables, published 2023-10-28, last modified 2023-11-19`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, Triaxial Numechron Clock, with its print files, sketch and photos, was published by shiura under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt` and `docs/upstream-instructable.json`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: a Bill of Material with US-available parts and the screw size measured from the print files (M2 x 10 self-tapping screws, M2 washers under the motor screws), and a rewritten build guide covering the print list, digit welding, assembly order, wiring, upload, time setting and rate tuning. Print files and sketch unchanged.
