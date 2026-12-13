# U1 Tractor Beam: open-source chamber heater + dual sealed exhaust for the Snapmaker U1

**Licenses:** CERN-OHL-S v2 (hardware) · MIT (firmware) · CC BY-SA 4.0 (models and docs). See [LICENSE.md](LICENSE.md).

> Entry in the Snapmaker U1 Innovation Fund, Phase 2. Status: concept complete, build in progress on a real U1.

![Concept overview](docs/images/01-hero.png)

## In one sentence
A complete, open-source chamber climate system for the U1. It has a staged 300 W heater, two fully separate filtered exhaust systems (one still driven by the U1's own purifier port), lid lighting, air-quality and humidity sensing, and a rotary touchscreen controller. It's all housed in a printed UFO-abduction scene that uses all four U1 toolheads at once.

## Why
Printing ABS, ASA and other engineering filaments on the U1 calls for a warm, stable chamber and a safe way to get the fumes out. Today that usually means a closed commercial heater, a separate purifier, and fans that know nothing about each other. I wanted one system that:

- **heats the chamber properly** and holds the temperature
- **vents and filters** without short-circuiting room air
- **keeps the U1's factory fan control working**
- **runs standalone**, with Wi‑Fi and Home Assistant as optional extras
- **is fully open**, so other U1 owners can build it, fix it and improve it

## What it does
- **Staged heating:** two 24 V 150 W PTC heaters warm up at 300 W, then hold on 150 W. The second heater starts 5 s after the first, so their startup surges never stack.
- **Two sealed exhaust paths:** each has its own intake, HEPA + carbon filter, Noctua fan, backdraft flap and outlet, separated by a full-height divider and TPU gaskets. Make-up air comes only through the U1's bottom vents.
- **The factory fan stays the printer's:** System 1 plugs into the U1's 6-pin purifier port, so the printer's own controls run it. The controller can only stop it (normally-closed relay) and see it running (optocoupler), with no electrical connection between them. With the controller off, it behaves exactly like stock.
- **Air quality:** a VOC sensor triggers venting automatically and drives the post-print purge.
- **Dry mode:** holds about 55 °C until the humidity sensor says the filament is dry.
- **Lid lighting:** LED strips under the base plate shine down through the clear PopCap lid, with their own button.
- **Controls:** rotary touchscreen (M5Stack Dial), a built-in web page, and Home Assistant as an option.
- **Modes in color:** heat, vent, purge and dry each show in their own color on the rim lights, beam glow and status light. Red flash means a fault.

![Cross-section](docs/images/02-section.png)

## How it's built
**Top unit (on the lid):** a flying saucer over a translucent "tractor beam" housing that holds the two fan and filter paths, standing on a base plate with a farmer, a cow and other abduction-scene figurines.
- **Inside the chamber:** only a slim flange with the two intakes and the top-of-chamber probe and VOC sensor.
- **Assembly:** screwed with heat-set inserts, so the whole unit stays rigid when the lid is lifted and tilted.
- **Filter access:** a rear slide-off hatch.
- **Exhaust:** the dome is split by a divider fin and is ready for a duct.

**Heater module:** a twin-pod printed module on two feet that screw into the chamber floor's existing screw holes, against the rear wall. It has side intakes, front heat outlets and outlet temperature probes, and its cable leaves down through one foot.

**Barn power base:** a printed barn on the bench that holds the genuine Mean Well LRS-350-24, a fused power inlet with a switch, and the heater drivers. Heater current never goes up to the lid. One cable (GX16, with a quick-disconnect at the lid edge) carries 24 V and the control signals.

![System wiring](docs/images/03-system.png)

## Safety
- **Thermal fuses:** a 95 °C fuse in series with each heater element, independent of all software.
- **Firmware cutoffs:** heat shuts off on chamber over-temperature, a runaway heater outlet temperature (a sign of fan failure), or a lost sensor. The heater fans run on after every heat cycle.
- **Fail-safe outputs:** the output board's enable line is pulled to OFF in the barn and held ON only by the controller, so unplugging the lid cable or a controller crash turns every output off.
- **Cover switch:** a cover-lift switch cuts the heat.
- **Mains:** stays inside the Mean Well supply. Builders only touch 24 V.

![Airflow and modes](docs/images/04-modes.png)

## Using all four toolheads
- **Black:** structural "leading" lines and frames.
- **Translucent blue:** the saucer bands.
- **Translucent orange/yellow:** the glowing tractor beam.
- **White:** the dome and the cow.
- **TPU:** gaskets printed in the same job.

The translucent parts double as light guides for the mode lighting.

## What I'm sharing
- All CAD (STEP plus parametric source) and print-ready 3MF files
- ESPHome firmware, ready to flash from a browser
- Wiring diagrams, a bill of materials with alternatives, an assembly guide, and a drilling template for the lid

## Repository layout
| Folder | Contents |
|---|---|
| `firmware/` | ESPHome config for the M5Stack Dial controller (`chamber-dial.yaml`) and `secrets.example.yaml` |
| `hardware/` | CAD, STEP and 3MF print files (coming as the build progresses) |
| `docs/` | Build notes, concept images and their SVG sources |

### Flashing the firmware
1. Install [ESPHome](https://esphome.io).
2. Copy `firmware/secrets.example.yaml` to `firmware/secrets.yaml` and add your Wi-Fi details.
3. Run `esphome run firmware/chamber-dial.yaml` with the Dial connected over USB-C.
4. On first boot, copy the DS18B20 probe addresses from the log into the config.

> The current firmware is the v0.1 bench-test version. It's being updated for the v0.7 design (factory-fan override, output fail-safe, light button, sensors and modes).

## Status and roadmap
- [x] Concept, architecture and safety design
- [x] Controller firmware (ESPHome) drafted
- [ ] Bench test: Dial, heaters, exhaust fan and probes *(in progress)*
- [ ] Heater module printed and validated on my U1, with temperature logs
- [ ] Top unit and barn printed
- [ ] Full documentation and files published

I'll keep updating this post with photos, video, temperature graphs and files as the build progresses.

## Validation plan
- Chamber warm-up curves (time to 45/50/55 °C) and hold stability
- Temperature difference between bed height and the top of the chamber
- VOC levels before and after purge
- Factory fan behavior with the controller off (should be identical to stock)
- Fault tests: a pulled probe, a stopped heater fan, an unplugged lid cable

---
*Concept images are renders of the design. Photos of the real build will be added as it comes together.*
