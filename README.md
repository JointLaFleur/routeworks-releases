# Routeworks 0.8.1 Beta

![Routeworks — Route editor for OMSI 2. The R-Line Express at Groton, captured in OMSI 2 on Saratoga County.](docs/readme/routeworks.png)

<p align="center">
  <a href="https://github.com/JointLaFleur/routeworks-releases/releases/download/v0.8.1/Routeworks-0.8.1-beta-win-x64-Setup.exe"><img src="docs/readme/download.svg" height="34" alt="Download the Windows x64 installer from GitHub"></a>
  <a href="https://discord.gg/NQqG6PuuUX"><img src="docs/readme/discord.svg" height="34" alt="Get support on the LaFleur OMSI Discord"></a><br>
  <a href="#chrono-trips"><img src="docs/readme/chrono.svg" height="34" alt="Chrono trips"></a>
  <a href="#destination-signs"><img src="docs/readme/hof.svg" height="34" alt="HOF and IBIS"></a>
  <a href="#updates"><img src="docs/readme/updates.svg" height="34" alt="Setup auto-updates"></a>
</p>

<p align="center">
  <strong>Build the line. Set the timetable. Drive the last bus home.</strong><br>
  A Windows editor for OMSI 2 map makers by <a href="https://github.com/JointLaFleur">Joint LaFleur</a>
</p>

<p align="center">
  <a href="#open-a-map">Quick start</a> &nbsp;·&nbsp;
  <a href="#build-a-night-bus">Build a night bus</a> &nbsp;·&nbsp;
  <a href="#around-the-editor">Tools</a> &nbsp;·&nbsp;
  <a href="#what-gets-saved">Map files</a> &nbsp;·&nbsp;
  <a href="#share-a-map">Share a map</a> &nbsp;·&nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

## Open a map

Pick a stop on your map and choose a departure. Routeworks opens the line beside the map so you can trace its path through junctions, build vehicle duties and preview the destination sign.

1. **Install Routeworks.** [Download the Windows x64 installer from GitHub](https://github.com/JointLaFleur/routeworks-releases/releases/download/v0.8.1/Routeworks-0.8.1-beta-win-x64-Setup.exe) and run it. Windows may show an unknown publisher warning because Setup is unsigned.
2. **Connect OMSI 2.** Click **Select OMSI 2 folder** and choose the folder containing `maps`, `Vehicles` and `Sceneryobjects`. Pick a map in **Map library**.
3. **Find a familiar stop.** In **Network**, select a stop and set **Preview day and time**. Open a departure to edit the line. **Back to stop** returns you to the board.

> [!IMPORTANT]
> **Work on a copy during the beta.** Save writes directly to your OMSI 2 map. Routeworks backs up changed originals in the map’s `_nops_backups` folder.

<details>
<summary>Map previews, large networks and narrow windows</summary>

Filter the library by map name or folder. Hover over a result or focus it with the keyboard to preview its tiles. You can explore large maps while Routeworks calculates station links. Wait for the calculation to finish before saving edits. In a narrow window, switch between **Map** and **Details**.

</details>

## Build a night bus

![Line 24 to Harbour on Friday night. Library 00:05, Town Hall 00:13, Harbour 00:19.](docs/readme/line-24.svg)

Friday’s last bus leaves the library five minutes after midnight. It belongs to Friday’s duty, but passengers will see it on Saturday’s departure board. Try this example with three connected stops and an unused line number on your own map.

### 1. Trace the route

In **Network → New route**, select the three stop cubes in order or use **Add stop by name**. Check the compass direction and OMSI object ID when two stops share a name. Open **Trip details** and set the line number and terminus. We’ll use `24` and `Harbour`.

A **station link** is the path a bus follows between two stops. Look for **2 of 2 station links ready**. Use **Inspect link** to check the approaches.

To steer the bus down a particular street, select the pair under **Waypoint target**, choose **Waypoint**, then click the road or enter its coordinates. Other routes using the same pair in the same direction share that link.

### 2. Set the running time

In **Stops**, enter the travel time from the previous stop and the dwell time spent waiting at each stop.

| Stop | Travel | Dwell | Arrive | Depart |
| --- | ---: | ---: | ---: | ---: |
| Library | — | 0 min | — | 00:05 |
| Town Hall | 7 min | 1 min | 00:12 | 00:13 |
| Harbour | 6 min | 0 min | 00:19 | — |

### 3. Put the bus on the board

1. Open **Schedule**. Choose **New schedule** if a draft hasn’t already opened. In **Route & vehicle**, check the outbound route and AI group. Leave the return route set to **One way**.
2. Under **Operating days**, select only Friday. Choose **Custom times**, replace the default departure with `24:05` and press Enter. On the service clock, **Friday 24:05 means Saturday 00:05**.
3. Choose **Review departures → Apply and view timeline**. Applying adds the duty to your edits. **Save** writes it to the map.

> [!TIP]
> **Check the result before saving.** Return to the network map, select Library and preview `23:55` on a non-holiday Friday. Look for **24 Harbour · 00:05 · Next day**. At Town Hall the departure should be **00:13**, including the minute of dwell.

For regular service, use **Driving intervals** to set the first and last departures, frequency and rush-hour windows. Add a return route and layover to see how many vehicle duties the timetable needs.

### Destination signs

Select the departure again and open **Destination signs**. If the destination is missing, choose an existing one or use **Sync all routes to HOF**. Check which other variants share the sign before editing it.

1. Save the map with <kbd>Ctrl</kbd> + <kbd>S</kbd>.
2. Open **Network → HOF library** to check stop announcements, IBIS trips and the **Raw preview**.
3. Choose **Export .hof** and save the file in the bus’s folder under `Vehicles`.
4. Drive the duty in OMSI 2 and check the sign, junctions and stop bays.

### Chrono trips

If a line disappears on certain dates, try **Network → Lines → Preview date**. The line list, departure boards, dated stop cubes and station links follow the same date. Select **Base timetable only** to see the trips an event replaces.

Choose the event in **Schedule** before editing departures. The stops and timings of a Chrono trip are read-only.

## What gets saved

| Your change | Where it goes |
| --- | --- |
| Routes, station links and duties | `TTData/*.ttp`, `TTData/StnLinks.cfg` and `TTData/*.ttl` in the map folder |
| Chrono departures | `Chrono/<event>/TTData/*.ttl` for the selected event |
| Planning stops, route colours and waypoints | `TTData/nops_routes.json`. A planning marker becomes playable only after you place a stop cube. |
| Drawings in Plans | Local storage on this device. Export SVG or DXF to share a drawing. |
| Destination signs | The map’s HOF file on save. Export a separate copy for each bus that needs it. |

**Saving a new stop cube clears undo history.** Select **Planning stop** and click the map or enter coordinates. Check the marker’s name and heading, then choose **Place an OMSI stop cube → Place cube on save**. Routeworks adds a ground-level Generic stop cube to the tile and updates `TTData/Busstops.cfg` and the next object ID in `global.cfg`. Check elevation and alignment in OMSI.

## Around the editor

Use the workspace menu in the title bar to change tools.

<kbd>F11</kbd> Full screen &nbsp; · &nbsp; <kbd>Ctrl</kbd> + <kbd>S</kbd> Save &nbsp; · &nbsp; <kbd>Ctrl</kbd> + <kbd>Z</kbd> Undo &nbsp; · &nbsp; <kbd>Ctrl</kbd> + <kbd>Y</kbd> Redo

| Task | Where to go |
| --- | --- |
| Check a junction or stop bay | Zoom in and open **Network → Layers**. Enable **Junctions** for lane directions and pedestrian paths, or **Scenery** for placed objects. Select a stop to edit passenger settings. |
| Sketch a diversion | **Plans** lets you draw and measure over the map without changing playable roads. |
| Assign vehicles | **AI-List** manages traffic groups, depot fleets and vehicle models. |
| Change service calendars | **Map configuration** covers holidays, school breaks and other map settings. |
| Find a prop | **Scenery library** searches installed objects by name, folder or group. Preview supported O3D and DirectX models, save favourites or copy their `Sceneryobjects` paths. |
| Repair several issues | Open the issue count in the title bar. In **Map issues → Bulk repairs**, preview the fixes, apply the ones you want and save. |

### Share a map

Save first, then open **Map packer**. Review files under **Unknown origin** and **Missing files**. Filter by path and select **Include in ZIP** only for files you can redistribute. Mark external dependencies as **Player requirement**. A rescan keeps decisions for unchanged files.

Choose **Create ZIP**. Check the enclosed `Requirements.txt` for required add-ons and external files. The packer excludes recognised base-game and DLC files.

## Troubleshooting

[Join the LaFleur OMSI Discord](https://discord.gg/NQqG6PuuUX) for help with Routeworks, bug reports, feature requests and map-making tips. When reporting a bug, include your build number from **Settings → About**, the map name and the steps that led to the problem.

<details>
<summary>Why is a line missing on this date?</summary>

Check the [Chrono event and preview date](#chrono-trips), operating days, public holidays and school calendar. For overnight trips, check the service day that started before midnight.

</details>

<details>
<summary>Why is a path dashed or marked “Needs a link”?</summary>

Routeworks couldn’t verify the path against the installed vehicle lanes. Check the stop direction, required road assets and waypoints. New or rerouted trips need a link for every consecutive pair before you can save.

</details>

<details>
<summary>How do I change stops on an imported track?</summary>

Edit an available timing profile in **Stops**, or choose **Duplicate to change stops** to build a new sequence.

</details>

<details>
<summary>Can I recover unsaved edits?</summary>

Open the map marked **Unsaved draft** in the library. Restore the edits, review them and save, or discard them. Schedule drafts also stay with their route as you switch views.

</details>

## Updates

The installed app checks on launch and every six hours. It downloads and verifies updates in the background. Save your work and choose **Settings → Restart to update**. You can also **Check for updates** manually. **Settings → About** shows the build and offline changelog.

**On build `a52ac11c0dcd`?** Save your work, close Routeworks and run the [Windows installer](#open-a-map) once to restore automatic updates. Keep your existing settings and maps.

<p align="center">
  <a href="#routeworks-081-beta">Back to top ↑</a>
</p>
