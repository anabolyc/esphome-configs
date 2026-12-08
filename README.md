# ESPHome configs

[ESPHome](https://esphome.io/) configurations for a few home devices: a pair of
round knob remotes for Music Assistant, a converted Logitech speaker dock, and a
pair of LED matrix clocks.

Each file in the repository root is one device. Shared or reusable parts live in
[`packages/`](packages/) and are pulled in with `!include`, and the printable
stands and back mounts for the knob remotes are in
[`hardware/3d/`](hardware/3d/).

| Config | Board | What it is |
| --- | --- | --- |
| [`crowpanel-dhr55146d-sendspin-remote.yaml`](crowpanel-dhr55146d-sendspin-remote.yaml) | ESP32-S3 (Elecrow CrowPanel 1.46" round) | Knob + touch remote for Music Assistant, with cover art, station lists and light control |
| [`crowpanel-dhe38128d-sendspin-remote.yaml`](crowpanel-dhe38128d-sendspin-remote.yaml) | ESP32-S3 (Elecrow CrowPanel 1.28" round) | The same remote on the smaller 240×240 panel |
| [`logitech-purefi-screen.yaml`](logitech-purefi-screen.yaml) | ESP32 | Logitech Pure-Fi dock turned into a network speaker with a TFT screen and IR remote |
| [`led-matrix-clock-01.yaml`](led-matrix-clock-01.yaml), [`led-matrix-clock-02.yaml`](led-matrix-clock-02.yaml) | ESP8266 | MAX7219 LED matrix clock with date, weather and a night mode |

---

## Getting started

ESPHome **2026.9.0 or newer** is required by the CrowPanel configs (they rely on
the platform-ised `image:` component and on package-relative `.h` includes). The
others are less fussy.

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Copy the example secrets file and fill it in — `secrets.yaml` is git-ignored and
is never committed:

```sh
cp secrets.yaml.example secrets.yaml
```

Then build and flash, naming whichever config you want — the two knob remotes
are `crowpanel-dhr55146d-sendspin-remote.yaml` for the 1.46" board and
`crowpanel-dhe38128d-sendspin-remote.yaml` for the 1.28" one:

```sh
# over USB (a CrowPanel enumerates as /dev/cu.usbmodem* on macOS)
.venv/bin/esphome run --device /dev/ttyUSB0 crowpanel-dhr55146d-sendspin-remote.yaml

# over the air, once it is on the network
.venv/bin/esphome run --device OTA crowpanel-dhr55146d-sendspin-remote.yaml

# validate only
.venv/bin/esphome config crowpanel-dhr55146d-sendspin-remote.yaml
```

`esphome upload` does **not** recompile — use `esphome run` after editing a
config, or you will flash the previous build.

There are equivalent VS Code tasks in [`.vscode/tasks.json`](.vscode/tasks.json).

---

## Knob remote — `crowpanel-dhr55146d-sendspin-remote.yaml`, `crowpanel-dhe38128d-sendspin-remote.yaml`

<img width="2000" height="1500" alt="image" src="https://github.com/user-attachments/assets/30c2e5bb-73b9-4c29-a05e-aa812af4eda3" />


A [Sendspin](https://github.com/music-assistant/sendspin) client and remote
control for [Music Assistant](https://www.music-assistant.io/), built on an
Elecrow CrowPanel round HMI display with a rotary knob. Two boards are
supported, and they are near-twins — same ESP32-S3R8 with 16 MB flash and 8 MB
octal PSRAM, same rotary encoder with a push switch, same capacitive touch
panel, and every pin wired identically:

| | 1.46" — `DHR55146D` | 1.28" — `DHE38128D` |
| --- | --- | --- |
| Panel | 360×360, JD9855 (ST77961 registers) | 240×240, GC9A01 |
| Init sequence | hand-written, from LovyanGFX | built into ESPHome (`model: GC9A01A`) |
| Extra power rails | — | GPIO1 and GPIO2 must be driven high |
| Layout | [`geometry-360.yaml`](packages/crowpanel-rotary/geometry-360.yaml) | [`geometry-240.yaml`](packages/crowpanel-rotary/geometry-240.yaml) |
| Cover art | 360 px | 240 px |

Everything else — the knob mapping, the gesture recognition, the pages, the
lists and the lights screen — is shared between the two, which is why the
packages live in [`packages/crowpanel-rotary/`](packages/crowpanel-rotary/)
rather than in a per-board directory.

It is a port of the square 240×240 Sendspin remote from
[anabolyc/esp8266-radio-box](https://github.com/anabolyc/esp8266-radio-box) to a
round screen and a knob.

### What it does

- Plays whatever the Music Assistant group is playing, with **full-screen cover
  art** at the panel's native resolution and a cross-fade between tracks
- Shows a clock when nothing is playing
- Browsable **lists** — SomaFM channels, BBC shows, ambient scene automations —
  that start playback through Home Assistant
- A **lights screen** with a 16-colour grid, on/off and brightness
- The **LED ring** behind the knob lit in the dominant colour of the current
  cover art
- Returns to the player after 60 s of inactivity

### Hardware

Pins are from Elecrow's own schematic, not from their example sketch — the
sketch's comment on the touch controller has the reset and interrupt lines the
wrong way round. **Both boards use the same pins**, so the table below applies
to either; only the two rails at the bottom are 1.28"-only.

| Function | Pin | Notes |
| --- | --- | --- |
| LCD SCLK / MOSI | GPIO10 / GPIO11 | 4-wire SPI at 80 MHz |
| LCD CS / DC / RST | GPIO9 / GPIO3 / GPIO14 | GPIO3 is a strapping pin, hardwired to the panel |
| LCD backlight | GPIO46 | LEDC, its own pin — also a strapping pin |
| Touch SDA / SCL | GPIO6 / GPIO7 | CST816D at `0x15` — but see the boot scan note below |
| Touch INT / RST | GPIO5 / GPIO13 | |
| Encoder A / B | GPIO45 / GPIO42 | GPIO45 is a strapping pin |
| Encoder push switch | GPIO41 | active low |
| Power LED | GPIO40 | active low |
| LCD_3V3 / LEDA_3V3 | GPIO1 / GPIO2 | driven high on the 1.28"; see below |
| WS2812 ring data | GPIO48 | 8 LEDs on the 1.46", 5 on the 1.28" |
| WS2812 5 V gate | GPIO17 | **1.46" only** — high to power the ring |

On the **1.46"** the display is a **JD9855** driven with the **ST77961** register
set. ESPHome has no model for it, so the `init_sequence` in
[`display-dhr55146d.yaml`](packages/crowpanel-rotary/display-dhr55146d.yaml) is
converted from LovyanGFX's `Panel_ST77961`.

On the **1.28"** it is a **GC9A01**, which ESPHome already ships as
`model: GC9A01A`, so
[`display-dhe38128d.yaml`](packages/crowpanel-rotary/display-dhe38128d.yaml) has
no init sequence at all — just the panel model, `invert_colors: true` and the
BGR colour order, matching Elecrow's own LovyanGFX configuration for the board.
That model also mirrors X in the panel's MADCTL, which the touch transform has
to cancel — see **Which way up** below.

Elecrow's firmware for **both** boards drives GPIO1 and GPIO2 high, commented
"Both rails must be enabled before the LCD can accept display data". Only the
1.28" config does so, and the 1.46" needs no equivalent: with those rails left
alone it drives its panel and finds its touch controller at `0x15` on the first
scan, which it could only do if the controller were already powered. They are
evidently tied high in hardware on that board, so driving them there would add
code for no effect.

On the 1.28" the rails have to come up **before the I²C bus**, not merely before
the display. The touch controller is powered from them, and an unpowered slave
drags SCL low through its protection diodes, so a bus brought up first fails its
own recovery (`Recovery failed: SCL is held LOW`), scans no devices and stalls
setup for about 5.7 s. ESPHome sets `i2c` up at `setup_priority::BUS` (1000) and
a `gpio` switch at `HARDWARE` (800) — early enough for the display at `DATA`
(600), too late for the bus. So the rails are raised from an `on_boot` at
priority 1200 (`POWER`) instead of from a switch, which is also the honest
shape: a rail that has to stay on is not worth exposing as switchable.

One boot-log quirk, and it differs by board: the 1.46" scan reports the touch
controller at `0x15`, as you would expect, but the 1.28" reports `0x6A`. On that
board the controller is powered from the rails raised at priority 1200, barely
ahead of the bus at 1000, so the scan catches it still in its bootloader — which
answers at `0x6A` — and it only reaches `0x15` once the touchscreen component
drives its reset line. On either board the `Chip type: CST816D` line in the same
banner is what proves the bus and the controller work.

Present on the board but **not driven by these configs**:

- A second, level-shifted I²C bus on GPIO38/GPIO39, broken out to a 4-pin JST
  connector for your own peripherals — note that this is *not* the touch bus

### Which way up

Each device config sets `lvgl_rotation` to suit how its panel is mounted, and the
touch transform has to be set to match by hand. Both are substitutions at the top
of the device config:

| | 1.46" — `DHR55146D` | 1.28" — `DHE38128D` |
| --- | --- | --- |
| `lvgl_rotation` | `90` | `270` |
| `touch_swap_xy` | `true` | `true` |
| `touch_mirror_x` | `false` | `true` |
| `touch_mirror_y` | `true` | `true` |

`lvgl_rotation` is **clockwise**, so `270` is a quarter turn anticlockwise. On
both panels `mipi_spi` reports hardware rotation and hands the angle to the panel
as MADCTL bits, so the frame is turned round in the display controller rather
than in software — there is no rotate buffer and no cost per frame.

The touch controller knows nothing about any of that and goes on reporting
panel-native coordinates, so the transform in
[`touch.yaml`](packages/crowpanel-rotary/touch.yaml) is what brings the two back
into agreement. It swaps axes first and mirrors second, which gives:

| `lvgl_rotation` | `swap_xy` | `mirror_x` | `mirror_y` |
| --- | --- | --- | --- |
| `0` | false | false | false |
| `90` | true | false | true |
| `180` | false | true | true |
| `270` | true | true | false |

Those rows assume the panel's base MADCTL mirrors nothing, which holds for the
1.46" but **not** for the 1.28": ESPHome's `GC9A01A` model mirrors X, so that
board carries one standing mirror on top of the row — and because `270` swaps the
axes, that mirror lands on Y rather than X. Hence `mirror_y: true` on both boards
for different reasons.

Get it wrong and the picture is still fine; it is the **swipes** that come out
reversed or on the wrong axis. The `Last Touch Gesture` diagnostic sensor and the
`Release: swipe left, moved (-91, 4) in 180 ms` debug lines are the quickest way
to see which.

One thing to know before putting a gesture on an LVGL widget: LVGL rotates its
own pointer input as well, whatever the rotation type, so with a non-zero
rotation it sees these already-rotated coordinates and rotates them a second
time. That is inert today — every widget in the UI is `clickable: false` and the
gesture classifier is the only consumer — but it has to be resolved before the
first clickable widget, most likely by leaving the transform at its defaults and
rotating the deltas in the classifier instead.

### Cover art colours on the LED ring

The WS2812 ring behind the knob follows the artwork: every time a new cover
decodes, [`leds.yaml`](packages/crowpanel-rotary/leds.yaml) picks its dominant
colour and fades the ring to it. Playback stopping clears the artwork and fades
the ring out, and it goes dark with the screen.

Sendspin would be the right source for this. The protocol has a **colour role**
that sends an audio-derived palette — `primary`, `accent`, contrast-checked
`background_dark` / `background_light` and matching foregrounds — with a
timestamp to apply it on, and the role is implemented in the `sendspin-cpp`
library ESPHome pins. ESPHome does not expose it: `components/sendspin/__init__.py`
sets `CONFIG_SENDSPIN_ENABLE_COLOR` to `False` unconditionally, commented "not
yet wired up in ESPHome", which keeps the role out of the build entirely, and
`sendspin_hub.h` has no callback to subscribe to either. There is no
configuration that turns it on.

So the colour is worked out on the device instead, in
[`cover_color.h`](packages/crowpanel-rotary/cover_color.h), from the frame that
was decoded for the screen anyway. It is a weighted hue histogram rather than an
average: averaging RGB over a whole image pulls everything towards grey, so each
sampled pixel instead votes for one of 24 hue buckets, weighted by how colourful
and how bright it is, and the winning bucket is averaged. Buckets are scored
together with their neighbours so a hue near a bucket edge is not split in two.
Greys and near-blacks carry no hue and are skipped, so a black-and-white cover
produces no winner and the ring falls back to white rather than to an invented
colour. Sampling every 4th pixel is 3600 samples of a 240×240 frame and 8100 of
a 360×360 one, once per artwork change.

This is **not** the same feature wearing a different hat: one colour from the
cover image is not a contrast-checked palette derived from the audio. If ESPHome
ever exposes the colour role, `cover_color.h` is what it replaces.

While **LEDs Follow Cover Art** is on, that automation owns the ring's colour,
brightness and on/off state, and overwrites anything set by hand on the next
track. Turn the switch off to drive the ring from Home Assistant yourself. The
brightness it uses is `led_brightness`, a 0–1 substitution rather than the usual
percentage because a lambda sets it.

Only two things differ between the boards: `led_count`, set in each device
config (8 on the 1.46", 5 on the 1.28"), and the 1.46"'s 5 V gate on GPIO17,
which is why that config also includes
[`leds-power-gate.yaml`](packages/crowpanel-rotary/leds-power-gate.yaml). Get
the gate wrong and the ring simply stays dark; get the count wrong and it lights
the wrong number of LEDs, neither of which reports an error.

### Controls

The knob and the touch panel both drive the same actions.

| Input | On the player | On a list | On the lights screen |
| --- | --- | --- | --- |
| Turn knob | volume | move the selection | previous / next colour |
| Press knob | play / pause | play or trigger the selected item | lights on / off |
| Hold knob | next screen | next screen | next screen |
| Swipe left / right | previous / next screen | previous / next screen | previous / next screen |
| Swipe up / down | volume | volume | brightness |
| Tap | — | — | — |

Screens are a cycle: player → each list → each other screen → player. The knob
hold only goes forwards; a horizontal swipe goes either way and wraps at both
ends, so swiping back from the player opens the last screen directly.

The player counts as **one** stop, not two — it shows the cover art while the
group is playing and the clock otherwise.

| Browse list | Lights | Clock |
| --- | --- | --- |
| <img width="2000" height="1500" alt="image" src="https://github.com/user-attachments/assets/72885e96-7a7f-4aa4-a484-c704ffebe5ce" /> | <img width="2000" height="1500" alt="image" src="https://github.com/user-attachments/assets/f2af7805-8696-4de1-bfb2-b31099f319ea" /> | <img width="2000" height="1500" alt="image" src="https://github.com/user-attachments/assets/cf599770-f08d-47d6-978a-ca06b3391981" /> |

### Cases and stands

Printable parts for both panels are in [`hardware/3d/`](hardware/3d/) — a desk
stand and a back mount for each size, named as the models were. Only the STLs
are here, with no source CAD, so a change means re-modelling rather than editing
a parameter.

| Part | Panel | File | Size |
| --- | --- | --- | --- |
| Tilted desk stand | 1.46" | [`Elecrow-1.46-StandTilt2-v4.stl`](hardware/3d/Elecrow-1.46-StandTilt2-v4.stl) | Ø84 × 42 mm |
| Back mount | 1.46" | [`Elecrow-1.46-BackMount-v4.stl`](hardware/3d/Elecrow-1.46-BackMount-v4.stl) | Ø60 × 37.5 mm |
| Desk stand | 1.28" | [`Elecrow-1.28-StandV5-v1.stl`](hardware/3d/Elecrow-1.28-StandV5-v1.stl) | Ø84 × 42 mm |
| Back mount | 1.28" | [`Elecrow-1.28-BackMount128-v1.stl`](hardware/3d/Elecrow-1.28-BackMount128-v1.stl) | Ø46 × 39.5 mm |

The two stands have the same Ø84 × 42 mm outer size, so they print alike and take
the same desk space, but each is cut for its own panel. The back mounts follow
each panel's own diameter instead.

All four are exported **Y-up** — the round footprint lies in XZ and the parts
rise along Y — so a Z-up slicer imports them on their side and they need a 90°
rotation onto their flat face before slicing.

| 1.46" — `DHR55146D` | 1.28" — `DHE38128D` |
| --- | --- |
| <img width="1404" height="1019" alt="image" src="https://github.com/user-attachments/assets/fca36e3e-8a2b-4873-8fc5-851524ce6550" /> |  <img width="1301" height="1007" alt="Screenshot 2026-12-08 at 13 06 41" src="https://github.com/user-attachments/assets/734de16e-7508-46f7-a8ca-3e9fe3929222" /> 
| <img width="1424" height="1072" alt="image" src="https://github.com/user-attachments/assets/e3f3d25e-232b-452a-90a4-db3e4aa415e1" /> | <img width="1228" height="1028" alt="image" src="https://github.com/user-attachments/assets/d4cae936-1039-4eab-835b-5ca7670b5dc9" /> 

### Not implemented

- **Deep sleep.** On the ESP32-S3 only GPIO0–21 are RTC pins, and every knob pin
  (41, 42, 45) is outside that range, so none of them can wake the chip. Only
  the backlight is switched off, and that is off by default since the board is
  USB powered. The touch INT line on GPIO5 *is* an RTC pin, so this is possible
  if you wire wake-up to touch instead.
- **Previous / next track and seek.** On the button-based remote these were a
  double click and a long press, which a single knob cannot offer. A spare
  gesture is the obvious home for them.

### Packages

Later packages `!extend` earlier ones, so the include order in the device config
matters.

| Package | Role |
| --- | --- |
| [`input-knob.yaml`](packages/crowpanel-rotary/input-knob.yaml) | Maps the encoder onto the four button sensors the other packages expect |
| [`display-dhr55146d.yaml`](packages/crowpanel-rotary/display-dhr55146d.yaml) | 1.46": SPI bus, the JD9855 panel and its init sequence, backlight, power LED |
| [`display-dhe38128d.yaml`](packages/crowpanel-rotary/display-dhe38128d.yaml) | 1.28": the same, for the GC9A01 panel, plus the two LCD power rails |
| [`geometry-360.yaml`](packages/crowpanel-rotary/geometry-360.yaml), [`geometry-240.yaml`](packages/crowpanel-rotary/geometry-240.yaml) | Every pixel and font size the UI packages lay themselves out with |
| [`sendspin-addon-display.yaml`](packages/crowpanel-rotary/sendspin-addon-display.yaml) | LVGL setup, fonts, cover art, the playback and clock pages |
| [`sendspin-addon-knob.yaml`](packages/crowpanel-rotary/sendspin-addon-knob.yaml) | Volume and play/pause on the knob |
| [`browse.yaml`](packages/crowpanel-rotary/browse.yaml) | The screen cycle, the virtual list, and the inactivity timeout |
| [`somafm-stations.yaml`](packages/crowpanel-rotary/somafm-stations.yaml) | 46 SomaFM channels, logos fetched at compile time |
| [`bbc-stations.yaml`](packages/crowpanel-rotary/bbc-stations.yaml) | BBC shows, as Music Assistant library URIs |
| [`ambient-scenes.yaml`](packages/crowpanel-rotary/ambient-scenes.yaml) | Scene automations, with icon glyphs instead of images |
| [`lights.yaml`](packages/crowpanel-rotary/lights.yaml) | The lights screen |
| [`touch.yaml`](packages/crowpanel-rotary/touch.yaml) | Touch controller, and swipe/tap recognition |
| [`touch-actions.yaml`](packages/crowpanel-rotary/touch-actions.yaml) | What each gesture does |
| [`display-sleep.yaml`](packages/crowpanel-rotary/display-sleep.yaml) | Backlight timeout, off by default |
| [`leds.yaml`](packages/crowpanel-rotary/leds.yaml) | The WS2812 ring, coloured from the cover art |
| [`leds-power-gate.yaml`](packages/crowpanel-rotary/leds-power-gate.yaml) | 1.46" only: the ring's 5 V gate on GPIO17 |

The browse list is **virtual**: five fixed LVGL rows are refilled as the
selection moves, so a long list costs no extra display memory.

Gesture recognition is done on the raw touchscreen triggers rather than LVGL's
`on_swipe_*`, so it works on every page without touching any page definition.
Thresholds are all substitutions at the top of `touch.yaml`, and the two swipe
distances are derived from `screen_size`, so a flick covering the same fraction
of the glass means the same thing on either panel.

### Porting to another round panel

The UI packages contain no pixel counts of their own: every size comes from a
geometry package, and a missing token is a config-time error rather than a
silently broken layout. A third round panel is therefore two new files — a
display package and a `geometry-<size>.yaml` — and a device config that includes
them in place of the pair above. `geometry-240.yaml` is `geometry-360.yaml` at
two thirds the size and documents the handful of places where a uniform scale
had to be nudged, mostly pills whose rounded corners only just clear the glass.

---

## Logitech Pure-Fi dock — `logitech-purefi-screen.yaml`

<img width="2000" height="1500" alt="image" src="https://github.com/user-attachments/assets/b45e92d6-98bd-4caa-8ae7-8c6a776e5935" />

A Logitech Pure-Fi speaker dock with its electronics replaced by an ESP32,
turning it into a network speaker with a local display. It pulls the audio and
light packages from
[sonocotta/esparagus-media-center](https://github.com/sonocotta/esparagus-media-center)
over the network and adds three local ones:

| Package | Role |
| --- | --- |
| [`sendspin-screen-only.yaml`](packages/sendspin-screen-only.yaml) | Sendspin media player |
| [`logitech-purefi-screen--display.yaml`](packages/logitech-purefi-screen--display.yaml) | The TFT UI |
| [`logitech-purefi-screen--ir.yaml`](packages/logitech-purefi-screen--ir.yaml) | IR receiver for the original remote |

It has I²S audio out, an SPI TFT, a WS2812 indicator, and a weather forecast
pulled from Home Assistant.

The board's touch controller and SD card slot share the display's SPI bus, and
this config only parks their chip-select lines with a GPIO switch each rather
than using them — so neither is wired up as a component. `batt_sense_pin`
(GPIO34) is likewise declared but has no sensor on it yet.

---

## LED matrix clocks — `led-matrix-clock-01.yaml`, `led-matrix-clock-02.yaml`

<img width="1092" height="749" alt="image" src="https://github.com/user-attachments/assets/50a950b4-62fd-4512-8d99-dbbb208b8fe4" />

An ESP8266 driving four chained MAX7219 8×8 modules — a 32×8 display. The two
files are the same device twice, differing only in name, night-mode hours and
whether kids mode defaults on.

Within each minute the display cycles:

- **0–25 s and 30–55 s** — the time, with a blinking colon
- **25–30 s** — the date
- **55–60 s** — the outside temperature and a weather glyph

Before that it shows a Wi-Fi icon while disconnected and a clock icon until SNTP
has synced. **Kids mode** replaces everything with a sleeping-face glyph between
`night_start_hour` and `night_end_hour`, as a "stay in bed" signal; it is
exposed as a switch in Home Assistant.

Fonts live in [`fonts/`](fonts/): `pixelmix.ttf` for the digits and the Material
Design Icons webfont for the glyphs.

---

## Making these your own

Every config assumes Home Assistant entities from the author's own setup. At
minimum, change these:

| Config | Substitution | Currently |
| --- | --- | --- |
| Knob remote | `lvgl_rotation` and the three `touch_*` transforms | set for the author's own mounting; see **Which way up** |
| Knob remote | `sendspin_resume_entity` | `media_player.living_room` |
| Knob remote | `lights_entities`, `lights_state_entity` | three named lights |
| Knob remote | the `automation.ambient_*` ids in `ambient-scenes.yaml` | scene automations |
| Dock, clocks | `weather.forecast_home` and `sensor.weather_forecast_*` | a weather integration |

`name:` in each config is the ESPHome node name and must be unique on your
network. The clock and dock configs still carry their generated
`esphome-web-xxxxxx` names.

The knob remote needs **"Allow the device to perform Home Assistant actions"**
enabled for it in Home Assistant. Without it, selecting a station appears to do
nothing at all: `homeassistant.action` is never dispatched, so neither the
success nor the error branch runs, and the loading spinner just times out.

---

## Credits

- Panel init sequence adapted from
  [LovyanGFX](https://github.com/lovyan03/LovyanGFX) (`Panel_ST77961`)
- Board pinouts from
  [Elecrow's CrowPanel 1.46" repository](https://github.com/Elecrow-RD)
- The square Sendspin remote this one was ported from:
  [anabolyc/esp8266-radio-box](https://github.com/anabolyc/esp8266-radio-box)
- Icons: [Material Design Icons](https://pictogrammers.com/library/mdi/)

---

## License

[GPL-3.0](LICENSE).

The bundled fonts in [fonts/](fonts/) and the icon and artwork URLs the configs
fetch at compile time are third-party assets and keep their own terms.
