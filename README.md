# Texas Network Sketchpad

Texas network builder and analyzer. A tool by Joseph El Habr.

**Open the tool:** https://josephelhabr.github.io/Texas-Network-Builder/

Texas Network Sketchpad is an interactive map for brainstorming rail and bus networks across Texas. Draw your own lines between every Texas city of 25,000 or more, plus 62 outlying towns of 10,000 or more, compare them with the service that runs today, and see how well they match where people actually travel on a weekday.

It's a sketching tool. Example packages, speeds and suggested corridors are brainstorming aids, not engineered alignments or official proposals.

## Getting started

1. Open **Your custom lines** and click **New line**, then click cities on the map to add stops. Click **Done** when the line is finished.
2. Not sure where to begin? Open **Don't know where to start?** and add one of the ten example packages, then edit it like your own lines.
3. Switch to **Analyze** to see weekday trips between cities and how much of that travel your network connects.
4. Use **Style and export the map** (under Save and share) to lay out your network on a page and download it as a PNG or SVG.

Click any city, line or trip on the map for details. Hover over a city to see its name and population.

## What you can do

**Build mode**
- **Your custom lines:** draw lines of six service types: high-speed rail, higher-speed intercity, conventional intercity, regional and commuter rail, light rail, and intercity and regional bus. Add stops at either end, between existing stops, or wherever they fit best. Each line shows its length, travel time and a comparison with driving. A light rail line with a single stop draws as a ring around that city.
- **Cities and airports:** filter cities by size (down to 10,000), choose which get labels, and show the six major airports.
- **Existing rail and bus:** show today's Amtrak trains, commuter and regional rail, light rail and Amtrak Connection buses, in agency colors, one color, or styled like your own lines.
- **Suggested corridors:** links suggested from the weekday trip data, each with the reason for its suggested service type.

**Analyze mode**
- **Weekday travel demand:** trips between pairs of cities, either city by city or combined by Census urban area (so Round Rock–Katy counts toward Austin–Houston, as do trips from smaller suburbs that aren't mapped). Filter by city size and trip count, and choose how the lines are classified and styled.
- **Your network:** show your lines and existing service on top of the demand data. Quick facts reports the share of trips between cities your network connects, and the share that need no transfer.
- **Demographic data:** coming soon.

**Map styles:** Geographic shows true locations. Diagram is a metro-style schematic that spreads out crowded metros. Both show the interstates, main U.S. highways, and the state highways linking Bryan–College Station (SH 6, 21, 30 and 249) as a light reference layer, which you can turn off by type under Highways. Choose a Paper, Light or Dark theme.

## Saving and sharing

- **Automatic save:** your work is saved in your browser as you go.
- **Saved builds:** keep up to three named builds under Your custom lines and switch between them. Switching saves the build you're leaving.
- **Share link:** Save and share > Copy share link creates a web address containing your whole build. Anyone who opens it sees your network on any device, and it won't overwrite their own saved builds.
- **Export file / Import file:** download your build as a file to keep as a backup or open in another browser.

Saves in the browser stay on that device and browser. They're lost in private or incognito windows, when you clear site data, and in Safari after about seven days without a visit. Use a share link or an exported file to keep a build safe.

Nothing you build is sent anywhere. Everything stays in your browser unless you share a link or file yourself.

## Data sources

- **Populations:** U.S. Census Bureau, 2020–2024 American Community Survey 5-year estimates, for every Census place in Texas of 25,000 or more; places of 10,000 to 25,000 that have no larger city in their Census urban area, such as Kerrville, Paris and Big Spring; and smaller towns with rail stations today.
- **Weekday trips:** Replica, Spring 2026 model. Average weekday trips between pairs of cities in both directions. These are modeled estimates rather than counts, so treat them as indicative. Suburbs of 10,000 to 25,000 inside larger urban areas, such as Saginaw and Lakeway, aren't mapped; their trips count only when trips are combined by urban area, and never toward coverage.
- **Existing service:** Amtrak (Texas Eagle, Sunset Limited, Heartland Flyer); Amtrak Connection buses as shown on Amtrak's national route map; Trinity Railway Express, TEXRail, DART Silver Line, DCTA A-train and CapMetro Red Line; DART light rail and Houston METRORail.
- **Highways:** interstates, main U.S. highways and a few state highways traced by hand through the towns they pass. They show general shapes for orientation, not exact alignments.
- **Distances and times:** route lengths use a 1.15 circuity factor on straight-line distance. Drive times use road miles from the trip data where available.

## For anyone adapting the tool

The tool is two self-contained pages: `index.html` (the builder) and `style.html` (style and export). All the data lives in a block starting at `window.TXR = {` near the bottom of each file, and it's the same in both:

- `CITIES`: Texas places with population and coordinates. `SMALL_TOWNS` lists the outlying towns of 10,000 to 25,000.
- `SPECIAL`: airports and out-of-state connections.
- `TYPES`: the six service types, with names and assumed speeds.
- `OD` and `UA`: weekday trips between mapped city pairs, and each city's Census urban area. `OD_SUB` and `SUBURBS`: trips for the unmapped suburbs, combined by urban area.
- `LINES` and `PRESETS`: the example packages.
- `BASELINE`, `LOCAL` and `THRUWAY`: existing rail, light rail within a city, and Amtrak Connection buses.
- `ROADS`: the reference highways, as lists of towns and bend points.
