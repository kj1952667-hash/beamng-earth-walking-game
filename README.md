# BEAMNG.EARTH walking game prototype

This folder is a browser-playable, first-person 3D walking demo. It bundles Three.js and Rapier locally, so the rendering and physics engines do not rely on a CDN or its DNS.

## Run it

Serve this folder over HTTP (ES modules and WebAssembly do not run reliably from `file://`):

```sh
python3 -m http.server 4180
```

Then open `http://localhost:4180` on the same device. On iPhone, the game must be hosted at an HTTPS address reachable by the phone; a localhost address on another computer refers to the phone itself.

## Controls

- WASD or arrow keys to walk.
- Drag the screen to look; hold the on-screen arrows on touch devices.
- Shift / **Run** and C / **Crouch** adjust movement.

## Data and limitations

The local demo has a generated hilly terrain mesh, demo building blockouts, a Rapier capsule character collider, and static terrain/building collision shapes. **Load real DEM**, **Load satellite image**, and **Load OSM buildings** attempt to fetch public data for the example location near `52.06, -2.72`. Those buttons require a working internet connection, DNS, service availability, and browser CORS permission. They report failures and leave the offline demo playable.

OSM footprints and height tags are not surveyed façades. Demo buildings are deliberately simple blockouts. No survey data or licensed, georeferenced façade imagery was provided, so this project does not fabricate surveyed walls, windows, foundations, or interiors. Terrain physics uses an approximate height mesh until a real DEM tile is successfully loaded. The character is represented by a physics capsule, not a fully articulated body or production game character.

No external CDN is used by the game. The map-data providers are separate services, and DNS for those services cannot be guaranteed from every device or network.

Third-party engine licenses are included in `vendor/licenses/`.
