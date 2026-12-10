# TAK Rig

**TAK Rig** is an Android navigation and connectivity platform built for **off-roading, overlanding, remote travel, and multi-vehicle trips**.

It combines offline navigation with convoy awareness, local communications, shared trip data, recent satellite imagery, and tools designed for larger vehicle-mounted Android displays, approx 8"-11".

This repository contains compiled TAK Rig APKs, release information, and user documentation.

> **The TAK Rig application source code is not published in this repository.**

**Current downloadable build: v0.19.5 (versionCode 311)**

[**Download TAK Rig v0.19.5 Release APK**](https://github.com/5lyf0x/TAK-Rig/blob/main/TAK%20Rig%20v0.19.5_rel.apk) — open the file and select Download. This APK is distributed directly from the repository, separately from GitHub Releases.

---

## What's New in v0.19.5

This build includes major additions developed across the v0.19.4 and v0.19.5 series since the v0.19.3 documentation baseline.

### Token Mesh v6 — Off-Grid Data Synchronization

TAK Rig incorporates the updated Token Mesh protocol for decentralized exchange with compatible TAK Rig, TAK Map, and XTAK peers.

- Join multiple independent Meshes without a central TAK Server or internet connection.
- Manage invitations, individual memberships, synchronization, and publication to selected Meshes.
- Exchange supported points, routes, shapes, files, and Position Location Information (PLI).
- Receive peer locations without automatically transmitting your own. Outbound location sharing requires consent for each Mesh.
- Inspect synchronized objects using the dedicated Objects panel with ALL, POINTS, SHAPES, and FILES filters.
- Browse a searchable synchronization journal and available object revision details.
- Negotiate paginated inventories and supported file payloads up to 512 MiB.
- Browse file metadata without automatically downloading all payloads; request files independently, monitor progress, cancel or retry transfers, and export verified files.
- Choose local, Mesh, or combined deletion scopes, subject to retained journal references and storage-provider permissions.
- Improved reconnect handling and concurrent peer session coordination.

Token Mesh requires reachable compatible peers. Large transfers depend on storage, link quality, and peer capabilities. Older Mesh versions may require new enrollment; existing legacy history is not automatically migrated.

### Token Mesh Chat

The native Chat panel now focuses on Token Mesh messaging rather than conventional TAK Server GeoChat.

- Group and private one-to-one conversations.
- Vehicle-friendly conversation directory with All Members, individual contacts, message previews, timestamps, unread counts, and distinct group/private icons.
- Larger touch targets and retained conversation scroll position while navigating.
- Pending, Sent, Delivered, Read, and Failed message states, with automatic read acknowledgments for visible messages.
- Encrypted private messaging and signed message records.
- Eight-character contact verification codes, full-fingerprint QR display, and QR image import with explicit confirmation.
- Contact trust management, including forget, block, and unblock controls.
- Encrypted local storage for drafts and queued messages, with recovery across restarts.
- Local-only Clear History and bounded conversation history loading.
- Thirty-day group and private message synchronization eligibility, subject to membership boundaries.

Chat synchronization eligibility is distinct from local history. The separate XTAK 2 GiB Chat attachment profile is not supported. QR import, encrypted draft recovery, receipt latency, and full cross-app encrypted interoperability remain subject to field validation.

### External Maps — USB, SD and Local Storage

Use prepared raster maps directly from accessible external storage without copying an entire map library into TAK Rig's internal storage.

- Open **Basemap → External Maps → Select Device / Folder**.
- Select a compatible XTAK map export on USB storage, SD storage, or an accessible local folder.
- Discover compatible MBTiles through package manifests and verify their checksums and SQLite structure.
- Read verified map tiles directly from the selected storage.
- Rescan when maps change or storage reconnects.
- Forget registered locations without deleting the original files.

Compatible exports can be prepared with the [XTAK Offline Map Downloader](https://github.com/5lyf0x/XTAK-Map-Downloader). External storage access depends on Android permissions and connected hardware. Missing maps do not silently fall back to online imagery.

### XTAK VEIL Integration

A dedicated XTAK VEIL source supports compatible receiver observations and node management.

- Discover local nodes or connect using a manually entered address.
- Receive compatible unicast and multicast CoT observations from multiple nodes.
- Display supported ADS-B and APRS objects with matching map symbols and available source metadata.
- Inspect node health, supported band assignments, services, messages, objects, and spectrum status.
- Authenticate to individual nodes for supported management actions independently of live map reception.
- Search and browse cached messages.
- Recognize compatible read-only FIS-B Weather Meshes and prevent outbound object, file, and position publication to them.

Available functions depend on VEIL firmware, receiver configuration, and radio reception. Not all VEIL controls or decoded products are implemented.

### FLOCK — Camera Infrastructure Overlay

FLOCK adds a map source for publicly mapped camera infrastructure using OpenStreetMap and Overpass, with category filters, reported camera metadata, map-center and vehicle-position modes, and saved offline regions. It reflects available public records, not a complete or real-time camera inventory, and does not access live camera feeds.

### Voice Communications and Bluetooth Accessories

- Restored XTAK Voice Mesh v3 channel compatibility, including authenticated invitation QR sharing and import.
- Explicit microphone and speaker selection, connected-device names, and automatic routing fallback.
- BTECH BS-50 Bluetooth handset support, including physical push-to-talk on compatible Android devices, release safeguards, and diagnostic export.
- Configurable supported BS-50 single- and double-press actions where the required events are delivered by Android.
- Existing Mumble and compatible voice options retained.

Bluetooth audio routing and accessory events depend on hardware and Android firmware. Verify the actual microphone route and button behavior before relying on them.

### MOSHOU Bluetooth Keypad and DriveDeck Integration

- Configurable 4×3 Bluetooth macro keypad button and layer assignments, including two rotary encoders.
- Dedicated graphical Keypad settings interface.
- Map zoom, brightness, Red Mode, map-source and toolkit controls.
- Recenter, Follow Me, free-map 3D terrain, and elevation heatmap actions.
- Compatible DriveDeck volume and media actions, including supported Joying-native volume routing.
- Larger DriveDeck media controls for vehicle displays.

Some keypad layers require matching device programming; available actions depend on connected accessories and companion software.

### Settings, Map Display and Interface

- Redesigned responsive Settings with consistent cards, dropdown alignment, and landscape scrolling.
- GENERAL, MAPS, DATA, TRANSFER, VEHICLE, TAK, and VOICE settings, with compatible accessory-specific controls.
- Quick basemap selection from the map's basemap label.
- Configurable EUD icon size from 50% to 150% for the shared 2D renderer, without changing callsign text or hit targets.
- Updated remote EUD artwork shared with the VEIL ecosystem.
- Refined object inventory, publication, and deletion dialogs.
- Improved native ellipse interoperability and supported geometry exchange with compatible XTAK clients.

Independent 3D icon scaling, full geometry interoperability, and application-wide dialog coverage remain under development.

---

## Built for More Than Navigation

TAK Rig includes the usual off-road essentials—offline maps, routes, waypoints, track recording, and 3D terrain—but its main focus is helping you stay connected and informed when traveling with multiple vehicles or heading beyond reliable cell coverage.

### See Your Group on the Map

Compatible TAK Rig devices can share their locations so you can see where the rest of your group is while traveling.

Useful for:

- Multi-vehicle trail runs
- Overland convoys
- Keeping track of vehicles at intersections
- Regrouping when the convoy gets separated

### Stay Connected Off-Grid

TAK Rig can share information over supported local and mesh-style connections without relying entirely on the internet.

Depending on your setup, devices can share:

- Locations
- Waypoints
- Routes
- Map objects
- Trip information
- Messages

### Share Offline Data Between Vehicles

Prepared offline data can be transferred directly between compatible TAK Rig devices.

This can include:

- Offline maps
- Navigation data
- Elevation data
- Cell-coverage data
- Basemap information

That means one prepared vehicle can help get the rest of the group ready without everyone downloading the same data separately.

### Built-In Messaging & Voice

TAK Rig includes Token Mesh group and private messaging, XTAK Voice Mesh channels, and supported Mumble voice communications for group travel.

The goal is to keep navigation, location sharing, and communication together in one system instead of jumping between several different apps.

### Designed for Vehicle Displays

TAK Rig is built around **larger landscape Android displays**, including compatible vehicle head units and tablets.

The full interface is available directly on the display, including:

- Mapping
- Navigation
- Route planning
- Communications
- Offline-data management
- 2D and 3D views

The current interface is intended for larger screens rather than compact handset layouts.

---

## Recent Satellite Imagery

TAK Rig can display recent **Sentinel-2 satellite imagery** directly on the map.

When internet access is available, you can look for newer imagery of the area you are exploring and keep downloaded imagery cached for later use.

Features include:

- Automatic imagery-date selection
- Manual date selection
- Cloud-cover filtering
- Local caching
- Imagery-date display

This can be useful for checking changing terrain, access roads, dry lake beds, burn areas, or other conditions that may not be reflected in older basemaps.

---

## Offline Navigation

TAK Rig supports offline routing so you can continue navigating when cellular coverage disappears.

Regional navigation packages can be downloaded ahead of time and stored on the device.

You can keep multiple regions installed and TAK Rig will use the appropriate data when planning a route.

---

## 3D Terrain

TAK Rig includes a full 3D terrain view to help you understand the landscape around a route.

You can:

- View terrain and elevation
- Follow your position in 3D
- Adjust pitch and viewing distance
- Change terrain exaggeration
- See routes and map objects in the terrain view

---

## More Than Just Map Data

TAK Rig can bring several useful information sources into the same map.

Current and developing integrations include:

- Weather
- Traffic
- Places search
- Satellite imagery
- Cellular coverage
- Aircraft information
- TAK-compatible data
- External sensors and plugins

This makes TAK Rig useful as a broader vehicle information platform, not just a trail map.

---

## TAK Compatibility

TAK Rig can also connect with supported TAK-compatible systems.

Advanced users can use this for additional servers, data sources, plugins, communications, and shared map information.

TAK connectivity is optional and is not required for normal off-road navigation.

---

## Core Off-Road Features

TAK Rig also includes the navigation tools you would expect from an off-road app:

- Offline maps
- Offline routing
- Route creation and editing
- Route recording
- Waypoints
- Shapes and geofences
- Imported map sources
- Terrain and elevation information
- 2D and 3D mapping
- GPS-centered navigation
- Route statistics

These provide the navigation foundation for TAK Rig's group, communications, and data-sharing features.

---

## Designed for Offline Use

TAK Rig is built around the idea that internet access may disappear during a trip.

Before leaving coverage, you can prepare:

- Offline maps
- Navigation data
- Elevation data
- Routes and waypoints
- Satellite imagery
- Regional datasets
- Trip-specific information

Once prepared, many of TAK Rig's core features can continue working without cellular service.

Live services such as weather, traffic, places search, or newly requested satellite imagery still require connectivity when refreshing data.

---

## Built for Multi-Vehicle Trips

TAK Rig is especially useful when several vehicles are traveling together.

Each vehicle can carry its own:

- Offline maps
- Navigation data
- Routes and trip information
- Position-sharing capability
- Messaging
- Local data-transfer capability

The goal is to help the group stay aware and connected as coverage comes and goes.

---

## Settings Backup & Restore

TAK Rig includes portable **Settings Backup & Restore**.

Backups preserve persistent user settings outside the TAK configuration tab, including supported service and API settings.

Large downloaded files are kept separate from settings backups, including:

- Offline map tiles
- Navigation packages
- Terrain data
- Cached satellite imagery

Backup files may contain service credentials and should be stored securely.

---

## Field Tested

TAK Rig is under active development and is tested during real-world vehicle and off-road use.

Field testing helps improve areas such as:

- GPS accuracy
- Route recording
- Offline navigation
- 3D terrain performance
- Large-screen usability
- Device-to-device communication
- Mesh connectivity
- Offline data handling
- Multi-vehicle workflows

---

## Planned Future Development

- Further XTAK VEIL integration and receiver-product compatibility
- Expanded Bluetooth accessory and audio-routing compatibility
- Cross-app Token Mesh v6 interoperability, attachment support, and improved history/retention management

---

## Development Status

TAK Rig is **under active development**.

Current builds are functional and used in field testing, but features, interfaces, compatibility, and networking behavior may continue to change.

TAK Rig should currently be considered evolving enthusiast software rather than a finished commercial navigation product.

The v0.19.5 build incorporates substantial new source-level functionality and focused automated checks, but complete Android-device, encrypted peer interoperability, external-storage, and vehicle regression testing remains ongoing. No guaranteed radio range, file throughput, weather availability, or safety-critical reliability is implied.

---

## User Guide

The existing v0.19.3 guide covers the main TAK Rig workflows, including offline preparation, maps and sources, navigation, route recording, 3D terrain, convoy features, Data Sync, Missions, dataset transfer, satellite imagery, communications, hardware/network options, and settings backup.

[**Download the TAK Rig v0.19.3 User Guide (PDF)**](./TAK-Rig-v0.19.3-User-Guide.pdf)

The guide predates the v0.19.4 and v0.19.5 additions; use the feature overview above for newer workflows.

---

## Releases

The latest v0.19.5 APK is available directly from the main repository file listing. Previous published APKs remain available through the **GitHub Releases** section.

[**TAK Rig v0.19.5_rel.apk**](https://github.com/5lyf0x/TAK-Rig/blob/main/TAK%20Rig%20v0.19.5_rel.apk) — Android versionCode 311. Select Download on the file page. This is a repository file, not a new GitHub Release.

A release may include:

- `TAK Rig v<version>.apk`
- SHA-256 checksum
- Release notes
- Known issues or field-testing notes

The APK is the primary download.

---

## Installation

Download the [latest v0.19.5 APK](https://github.com/5lyf0x/TAK-Rig/blob/main/TAK%20Rig%20v0.19.5_rel.apk) and install it on a compatible Android tablet or vehicle-mounted Android system.

When updating TAK Rig, install the newer APK over the existing version.

Normal updates are intended to preserve your settings and application data when the APK uses the same signing identity as the installed app. Back up important settings and data before upgrading. Do not uninstall an existing installation merely to bypass a signing mismatch.

---

## Verify a Download

Release APKs may include a SHA-256 checksum.

On Windows:

```powershell
Get-FileHash ".\TAK Rig v0.19.5_rel.apk" -Algorithm SHA256
```

Compare the result with a trusted published checksum when one is available. A source archive checksum is not a compiled APK checksum.

---

## Source Code

This repository is a **binary distribution repository**.

The TAK Rig application source code is private and is **not distributed through this repository**.

GitHub may automatically show **Source code (zip)** and **Source code (tar.gz)** links on Release pages. Those archives only contain files committed to this public release repository and **do not contain the TAK Rig application source code**.

---

## Disclaimer

TAK Rig is under active development.

Off-road and backcountry travel can involve changing trail conditions, closures, private property, weather, terrain hazards, inaccurate map data, GPS errors, mechanical problems, and areas without communications coverage.

Always use appropriate maps, judgment, vehicle preparation, recovery equipment, and backup navigation and communications methods.

TAK Rig should not be considered a substitute for certified navigation, emergency communication equipment, or other safety-critical systems.

---

**TAK Rig**

*Offline navigation, convoy awareness, field communications, and connected data for off-road and overland travel.*
