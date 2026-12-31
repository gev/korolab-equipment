# Korolab Equipment

The Flutter gallery and the Haskell exporter use the same parametric models in `glue/`. Each model defines the geometry, materials and artwork for the flat preview, interactive 3D view, SVG and GLB.

## Catalog

`glue/catalog.glue` defines 24 entries in display and export order. The catalog contains six DIN modules, three sensors, SoundBox, TouchPanel, MIX-H, eight assembled switches and four wall outlets. Switch bases and heads are available separately in Glue.

`glue/main.glue` opens DIM12 and overlays a scrollable strip of flat previews at the bottom of the 3D view. Selecting a preview changes the model while preserving the camera angle and zoom. The gallery follows the system theme and keeps the selected model by name when the theme changes.

| Palette | Glass face | AT and outlet faces | Glass buttons | AT light strips |
| --- | --- | --- | --- | --- |
| Flutter light | Milky gray | Silver | White | White |
| Flutter dark | Black | Black | White | White |
| SVG and GLB batch export | Black | Black | Ivory | White |

The gallery calls `models-with-colors` with the glass color, the aluminum color and a shared backlight color. The Haskell exporter reads `models` with the fixed export palette. Both use the same model names and order.

## DIN modules

| Model | Module | Value | Upper row | Lower row | Contacts |
| --- | --- | --- | --- | --- | ---: |
| DIM12 | `dins.dim12` | `dim12` | 6 × 2P | 5 × 2P, 3P for 12/L/N, 4P for RSS | 29 |
| Relay12 | `dins.relay12` | `relay12` | 6 × 2P | 6 × 2P, 4P for RSS | 28 |
| Hub4 | `dins.hub4` | `hub4` | 3P, 6P, 6P, 4P | 4 × 3P, 2P for 24 V | 33 |
| LED12 | `dins.led12` | `led12` | 6 × 2P | 6 × 2P, 4P for RSS | 28 |
| MIX12_6 | `dins.mix12_6` | `mix12_6` | 3 × 6P | 6 × 2P, 4P for RSS | 34 |
| SRV | `dins.srv` | `srv` | 3P, 6P, 6P, 4P | 4 × 3P, 2P for 24 V | 33 |

- `glue/dins/` contains the assemblies, indicator colors and terminal positions. Each model has its own `markings.glue` file. DIM12, Relay12 and LED12 share the RSS, +, −, A and B outlines in `glue/components/din6/rss.glue`.
- LED12 has two groups of three PWM terminal blocks in each row. The center spacing increases from 12 to 14 mm between groups. The lower row ends with a four-pole RSS connector.
- MIX12_6 groups twelve digital inputs into three six-pole blocks at 32 mm intervals. Each block has four inputs and two power contacts. The lower row carries six relay outputs and a four-pole RSS connector.
- Hub4 has four upper terminal blocks labeled 1W, DI, PWM and LA. The lower row carries four RS-485 ports and the 24 V supply.
- SRV has a green indicator, four upper blocks labeled 1W, DI, PWM and LA, four RSM blocks labeled A/B/G and a 24 V connector. Its Ethernet port sits on the side wall above the RSM blocks.

## Sensors

| Model | Module | Value | Diameter × height |
| --- | --- | --- | --- |
| Doppler 1 | `sensors.doppler` | `doppler1` | 78.8 × 35.4 mm |
| Doppler 5 | `sensors.doppler` | `doppler5` | 78.8 × 57 mm |
| LKG | `sensors.lkg` | `lkg` | 38 × 12.5 mm |

The flat and conical Doppler heads are white plastic. Both models use one graphite plastic base with two mounting clips, two screw tips and three rear plugs at 3.81 mm pitch. Each plug has stepped wire entries and slotted screws. Their rear labels match in the two STL assemblies. The flat and conical heads meet the base at the same height of 32 mm. The conical head accounts for the 1 mm difference between the source assemblies.

The LKG enclosure is silver anodized aluminum. It has a red ring with a 15 mm inner diameter and a 21 mm outer diameter. The 1 mm rear wall has a 4 mm central cable outlet and a 3 mm opening 5 mm to its left. Both open into a cavity above the circuit board. The STL assembly omits the cable.

## Audio

The `multimedia.soundbox` module exports SoundBox 4|50 as `soundbox`. The enclosure follows the [published dimensions](https://korolab.pro/audio-multi-room) of 160 × 160 × 40 mm. Four two-pole speaker plugs extend the depth to 171.49 mm. They use the same `terminal` component as the DIN modules.

The supplied renders determine the corner radius, grille pattern, connector positions and lid lettering. The recessed power inlet has two steel pins. The RJ45 socket has eight copper contacts. Their internal depths and contact shapes are approximate. The lid and base share the same two 57-hole grilles. A single opening pattern reveals two circuit boards. Each board has traces on both sides and two raised chips. The board dimensions, component placement and trace patterns are illustrative.

## TouchPanel

The `panels.touch10` module exports `touch10` and the `touch-panel` constructor. The Touch10 STL assembly measures 258 × 176 × 37.5 mm including the four rear magnets. The enclosure consists of a silver anodized aluminum display frame and a graphite plastic rear cover. The two rear cover sections carry a 10 × 10 vent pattern. The side opening measures 33.2 × 13.2 mm. Two recessed RJ45 sockets sit behind it at a 16.6 mm pitch. The opening and board position follow the STL, while the port housings, contacts and LEDs are illustrative. Both frame ends have a 38 × 2 mm slot and a 2 mm round opening. The four steel magnets measure 20 × 3 mm each. The visible glass measures 255 × 173 mm with a 15 mm border around a 225 × 143 mm display.

```glue
(def touch10 (touch-panel (texture-asset "panels/touch10/flow.jpg")))
```

The supplied Flow screenshot is cropped to the window contents and resized to 1125 × 715 pixels. The image already matches the display aspect ratio. Replacing it leaves the geometry unchanged.

## Heating

`heating.mix-h` exports the closed MIX-H controller as `mix-h`. The 190 × 59 × 42.1 mm enclosure has 5 mm corner radii. The rear cable entry widens from 150 mm to 162 mm at the edge. The base has nine mounting holes. Each of the four lid bores has a 6.6 mm counterbore 16 mm deep and a 3.3 mm passage below it. The lid lettering follows the STL contours. The PCB and nine simplified terminal blocks follow their positions in the assembly. All nine terminal blocks have recessed metal screws. The seven blocks facing the cable entry have stepped wire ports. The inner shield is omitted to keep the terminals visible through the cable opening. The manifold and external hardware are omitted.

## Glass switches

Each Glass assembly combines `bottom` from `switches.bottom` with a removable head from `switches.glass`. The `smart` constructor in `switches.smart` accepts the same base with any Glass or AT head.

| Assembly | `switches.smart` | `switches.glass` | Head constructor |
| --- | --- | --- | --- |
| Smart 2G | `smart-2g` | `top-2g` | `glass-2g` |
| Smart 4G | `smart-4g` | `top-4g` | `glass-4g` |
| Smart 4GD | `smart-4gd` | `top-4gd` | `glass-4gd` |
| Smart 6G | `smart-6g` | `top-6g` | `glass-6g` |

Each head constructor accepts a glass color and a button backlight color. The standalone heads use black glass and ivory backlighting. The temperature display and status indicators on the 4GD keep their own colors.

```glue
(import switches.bottom)
(import switches.glass)
(import switches.smart)

(def blue-on-white (glass-4g white "#386889"))
(def example (smart bottom blue-on-white))
```

The Smart 4GD and Smart 6G STL assemblies share the same 94.4 × 94.4 × 29.5 mm base. The 100 × 100 × 4 mm glass and the connector fit give an overall depth of 33.5 mm. The 2G and 4G use the same envelope and the button layouts from the supplied renders. The rear legends follow the STL contours. The 1.6 mm rear cover has 21 vents, four stepped mounting holes and three cutouts around the four connectors. The connectors have 15 recessed metal pins in total.

The Glass switches, TouchPanel and Smart 4ATD display declare `:material "glass"` on the front face. The 3D viewer supplies the lights and reflections. Flat previews and SVG exports keep the artwork free of highlights.

## AT switches

Each AT head fits the same `switches.bottom` base as the Glass heads. The gallery shows complete assemblies. Each measures 100 × 100 × 33.5 mm.

| Assembly | `switches.smart` | `switches.at` | Head constructor |
| --- | --- | --- | --- |
| Smart 2AT | `smart-2at` | `top-2at` | `at-2` |
| Smart 4AT | `smart-4at` | `top-4at` | `at-4` |
| Smart 4ATD | `smart-4atd` | `top-4atd` | `at-4d` |
| Smart 6AT | `smart-6at` | `top-6at` | `at-6` |

The first argument sets the anodized aluminum color. Use `at-silver`, `at-black`, `at-gray`, `at-blue` or a custom `#RRGGBB` value. The second argument controls the recessed light strips. Standalone heads default to black with white light strips. The engraved symbols expose bare aluminum and have no backlight.

```glue
(import switches.at)
(import switches.bottom)
(import switches.smart)

(def example (smart bottom (at-4d at-silver "#FFFFFF")))
```

The key outlines and strip locations follow the 2AT, 4AT and 6AT STL assemblies. The model uses a 0.06 mm surface layer to show the engraving. The 4ATD layout uses the outer rows of the 6AT and the supplied front view. A single 100 × 32 mm black glass display replaces the middle keys. Its temperature and status graphics come from the Glass 4GD and keep their original colors in both themes.

## Wall outlets

Each model has a 100 × 100 mm anodized aluminum face, a graphite plastic mounting plate and a recessed rear housing. The 4 mm face, 95 mm mounting plate, 69 mm rear housing and overall depths are estimates from the supplied views. The rear surface is plain because the views show only the front and sides.

| Model | Module | Value | Approximate depth | Front |
| --- | --- | --- | ---: | --- |
| Ethernet | `sockets.ethernet` | `ethernet` | 34 mm | Four RJ45 sockets with copper contacts and indicator pairs |
| C13 | `sockets.c13` | `c13` | 41 mm | Four recessed three-slot inserts |
| Schuko | `sockets.schuko` | `schuko` | 57 mm | Round well with two pin holes |
| USB | `sockets.usb` | `usb` | 57 mm | The same Schuko well with a USB-C port above and below |

Standalone outlets default to black. Each module exports a `-with-color` constructor that changes the face color while preserving the insert materials.

```glue
(import sockets.usb)
(import components.housing)

(def example (usb-with-color silver-color))
```

## Shared components

- `glue/components/housing.glue` defines `housing-color` and `housing-material` for graphite plastic, including bevels and recesses. The anodized aluminum housings and silver AT keys share `silver-color`. The 3D lights provide the shading. Markings, indicators, connectors, glass and metal have their own colors.
- `glue/components/din6.glue` defines the stepped enclosure as a single closed profile. The model takes a width, indicator colors and artwork for three faces. The optional side panel houses a recessed RJ45 socket on Hub4 and SRV. The `din6-row` helper places three, five or six two-pole blocks at 12 mm intervals.
- `glue/components/terminal.glue` defines one terminal block with a configurable pole count and mounting height. Recessed slotted screws and stepped wire openings repeat at a 5 mm pitch. The screw heads sit 1.5 mm below the surface. The wire openings extend 6.9 mm into the block. The copper contact sits at the bottom of each opening. The walls retain their green finish.
- `glue/components/rj45.glue` defines recessed Ethernet sockets with a latch opening and eight copper contacts.
- `glue/sockets/body.glue` builds the common outlet housing and faceplate. Each outlet module supplies its depth, openings and inserts.

## Dimensions and colors

The DIN dimensions come from the Relay12, DIM12 and MIX12_6 v16, LED12 and SRV v17, and Hub4 v18 STL assemblies. Sensor profiles come from the Doppler, Doppler5 and LKG STL assemblies. All distances are in millimeters. The origin is centered in the rear bounding plane. X runs to the right, Y points up and Z points toward the viewer.

All DIN modules use the same terminal blocks with an 11.49 mm projection beyond the enclosure. Each DIN module measures 110 × 91.98 × 68.3 mm including the terminals. Terminal positions along the rail and mounting heights follow each assembly.

The DIN and Doppler enclosures omit circuit boards, seams and fine internal details. The Hub4 and SRV Ethernet sockets follow the 15 × 12.5 mm STL opening. The 9 mm socket depth and pin geometry are illustrative. The connector and label colors follow the supplied renders. DIN and sensor label contours come from the STL faces recessed by 0.01 mm. The SoundBox label follows the top view in the supplied renders.
