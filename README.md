# Sky Arc

Interactive local sky map and daily altitude profiles. Serve this directory with any static web server, or open index.html. No build or network ephemeris service is required.

## Calculations

The Sun, Moon, and planets use the vendored MIT-licensed [Astronomy Engine](https://github.com/cosinekitty/astronomy) browser library. Observer-centered coordinates include lunar parallax and aberration. Catalog stars, constellation line figures, deep-sky objects, and personal fixed points use J2000 coordinates transformed to the observation date before projection. Background names use Astronomy Engine's IAU constellation boundaries, not astrological signs. All 88 IAU boundary regions can be identified using Astronomy Engine. All 88 traditional constellation line figures (including both Serpens parts) are selectable or can be viewed as a background map-only layer. The Moon’s actual IAU constellation is highlighted automatically when its layer is enabled; disable the highlight separately if desired.

Daily altitude curves, horizon maps, timelines, and printed reports share the same date- and location-dependent calculation. Rise/set refer to the geometric object center at zero altitude, excluding atmospheric refraction, limb radius, terrain, and elevation. Horizon crossings are bracketed at five-minute intervals and refined by bisection; extremely brief grazing crossings can be missed. Daily maximum altitude is refined near the highest sample. Event labels refer to the selected local calendar day. A crossing need not occur every day.

UTC offset is manual: check daylight saving time for your selected date. This is a direction map; an object above the horizon may still be invisible in daylight. Constellation line figures use J2000 catalog coordinates and are not boundary outlines or physical star clusters. The searchable constellation list uses D3-Celestial line and label coordinates ([source](https://github.com/ofrohn/d3-celestial/tree/master/data), copyright Olaf Frohn 2015, BSD-3-Clause; see CONSTELLATIONS-LICENSE.txt). The dataset normalizes RA to hours, deduplicates points and merges Serpens Caput/Cauda without connecting the two parts. Individual selections use a representative catalog label direction for daily arcs and reports; map-only overlays do not create extra arc/report rows. Line segments follow sampled spherical great-circle directions and are clipped at the geometric horizon.

## Verification

Run `node test-calculations.cjs`, `node test-southern.cjs`, and `node test-constellations.cjs`. The constellation checks exercise all 88 figures, 13 IAU ecliptic regions, RA wrap, horizon clipping, and the Moon in Cancer from Salt Lake City on December 25, 2026 at 22:00 MST. Checks cover the November 9, 2026 Libra new moon, UTC conversion, reference lunar coordinates, all nine objects, independent equator-of-date horizon projection, daily crossings, lunar orbital motion, inverse map projection, polar day, and observer location.

## GitHub Pages

Deploy from main, / (root). Keep app.js, style.css, sky-calculations.js, constellations.js, and astronomy.browser.min.js beside index.html. Astronomy Engine's license is in ASTRONOMY-LICENSE.txt.
