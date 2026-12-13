# Open chamber heater and exhaust system for the Snapmaker U1: build notes

Goal: an open-source, buildable chamber heater and exhaust system for the Snapmaker U1, better than the BIQU Panda Breath and good enough that people want to copy it. Planned as an entry for Snapmaker's innovation contest. Works standalone over Wi‑Fi (built-in web page); Home Assistant is optional.

## Design v7: UFO abduction scene (from the user's sketches, 2026-12-13)
Style inspiration: a stained-glass-style UFO (bold dark outlines, banded saucer, glowing beam). The design must stay ORIGINAL; that artwork belongs to another artist. Use the technique (dark structural "leading" lines with translucent color panels lit from behind), not the specific piece.

### Top assembly on the PopCap lid
- **Base plate** on the lid top: an abduction scene with a farmer (pitchfork) and a cow, plus other figurines. LED strips on its UNDERSIDE shine down through the clear lid (outside the chamber, so the LEDs run cooler).
- **Inside the chamber:** only a flange. It has two intake holes (one per exhaust system), about 8 screws clamping the acrylic with a large bearing area, and the top probe and VOC sensor in an intake.
- **Tractor beam housing** (translucent and lit) rises from the base plate. A center divider plate makes it two completely separate exhaust systems, each with its own fan above its own HEPA + carbon filter. A slide-on hatch at the BACK of the beam covers only the filter area, leaving room for wiring.
- **Saucer:** the M5 Dial in the center porthole, an illuminated LED-light push button in the left porthole, and a status light in the right porthole. Rim lights.
- **Exhaust dome** on top: grille split by a divider fin that sticks up past the dome, so the two exhausts stay separate all the way out.
- **Assembly:** durable screwed construction with heat-set inserts everywhere it makes sense, and everything accessible. It must stay rigid when the lid is lifted and tilted to the side.

### Two exhaust systems: separate airflow, integrated control (user preference, 2026-12-13)
- **System 1 (factory):** fan powered and run by the U1's factory 6-pin purifier port (pigtail with the cover-detect resistor). The printer's own top-cover controls run it.
- **Isolated integration:** nothing from the Dial's circuits connects electrically to the factory port.
  - **Override relay:** a NORMALLY-CLOSED relay contact in the factory fan's +24V line. The Dial energizes the coil to stop fan 1 (for example, while heating). If the controller is off, unplugged or failed, the contact stays closed and fan 1 behaves exactly like stock.
  - **Tach sense:** fan 1's tach goes through an optocoupler to a Dial input, so the Dial knows when fan 1 runs and shows its RPM.
  - The Dial can only stop fan 1, never force it on. For venting, the Dial uses fan 2.
  - **Optional:** read the printer state over the network through Moonraker.
- **System 2:** fan controlled by the Dial.
- **Airflow:** two fully separate, SEALED paths, so nothing short-circuits or pulls room air instead of chamber air (user requirement).
  - Each system is its own duct from its own flange intake to its own outlet. The divider plate runs full height and is sealed with a TPU strip; the divider fin continues above the dome.
  - TPU gaskets (printable on the U1) at the flange/lid, base/lid and beam/saucer joints, and on the filter hatch.
  - Each filter sits in a lip-sealed frame so air can't bypass it.
  - A gravity backdraft flap at each outlet. When only one fan runs, the chamber goes slightly negative, and the flap stops room air from being pulled backward down the idle system's duct.
  - Make-up air comes only through the printer's bottom vents, by design.
- **Pins:** the Dial's Grove pins are all used, so the relay coil goes on a spare PCA9685 channel and the opto output goes to an I2C GPIO expander (or the 0x41 PCA board's companion expander) in the saucer.

### Cables off the lid
- They exit the back of the base plate and run down the lid's rear in a clip-on printed channel, with quick-disconnects at the bottom edge and a service loop long enough to tilt the lid.
- The factory fan's cable gets its own separate run with enough slack, ideally ending in a magnetic breakaway connector so a forgotten cable separates instead of damaging the factory port.

### Heater module
- A futuristic twin module from the user's sketch: two round heat-outlet pods joined by a bridge, side arms ending in round intake grilles, standing on two feet that screw into the existing chamber-floor screw holes (the ones that held the plate). It sits against the rear wall.
- Holds 2 × GOTOTOP 24V 150W PTC fan heaters. Each has two lead pairs (element and fan), so 8 wires total, plus the outlet probes.
- **Cable:** one combined harness exits down through one foot and the floor, and splits at the barn into an XT30 per element plus a GX12 for the fans and probes.
- A 95°C thermal fuse on each element, inside the module.

### Barn power base
- On the bench 10–12" to the right of the printer. A printed red barn (fits the scene) holding the Mean Well LRS-350-24, a fused IEC inlet with a switch, the heater MOSFETs and the PCA9685. Louvered "barn slat" vents for the supply's fan. A silo holds a status light.
- **Decision:** power and heater switching live in the BARN; the saucer holds only the low-current parts (Dial, the system-2 fan relay and PWM, LED drivers, sensors). Heater current never goes up to the lid.
- **Safety:** the PCA9685 holds its last outputs if the data link drops. Wire its OE (output-enable) pin with a pull-up in the barn and drive it low from the Dial over the cable. If the cable is unplugged or the Dial stops, all outputs, including the heaters, turn OFF.
- **Cable** from the barn to the lid: 24V, GND, SDA, SCL, OE, 1-Wire, plus spares, on a GX16 8-pin. A second small PCA9685 (address 0x41) in the saucer can drive the LEDs locally, keeping the cable small. I2C runs at 50 kHz; add a P82B715 extender if needed.

### Display choice
- **Staying with the M5Stack Dial:** 6–36V input runs straight from 24V, Grove ports, a buzzer, mature ESPHome support. The kiosk's CrowPanel-style 2.1" knob has a bigger screen but needs 5V and has fewer usable pins. Both run ESPHome, so mixing brands costs nothing in software.
- **Lighting:** add a small I2C ambient-light sensor (BH1750 or VEML7700) to auto-dim the display and LEDs. Room and scene lighting (RGB/W strips) is driven from PCA9685 channels.

### Colors (4 per print job; figurines can be separate jobs)
Stained-glass approach: black for structure and outlines, translucent blue (saucer bands), translucent orange/yellow (beam, glowing), and white or clear (dome, cow). Farmer and barn can use red in a separate job.

## Electronics decisions (unchanged)
- Firmware: `claude/u1-chamber-dial.yaml` (needs updating: remove the fan-1 tach interlock, add the top probe, OE fail-safe, button, light sensor, LED channels).
- Heating: staged (both run during warm-up, B starts 5 s after A; A alone holds). Setpoint capped at 60°C, cutoff at 65°C.
- Fan 2: Noctua NF-F12 iPPC-24V-2000 (4-pin), high-side relay for power, 25 kHz PWM from G2.
- Probes: 4 × DS18B20 (chamber at bed height on the frame, heater A outlet, heater B outlet, top of chamber), 3.3V only.
- Safety: thermal fuses, firmware cutoffs, heater fan run-on, alarm, a cover-lift reed switch, the OE fail-safe.

## Open items
- **Measurements:** the lid's sunken top (W × D × recess depth) and acrylic thickness; the floor screw-hole spacing and thread for the heater feet; the space behind the bed; the cable length from the lid to the factory connector.
- **The factory 6-pin pinout and plug type.**
- **Contest (Snapmaker U1 Innovation Fund, Phase 2):** submit as a topic in the Phase 2 category on the Snapmaker Forum (embedded template). Submissions close Dec 24, 2026 at 23:59 UTC (6:59 PM Eastern), and the post can be updated until then. The community vote opens about a week before Dec 25 and closes Jan 3; winners are announced Jan 14. Scoring: 80% technical committee (innovation, technical depth, completeness validated on a real U1 with docs, U1 ecosystem contribution) and 20% community vote. Prizes are $5K ×3, $3K ×7 and $1.5K ×10; you keep your IP, and open or closed source are both allowed. A related entry already exists: "DragonBreath", open firmware for the Panda Breath.
- **Figurine list and color choices.**
- **License and project name.**
