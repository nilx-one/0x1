# Reactive City Map: Movement Ribbons

**Status:** non-normative product direction and implementation checklist. This document does not activate a feature or change map, location, or interaction authority.

## Visual goal

Keep the existing pale city, white buildings, and current basemap. Let movement bring color into the streets rather than adding photographic textures or turning the whole map into a light show. The reference scene is a Bond and Avaia walking on opposite sides of one street: the Bond leaves a translucent sky-blue ribbon; Avaia leaves a violet one. Each ribbon drifts toward a nearby facade, briefly follows it, curls around a corner where the geometry allows, and fades. In a square with no nearby walls, it drifts freely and dissolves. The ambient motion supports the map rather than competing with navigation.

## Phase 1: Web and Discord Activity

- [ ] Reuse the current map style and tiles. Add a removable presentation layer; leave navigation, markers, labels, and building styling intact. Use one web implementation for the browser and Discord Activity, with host-specific mounting and lifecycle only where needed.
- [ ] Feed the effect from the position and movement already authorized for each visible participant. Sample by distance and time, smooth ordinary updates, cap the number of samples and active ribbons, and reset on discontinuities such as teleports or source changes. A camera pan must not emit a ribbon. On stop, the existing trail fades; it does not grow indefinitely.
- [ ] Keep anchors in map coordinates and compute offsets in local meters. Use smooth curves near ground level with a small optional lift. Reproject with the camera instead of pinning the effect to screen pixels. World-anchored curves remain on the same street through pan, zoom, rotation, and pitch.
- [ ] Prototype facade attraction with nearby building footprints already available to the renderer. Pick a nearby exterior edge, ease toward a small offset from it, then follow the edge tangent and release or wrap around a corner. Preserve the current edge briefly to avoid jitter. Do not draw through walls, paint rooftops, or treat building geometry as navigation authority. If usable footprints or occlusion are unavailable, use a plain short ribbon instead of inventing geometry.
- [ ] Version a small visual preset for both clients: sky-blue/violet palette, width, opacity and taper, sample spacing, lifetime, facade radius, and ground offset. Tune these on the reference scene, not as protocol constants. Prefer a restrained translucent stroke and visible taper over bloom. Respect reduced motion with a static short trace or no effect.
- [ ] Keep rendering local and disposable. Do not publish ribbon geometry, retain a movement history for the effect, disclose hidden actors, or infer physical presence from a manual or simulated position. Clear transient state when the source becomes unavailable or the viewer loses access. Pause animation when the host is hidden and remove listeners on unmount.
- [ ] Profile the reference scene in a phone browser and in Discord Activity; record device, viewport, frame timing, and active sample count. Cut sample density before disabling the effect. Failure or opt-out should leave the ordinary map usable.

## Phase 2: first native iOS slice

- [ ] Start SwiftUI with a native map renderer, the same basemap/style as far as supported, and the same versioned visual preset and test route. The first usable native map build includes the blue and violet movement ribbons; no embedded web view is required. Keep the native renderer independent of the web adapter, not a second design.
- [ ] Compare the same route and camera beats on Web, Discord, and iPhone. Track any differences in building occlusion or layer support; use the short-ribbon fallback until the native facade treatment is correct. A simulator recording validates rendering behavior, not on-device performance; verify that separately on an iPhone.
- [ ] Keep the activation or handoff flow outside this change. For the first visual test, a fixture route is enough; connecting approved live movement should not introduce a new position source or permission.

## Acceptance scene

1. Move the Bond and Avaia along opposite sides of a street, next to white facades, then turn into a square. The blue and violet origins are clear. Both curves respond to motion, and each approaches the correct facade without clipping or covering map labels.
2. Pan, zoom, rotate, and pitch mid-motion. Neither ribbon slides off the street. Stop moving and let them fade. Camera movement alone never creates a trail.
3. Repeat with missing building data, reduced motion, and a hidden/reopened client. Navigation remains usable; stale ribbons do not reappear and no extra position data leaves the client.
4. Capture the same short scene on each platform before calling it visual parity. Do not call the fixture a live shared walk or a physical visit.

## Later, once ribbons work

- [ ] Add a scan on an explicit trigger: one ground-anchored ring that originates at the permitted actor position and dissipates. It is visual feedback only and does not grant discovery or reveal hidden people.
- [ ] Try restrained glints near surfaces after reviewing clarity and rendering cost. Do not add them to compensate for weak ribbon behavior.

## Related contracts

- [City Exploration and Avaia Participation](city-exploration-and-avaia.md)
- [Map Architecture](../12-map-architecture.md)
- [Bond Location State](../12-bond-location-state.md)
- [0x1 Core and Client Architecture](../18-core-and-client-architecture.md)

<!-- © 2026 aiaiaiai · aiaiaiai.org -->
