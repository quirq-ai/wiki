<!-- quirq-wiki-generated repo=project-films dir=earth/src/scenes -->

# project-films / earth/src/scenes

Source: [earth/src/scenes](https://github.com/quirq-ai/project-films/tree/main/earth/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-a-whole-world.mjs

01 · A whole world. The open: the live app on its home view, the globe turning under a real
drag (spin.mp4, recorded 10 Dec 2026 in headless Chrome with the GPU on, 1.0 to 10.4 s, cut
as spin-open.mp4: page y 0 to 870, so the globe's credit row is out of frame). The name and
three plain facts settle in the margin (CesiumJS from the settings dialog, the home camera's
14,000 km from Globe @1176 and the live readout, Esri from Globe @860).

[`earth/src/scenes/01-a-whole-world.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/01-a-whole-world.mjs) · code · 3727 bytes

### 03-two-maps.mjs

03 · Two maps. The same view of Kyoto twice, captured live on 10 Dec 2026: Esri's satellite
imagery (kyoto-sat), then the street map after one click on "Maps" (kyoto-map). The page
crop leaves out the side panel and the credit row. On "switch" a ring finds the map-type
switch; on "street" the street map wipes in over the satellite image, left to right, and the
margin names the two Esri services (Globe @860 and @944).

[`earth/src/scenes/03-two-maps.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/03-two-maps.mjs) · code · 3325 bytes

### 04-twenty-places.mjs

04 · Twenty places. The places plate: the coast traced from the app's own fallback globe
image, and the 20 curated destinations at their catalogue coordinates (FACTS.md, "The 20
destinations"). The map engraves first; "20 CURATED PLACES" lands on "twenty", "6
CONTINENTS" on "continents"; then each category marks its places and fills its list on its
own word: cities (squares, in the accent), culture (diamonds), nature (circles).

[`earth/src/scenes/04-twenty-places.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/04-twenty-places.mjs) · code · 2130 bytes

### 05-fly-there.mjs

05 · Fly there. A real fly-to, recorded live on 10 Dec 2026 (flyto.mp4 from 0.4 s, cut as
flyto-cut.mp4: page y 0 to 870). The Search panel lists "Places worth exploring"; a click on
Santorini opens its card at 0.567 s and the camera leaves at once: 2.4 s of flight (the
app's default, Globe @2372 `function Q(e,t=2.4)`; frames 17 to 89 of the clip), then the
tiles sharpen.

[`earth/src/scenes/05-fly-there.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/05-fly-there.mjs) · code · 3587 bytes

### 06-journeys.mjs

06 · Journeys. A guided journey running live on 10 Dec 2026: "Cities by the water", stop 1
(New York City, journey-1) and stop 2 (Tokyo, journey-2), with the app's journey bar at the
foot of the map ("1 / 6", then "2 / 6").

[`earth/src/scenes/06-journeys.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/06-journeys.mjs) · code · 3807 bytes

### 08-measure.mjs

08 · Measure (night). The measurement made live on 10 Dec 2026: flown to Reykjavík, a click
at the centre of the view (where the place sits), flown to Cape Town, a second click. The
capture is the Cape Town end: the app's yellow geodesic arrives from the north with its
label "11,463.6 km", and the Measure panel shows TOTAL DISTANCE 11,463.59 km, 2 points, both
points' coordinates.

[`earth/src/scenes/08-measure.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/08-measure.mjs) · code · 3483 bytes

### 09-on-a-sphere.mjs

09 · On a sphere (night). The sphere plate: the Earth cut along the great circle through
Reykjavík and Cape Town.

[`earth/src/scenes/09-on-a-sphere.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/09-on-a-sphere.mjs) · code · 2126 bytes

### 10-keep.mjs

10 · Keep (night). The save, live on 10 Dec 2026 in a fresh browser profile. Left, the side
panel: Santorini's card as it landed (santorini), then with its bookmark filled after one
click on "Save place" (save-toast; the toast itself sits on the credit row, so it is cropped
out), then "Your places" with "Saved places · 4 locations" (saved-4), then the Projects
panel with "Places to go · 3 places · Saved on this device" (projects).

[`earth/src/scenes/10-keep.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/10-keep.mjs) · code · 3395 bytes

### 11-this-browser.mjs

11 · This browser (night). The browser plate: the window engraves, Esri's tiles come in as
GETs; the storage key quirq-earth-v1 and its JSON (the value read back live after our save,
abridged where marked) on "storage"; the settings dialog's own words, "Saved on this device.
No account needed.", on "account"; the GeoJSON export leaving as a file the page builds
itself (places-to-go.geojson) on "GeoJSON".

[`earth/src/scenes/11-this-browser.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/11-this-browser.mjs) · code · 2010 bytes

### 12-close.mjs

12 · Close (paper). The callback: the home view the film opened on (home-wide, live, a fresh
profile) returns in a band mount above the name. "XO Earth" engraves its outline on "XO" and
fills; the app's own line, "A real place.

[`earth/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/12-close.mjs) · code · 5064 bytes

### _kit.mjs

Shared by the earth scenes (build time only; motion() stays self-contained). Adapted from
galaxy's _kit.mjs. Every capture is the live app at a 1600x1000 page, saved at 2x
(<name>@2x.png) with a 1x copy. CROP is in page pixels; M is the mount on screen (x, y, w;
the height follows the crop). X and Y map page pixels to screen pixels for callouts.

[`earth/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/src/scenes/_kit.mjs) · code · 3891 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
