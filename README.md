# Korolab Equipment

The Flutter gallery and the Haskell exporter share the same Glue models in `glue/`.

| Model | Module | Value | Upper row | Lower row | Contacts |
| --- | --- | --- | --- | --- | ---: |
| DIM12 | `dins.dim12` | `dim12` | 6 × 2P | 5 × 2P, 3P for 12/L/N, 4P for RSS | 29 |
| Relay12 | `dins.relay12` | `relay12` | 6 × 2P | 6 × 2P, 4P for RSS | 28 |
| HUB4 | `dins.hub4` | `hub4` | None | 4 × 3P, 2P for 24 V | 14 |
| HUB4-IO | `dins.hub4` | `hub4-io` | 3P, 6P, 6P, 4P | 4 × 3P, 2P for 24 V | 33 |

## Components

- `glue/components/din6.glue` defines the stepped enclosure as a single closed profile. The model takes a width, indicator colors and artwork for three faces. The optional side panel carries the RJ45 drawing on HUB4. The `din6-row` helper places five or six two-pole blocks at 12 mm intervals.
- `glue/components/terminal.glue` defines one terminal block with a configurable pole count and mounting height. Screws and wire openings repeat at a 5 mm pitch.
- `glue/dins/` contains the assemblies, indicator colors and terminal positions. Each model has its own `markings.glue` file. DIM12 and Relay12 share the RSS, +, −, A and B outlines in `glue/components/din6/rss.glue`.
- Both HUB4 configurations share the enclosure, lower row and `glue/components/rj45.glue`. The catalog uses HUB4 for render set 1 and HUB4-IO for set 2, which adds the upper terminals and their labels.
- `glue/catalog.glue` lists the models in display and export order. `glue/main.glue` opens DIM12 in a single 3D view above a horizontal strip of flat previews. Selecting another model preserves the camera angle and zoom.

## Dimensions and colors

Dimensions come from the DINS Relay12 and DIM12 v16 and HUB4 v18 STL assemblies. All distances are in millimeters. The origin is at the center of the rear face. X runs along the rail, Y points up and Z points toward the viewer.

All models use the same terminal blocks with an 11.49 mm projection beyond the enclosure. Including the terminals, HUB4 measures 110 × 80.49 × 68.3 mm. The three models with two rows measure 110 × 91.98 × 68.3 mm. Terminal positions along the rail and mounting heights follow each assembly.

The models omit circuit boards, cutouts, seams, internal cavities and fine relief. The RJ45 port is a drawing on the side wall. Its 15 × 12.5 mm outline follows the STL opening. The supplied renders provide the colors and the port details. Label contours come from the STL faces recessed by 0.01 mm. Hiding the labels leaves the indicator, terminals and port visible.
