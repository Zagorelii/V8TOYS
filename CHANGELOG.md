# V8TOYS development journal

Verified public milestones are recorded here. Work in progress is not a released feature.

[Subscribe to official update announcements](https://github.com/Zagorelii/V8TOYS/issues/1) for a separate notification after each confirmed update.

## 2027-01-01 — V8TOYS GARAGE

- Improved engine lighting and introduced an original static workshop backdrop on the main simulator, with lightweight desktop and mobile images.
- The workshop backdrop is now confirmed in both assembled and mechanics views, with brighter internal detail. No extra page or mode was added.
- Existing engine sound, physics, virtual dyno and controls remain unchanged.
- Confirmed the live workshop and mode switching. Performance on real GPU-equipped desktop and mobile devices remains to be tested.

### Accessory drive — released and verified on the live site

- Corrected the drive belt to follow common tangents and curved pulley grooves instead of a pointed path.
- Refined the existing alternator housing with cast end frames, ribs and recessed ventilation slots.
- Local CPU-rendered comparison and 45 test packets passed. Mechanics and slow-motion images remain pixel-identical to the preceding garage build; no additional draw commands, under 1% more triangles in the mobile model.
- Confirmed deployment on the live simulator; visually inspected the front accessory drive and tested switching between both engine views. The browser used CPU fallback because WebGL was unavailable, so real-device GPU performance remains to be checked.

## 2027-01-01 — 426 HEMI engine history

- Published a full illustrated article on the 426 HEMI's racing origins, production years, factory vehicles, tuning milestones and cultural legacy.
- Available in [English](https://v8toys.online/en/engines/426-hemi/), [Russian](https://v8toys.online/engines/426-hemi/) and [Simplified Chinese](https://v8toys.online/zh/engines/426-hemi/). Original AI illustrations are identified as illustrations, not archival photos.
- Added an engine-history link from the simulator and search-friendly static pages; engine audio and physics were not changed.

## 2026-12-31 — Public showcase launch

- Started the public V8TOYS development journal and feedback hub.
- Added English, Russian and Simplified Chinese project descriptions.
- Featured the current 426 Street HEMI engine simulation, sound, 3D mechanical view and virtual dyno.
- Invited real engine owners and enthusiasts to help refine sound realism.

[Play the current version](https://v8toys.online/)
