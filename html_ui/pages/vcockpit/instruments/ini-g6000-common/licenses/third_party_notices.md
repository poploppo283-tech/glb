# Third-Party Notices

This file lists the third-party packages, fonts and data used by the Global 6000 package for Microsoft Flight Simulator. Full licence texts are in this folder. In the package this folder is `html_ui/Pages/VCockpit/Instruments/ini-g6000-common/licenses/`; the `fonts/`, `images/` and `data/` paths below are relative to `ini-g6000-common/`.

Product and instrument names (Garmin, G1000, G3X, WT21, Epic and similar) are trademarks of their owners and are used for identification only.

Items marked **TODO** are open questions (an unrecorded source or a missing licence confirmation). They must be resolved before release (tracked as OPEN-1, OPEN-4, OPEN-5, OPEN-7 and OPEN-8).

---

## 1. Microsoft MSFS Avionics Framework

- **Packages:** `@microsoft/msfs-sdk` 2.3.3, `@microsoft/msfs-garminsdk` 2.3.4, `@microsoft/msfs-types`. Compiled into the instrument JavaScript.
- **Author:** Working Title Simulations. Repository: https://github.com/microsoft/msfs-avionics-mirror
- **Copyright:** Copyright (c) Microsoft Corporation.
- **Licence:** MIT, with the addendum that the Software and derivative works are licensed only for use in Microsoft Flight Simulator; this product runs only in Microsoft Flight Simulator. Full text: [MSFS-Avionics-Framework.LICENSE.txt](MSFS-Avionics-Framework.LICENSE.txt) (verbatim copy of the repository's LICENSE, main @366be5056).
- **Sponsorship:** this product is not sponsored or endorsed by Microsoft.

## 2. Lucide and Feather icons

- **Components:** cabin screen icons from the Lucide icon set (https://lucide.dev), compiled into the instrument JavaScript. Some icons are derived from Feather.
- **Copyright:** Copyright (c) 2026 Lucide Icons and Contributors (Lucide, ISC). Copyright (c) 2013-present Cole Bemis (Feather, MIT).
- **Licence:** ISC (Lucide); MIT (Feather icons listed in the licence file). Full text: [Lucide-Icons.LICENSE.txt](Lucide-Icons.LICENSE.txt). The ISC notice is also kept in the bundled JavaScript (a `/*! @license */` comment the release minifier preserves).

## 3. Other code

- **`@navigraph/pkce` 1.0.3.** Author: Navigraph KB. `package.json` "license": "UNLICENSED".
  - **TODO (OPEN-7):** confirm Navigraph permits shipping this module (for example under the Navigraph developer agreement) and whether a notice is required.

## 4. Fonts

| Font | Files in `fonts/` | Copyright | Licence | Licence file |
|---|---|---|---|---|
| B612 Mono (Regular, Bold) | `B612Mono-Regular.ttf`, `B612Mono-Bold.ttf` | Copyright 2012 The B612 Project Authors (https://github.com/polarsys/b612) | SIL Open Font License 1.1 | [B612Mono.LICENSE.txt](B612Mono.LICENSE.txt) |
| Jost (Regular, Medium) | `Jost-Regular.ttf`, `Jost-Medium.ttf` | Copyright 2020 The Jost Project Authors (https://github.com/indestructible-type/Jost) | SIL Open Font License 1.1 | [Jost.LICENSE.txt](Jost.LICENSE.txt) |
| Encode Sans Narrow (ExtraBold) | `EncodeSansNarrow-ExtraBold.ttf` | Copyright (c) 2012, Impallari Type (www.impallari.com), with Reserved Font Name Encode Sans | SIL Open Font License 1.1 | [Encode-Sans-Narrow.LICENSE.txt](Encode-Sans-Narrow.LICENSE.txt) |
| Ubuntu Mono (Regular, Bold) | `UbuntuMono-Regular.ttf`, `UbuntuMono-B.ttf` | Copyright 2011 Canonical Ltd. | Ubuntu Font Licence 1.0 | [Ubuntu-Font.LICENSE.txt](Ubuntu-Font.LICENSE.txt) |
| Clash Display (Regular, Medium, Bold) | `ClashDisplay-Regular.ttf`, `ClashDisplay-Medium.ttf`, `ClashDisplay-Bold.ttf` | Copyright 2021 Indian Type Foundry. All rights reserved. | ITF Free Font Licence (Fontshare) | [Clash-Display.LICENSE.txt](Clash-Display.LICENSE.txt) |
| Clash Grotesk (Regular, Medium, Semibold) | `ClashGrotesk-Regular.ttf`, `ClashGrotesk-Medium.ttf`, `ClashGrotesk-Semibold.ttf` | Copyright 2017-2021 Indian Type Foundry. All rights reserved. | ITF Free Font Licence (Fontshare) | [Clash-Grotesk.LICENSE.txt](Clash-Grotesk.LICENSE.txt) |

- Ubuntu Mono was designed by Dalton Maag Ltd. Ubuntu and Canonical are registered trademarks of Canonical Ltd.
- Encode Sans Narrow was designed by Pablo Impallari and Andres Torresi. Encode Sans is a trademark of Pablo Impallari.
- PolarSys, PolarSys B612 and B612 are trademarks of The Eclipse Foundation.
- Clash Display and Clash Grotesk are typefaces by Indian Type Foundry (ITF), distributed through Fontshare (https://fontshare.com/terms). Clash is a trademark of the Indian Type Foundry.
  - **TODO (OPEN-4):** confirm which ITF licence version governs the shipped Clash Display and Clash Grotesk files and that shipping the font files in this package is allowed.
- Other fonts in `fonts/` (`A350FCU-Regular.ttf`, `BreakerPanelPixel-Regular.ttf`, `GlobalDisplay-*`, `GlobalHUDIni-*`, `GlobalMKP-Regular.ttf`) carry iniBuilds or no copyright in their name tables.
  - **TODO (OPEN-5):** confirm they are in-house (A350FCU: "Inibuilds 2022", designer Totedemac; BreakerPanelPixel: "Original reconstruction, 2026.", no author).

## 5. Images

- Map, HSI and EMS symbols, the iniBuilds logo and the cabin plan and seat images (`images/*.svg`, `images/*.png`, `images/*.jpg`, `images/cabin/*.jpg`, `images/cabin/*.png`) were added by project developers; no third-party source is recorded for them.
- Cabin menu photos (`images/cabin/menu/*.jpg`, 24 files, for example `coca-cola.jpg`, `fanta.jpg`, `7up.jpg`, `kfc-chicken.jpg`, `whiskey.jpg`). Some show third-party brands and products.
  - **TODO (OPEN-8):** record the source and licence of the cabin menu photos (and of any brand marks they show), or replace them with in-house or licensed images.

## 6. Geographic and reference data

- **Natural Earth** land, country boundary, state/province and coastline data (`data/political/boundaries.bin`). Made with Natural Earth. Free vector and raster map data @ naturalearthdata.com. Public domain (naturalearthdata.com/about/terms-of-use); no permission is needed. Generated by `scripts/political-boundaries/build_political_boundaries.py` from the ne_50m / ne_110m admin-0, admin-1 boundary lines and coastlines of github.com/nvkelso/natural-earth-vector.
- **EGM96 geoid grid**, published by the U.S. National Geospatial-Intelligence Agency. U.S. Government work, released for public use.
- **Named-peak database** (`data/peaks/`, pkdb1 tiles). Peak data derived from GeoNames and/or OpenStreetMap contributors:
  - GeoNames: www.geonames.org, © GeoNames, licensed under CC BY 4.0.
  - OpenStreetMap: © OpenStreetMap contributors, available under the Open Database License (ODbL). Share-alike terms apply to the derived database.
  - The tiles are generated with `peaks2msfs.py --out-tiles`, which was written by the project (proprietary, not third-party).
  - **TODO (OPEN-1):** exact source and download date unconfirmed.
- **GPS satellite ephemeris and SBAS data** (`data/gps_ephemeris.json`, `data/gps_sbas.json`). Verbatim copies (SHA-256 42fb5622... / e40cb2cd...) of `src/workingtitle-instruments-g3000/html_ui/Assets/Data/gps_ephemeris.json` and `gps_sbas.json` in https://github.com/microsoft/msfs-avionics-mirror (branch main @366be5056; the same files also ship with the Working Title instruments in Microsoft Flight Simulator). Read by the MSFS Avionics Framework `GPSSatComputer`.
  - `gps_ephemeris.json`: GPS broadcast ephemeris of 32 satellites, epoch 2022-07-01. The ephemerides are U.S. Government data.
  - `gps_sbas.json`: SBAS service areas (WAAS, EGNOS, GAGAN, MSAS) and their satellites.
  - Copyright (c) Microsoft Corporation. Licence: MIT with the Microsoft Flight Simulator-only addendum. Full text: [MSFS-Avionics-Framework.LICENSE.txt](MSFS-Avionics-Framework.LICENSE.txt). MIT permits redistribution with the copyright and permission notice, which that file carries; the files are used only in Microsoft Flight Simulator, within the addendum.
