# HarborStead

**A cozy island city builder that runs in your browser.**

**Play:** https://hayateneko.github.io/HarborStead/

Clear the old cottages, lay roads, run power, welcome residents and grow one harbor into three islands. Rosie, your island guide, walks you through it. HarborStead is by Neko Games.

## Contents

- [Features](#features)
- [Getting started](#getting-started)
- [Controls](#controls)
- [The interface](#the-interface)
- [Building](#building)
- [Power](#power)
- [Residents and happiness](#residents-and-happiness)
- [Money](#money)
- [Quests](#quests)
- [Expansion](#expansion)
- [Islands](#islands)
- [Weather](#weather)
- [Workers, currencies and rewards](#workers-currencies-and-rewards)
- [Holiday events](#holiday-events)
- [HarborView](#harborview)
- [Sharing, saving and backups](#sharing-saving-and-backups)
- [Settings](#settings)
- [Sound and music](#sound-and-music)
- [Technical details](#technical-details)
- [Known issues](#known-issues)
- [Credits and licenses](#credits-and-licenses)

## Features

- 3D island with a day and night cycle, animated sea, cars, boats, trains and walking residents
- Three islands: Founding Isle, Palm Isle and Metro Isle
- 15 story quests
- Roads, power grid, railway, airport and renewable energy
- Named residents with needs, happiness and pets
- Seven weather types and eight holiday events
- First-person walking mode (HarborView)
- Town name and flag, building paint, photo mode
- Island codes for visiting friends, plus `.txt` backups
- Mouse, keyboard, touch and controller support

## Getting started

1. Open the link above. WebGL is required.
2. Name your town (up to 20 characters), then pick a flag color (8) and emblem: Anchor, Star, Sun, Fish, Heart or Paw.
3. Follow the quest journal. **Show me how** highlights the next button to press.

You start with **$12,500**, an 8% tax rate, the old harbor road, a power station on the west shore, three abandoned cottages and 1 Golden Hammer.

**Core rules**

- Working buildings need a road that connects back to the harbor.
- Most buildings also need power from a live pole within two tiles.
- One day lasts 60 seconds at 1× speed.

Click your town name later to change the name or flag.

## Controls

### Mouse and keyboard

| Input | Action |
|---|---|
| Click | Use the selected tool |
| Drag | Pan the map |
| Scroll | Zoom |
| `W` `A` `S` `D` | Pan |
| Arrow keys | Move the tile cursor (map focused) |
| `Enter` / `Space` | Use the tool on the selected tile |
| `R` | Rotate the new building, or pick the Rotate tool |
| `Ctrl` / `Cmd` + `Z` | Undo (up to 35 edits) |
| `M` | Mute or unmute |
| `Esc` | Cancel a move, leave a menu or view |
| `Shift` + drag | Pan while Drag to place is on |

Number keys:

| Key | Tool | Key | Tool |
|---|---|---|---|
| `1` | Inspect | `6` | Park |
| `2` | Road | `7` | Town hall |
| `3` | Homes | `8` | Demolish |
| `4` | Market | `9` | Power line |
| `5` | Clinic | `0` | Workshop |

### Touch

- Tap to build, drag to pan, pinch to zoom.
- Pull up the drawer at the bottom to open the build menu.

### Controller

| Button | Action |
|---|---|
| Left stick / D-pad | Move the cursor or menu selection |
| Right stick up/down | Zoom |
| A | Use or select |
| B | Back, or return to Inspect |
| Y | Build menu |
| X | Quest journal |
| LB | Undo (previous tab in the build menu) |
| RB | Rotate (next tab in the build menu) |
| RT | Navigate on-screen buttons |
| View | HarborView |
| Menu / Options | Settings |

## The interface

- **Top bar:** Treasury (opens the city report), Residents (opens the journal), Power (inspects the station), Happiness, day and time, pause, speed (1×, 2×, 3×) and settings.
- **Camera buttons:** HarborView, zoom in, zoom out, rotate 90°, recenter, sound and photo mode.
- **Minimap:** shows land, buildings, power lines, tracks and your current view.
- **City report:** income, housing, jobs, power and road totals. It has three map views: Standard, Power and Roads.
- **Build menu:** tabs for Manage, Roads, Buildings, Decor, Customize, Power and Transit. Demolish stays pinned.

## Building

### Manage tools

| Tool | What it does |
|---|---|
| Inspect | View a lot or resident, and upgrade buildings |
| Move | Relocate a building for free |
| Rotate | Turn a building 90° for free |
| Residents | Open the resident journal |
| Expand | Buy new land |
| Demolish | Refunds 30% of a building's price, $12 for a power line, $25 for a track |

**Drag to place** lays a run of tiles in one stroke. **Undo** reverses recent edits.

### Roads and rail

| Item | Price | Notes |
|---|---|---|
| Road | $65 | Connects buildings to the harbor |
| Train track | $90 | May cross a straight road. Lines of 3+ tiles run trains |

Each running line earns $40 a day and gives nearby residents +5 happiness.

### Buildings

| Building | Price | Size | Power | Jobs | Build time | Notes |
|---|---|---|---|---|---|---|
| Homes | $360 | 1×1 | 2 | – | 30 s | Houses 8 |
| Market | $620 | 2×2 | 3 | 6 | 90 s | Groceries |
| Park | $210 | 4×4 | – | – | 6 min | Leisure |
| Garden | $175 | 2×1 | – | – | 15 s | Leisure, no road needed |
| Café | $520 | 2×1 | 2 | 3 | 60 s | Leisure, +$30 a day per level |
| Town hall | $1,100 | 3×2 | 4 | 5 | 8 min | $4 daily upkeep |
| Clinic | $860 | 2×1 | 3 | 4 | 3 min | Healthcare, $3 daily upkeep |
| Workshop | $940 | 3×1 | 5 | 10 | 2 min | Skilled jobs |
| Library | $740 | 2×1 | 3 | 4 | 4 min | Leisure |
| Swimming pool | $1,800 | 4×4 | – | – | 5 min | Pool with changing house and diving deck |

Powered buildings can be upgraded once, to level 2, for 85% of their price. This doubles housing or jobs and also doubles power use.

### Transit

| Building | Price | Size | Power | Jobs | Unlock | Daily income | Build time |
|---|---|---|---|---|---|---|---|
| Train station | $3,400 | 4×2 | 10 | 14 | 48 residents, 2 expansions | $90 | 10 min |
| Airport | $5,800 | 6×3 | 16 | 22 | 80 residents, 3 expansions | $180 | 15 min |

### Decor

| Item | Price | Item | Price |
|---|---|---|---|
| Bench | $60 | Hedge | $40 |
| Street lamp | $80 | Boulders | $40 |
| Oak tree | $90 | Barrels | $45 |
| Pine tree | $90 | Crates | $45 |
| Blossom tree | $120 | Anchor monument | $180 |
| Bush | $30 | Buoy | $50 |
| Flower bed | $50 | Rowboat | $150 |
| Fountain | $400 | Cafe umbrella | $110 |
| Statue | $350 | Picnic table | $80 |
| Picket fence | $25 | Market cart | $160 |
| Mailbox | $35 | Town clock | $260 |
| Signpost | $35 | Fire pit | $70 |

### Customize

**Paint** recolors a building, road or plot. Choose a primary color, a secondary color and a texture: smooth, brick, siding, tile or stucco. Reset restores the original look.

## Power

| Source | Price | Size | Output | Unlock | Build time |
|---|---|---|---|---|---|
| Power station | Provided | 2×4 | 24 per level | From the start | – |
| Solar farm | $1,500 | 2×2 | 12 | 1 expansion | 45 s |
| Wind turbine | $2,600 | 2×2 | 24 | 2 expansions | 75 s |
| Tidal generator | $4,600 | 3×2 | 48 | 3 expansions | 2.5 min |

- **Power lines** cost $40. Poles link up to two tiles apart and power buildings within two tiles.
- **Station upgrades** add 24 units and cost $800 + $400 × current level.
- Power stations cannot be demolished.
- When supply is short, homes are powered first.

## Residents and happiness

Residents have names and five needs. Each has one priority need that counts for more.

| Need | Met by | Range in tiles |
|---|---|---|
| Electricity | A powered home | – |
| Groceries | Powered market | 7 |
| Leisure | Park or library | 6 |
| Leisure | Garden or café | 4 |
| A job | Any building with a free job | 10 |
| Healthcare | Powered clinic | 8 |

**Happiness** starts at 42. A met need adds 9, or 19 if it is the priority. Each tax point above 8% subtracts 2, and each point below adds 2. Trains and weather also affect it. The range is 15 to 100.

**Population growth** is up to 8 new residents a day. Unpowered homes fill more slowly and hold fewer newcomers. High taxes with low happiness reduce growth, and below 36% happiness people start to leave.

Some residents have a **dog or cat**. Tap a resident on the map, or open the journal, to see their needs and pet.

## Money

Daily income comes from:

- Residents, based on the tax rate (0–20%)
- $4 per employed resident, plus a $15 base
- Cafés, train stations, airports and rail lines
- Weather effects

Town halls and clinics cost upkeep. Daily income is never below $15.

**Offline earnings:** after at least 60 seconds away, you earn 25% of a day's clear-weather income for each real minute, up to **$25,000**.

## Quests

| # | Quest | Goal | Reward |
|---|---|---|---|
| 1 | A Fresh Start | Clear 3 cottages | $600 |
| 2 | Paving the Way | Add 4 connected road tiles | $450 |
| 3 | Home on the Coast | Build 3 roadside homes | $700 |
| 4 | Lighting the Harbor | Power 3 homes | $650 |
| 5 | A Place to Gather | 2 markets and 1 park | $950 |
| 6 | A Town of Our Own | Town hall and 24 residents | $1,800 |
| 7 | More Watts | Upgrade the power plant | $1,150 |
| 8 | A Wider Shore | Expand the island | $1,600 |
| 9 | Healthy Neighbors | Working clinic | $1,000 |
| 10 | Island Makers | Working workshop | $1,100 |
| 11 | A Quiet Corner | Working library | $950 |
| 12 | Room for Rail | 48 residents and 2 expansions | $2,700 |
| 13 | All Aboard | Working train station | $4,300 |
| 14 | Runway Plans | 80 residents and 3 expansions | $4,700 |
| 15 | Cleared for Takeoff | Working airport | $6,800 |

After the last quest, the island is yours in free build.

## Expansion

Open **Expand** and tap a plot. A green card is ready to buy.

- There are 14 plots around the island.
- **Price:** $1,500 + $1,100 × expansions so far.
- **Population needed:** 16 + 8 × expansions so far.
- **Corner plots** include a second power station. They cost $6,000 extra, need 6 expansions first and need a neighboring plot.
- **Endless expansion:** after all 14 plots, enlarge the whole island again and again for $25,000, then $10,000 more each time.

## Islands

Press **⛴ Island ferry** to travel.

| Island | Look | Pass price | Residents needed |
|---|---|---|---|
| Founding Isle | Lighthouse and pine trees | Free | – |
| Palm Isle | Turquoise water and thatched buildings | $15,000 | 40 |
| Metro Isle | Glass towers and bright lights | $40,000 | 80 |

A ferry pass is bought once. Cash, wallet, quests and the day count are shared. Each island keeps its own land, buildings and residents. Travelling clears the undo history.

## Weather

Events can start after day 4, with a 17% chance on a clear day.

| Weather | Days | Effect |
|---|---|---|
| Rain showers | 2–3 | Each park and garden earns +$12 a day |
| Storm | 1–2 | Supply −30%, happiness −6, thunder |
| Heatwave | 2–3 | Power demand +25%, happiness −4 |
| Tornado | 1 | Destroys up to 3 power poles, happiness −8 |
| Snow | 2–3 | Power demand +20% |
| Fog | 1–2 | Rail line income halved |
| Rainbow | 1 | Follows rain or storm with one perk |

Rainbow perks: $800, happiness +8, power +25% or income +50%.

## Workers, currencies and rewards

### Workers

You begin with 2 workers and can hire up to 8. A building takes a worker until it is finished, and does nothing until then. Hiring costs 5 💎 and $2,000 times your current worker count.

### Currencies

| Icon | Name | Use |
|---|---|---|
| $ | Cash | Everything |
| 🐚 | Shells | 20 buy 1 gem |
| 💎 | Gems | Hire workers |
| 🔨 | Golden Hammers | Finish a building instantly |
| 🎟️ | Event tokens | 10 buy 1 hammer and $2,000 |

Each finished building gives 2 shells, with an 8% chance of a bonus hammer.

### Treasure

A **Catch treasure** button appears every minute or two. It can give shells, gems, hammers, cash or event tokens.

### Daily gift

Log in 7 days in a row for the big reward. Three weekly gift sets rotate. Missing a day restarts the streak.

## Holiday events

Events switch on automatically around the date. Each adds a ground tint, decorations, themed tokens and, for some, falling effects.

| Event | Token | Collectible |
|---|---|---|
| Christmas | 🎄 | Candy canes |
| New Year | 🎉 | Party poppers |
| Valentine's Day | 💝 | Love letters |
| St. Patrick's Day | 🍀 | Lucky clovers |
| Easter | 🥚 | Painted eggs |
| Fourth of July | 🎆 | Sparklers |
| Halloween | 🎃 | Candy |
| Thanksgiving | 🦃 | Pies |

You can pick an event or turn them off in Settings.

## HarborView

Walk through your town in first person.

- **Touch:** left side walks, right side looks.
- **Keyboard:** `WASD` or arrow keys, drag to look.
- **Controller:** sticks walk and look, B exits.

Residents chat about nearby buildings, the weather and holidays. Some ask for something: tap **Tap to accept** to add a wish (up to 6). Building it pays half its price (at least $100) and 5 shells, sometimes with a gem.

## Sharing, saving and backups

- **Autosave:** the city is saved in your browser after changes and every 15 seconds.
- **Island codes:** *Get my island code* creates a `HARBORISLE-` code. A friend uses *Visit a friend* to look around. Visiting is view-only and does not overwrite their save.
- **Export .txt:** downloads or shares a full backup.
- **Import .txt:** replaces the current game with a backup.
- **Start over:** deletes the current city and restarts the tutorial.

Clearing browser data erases your save, so export a backup first.

## Settings

| Setting | Options |
|---|---|
| Appearance | Dark mode |
| Weather events | On or off |
| Mobile mode | Touch layout on or off |
| Music | On or off, with volume |
| Sound effects | On or off, with volume |
| Local tax rate | 0–20% |
| Graphics | Low, Medium, High, Ultra |
| Holiday events | Auto, a chosen holiday, or Off |

Graphics default to Medium in mobile mode and High otherwise.

## Sound and music

- Six embedded music tracks with crossfades
- Synthesized effects for building, demolishing, quests, weather and buttons
- Positional ambience that changes with zoom: surf, wind, rain, crickets, birds, traffic and buildings

## Technical details

- Single HTML file with embedded art, fonts, music and engine (about 24 MB)
- [three.js](https://threejs.org/) r160 for rendering
- Web Audio API for sound
- Gamepad API for controllers
- No server or account. Progress stays in `localStorage`:
  - `harborstead-city-v2`: city
  - `harborstead-audio`: audio settings
  - `harborstead-gfx`: graphics level
- Respects the reduced-motion system setting

### Run locally

Download the HTML file and open it in a modern browser with WebGL enabled. No build step or install is needed.

## Known issues

- **Palm Isle specialty buildings are not in the build menu.** The code defines 20 of them (such as Coconut stand, Tiki bar, Surf shop and Palm resort), but no tab lists them. HarborView residents on Palm Isle can still wish for them.
- **Music credits are incomplete.** Settings credits four of the six tracks and leaves out the two by PurrpleCat.
- **Power station levels above 9 are lowered to 9** when the game reloads.

## Credits and licenses

**Game:** HarborStead by Neko Games.

**Music**

- "Beach Vibes" and "Chillwave" by The Mountain
- "Lofi Beats Feeling" and "Technology" by Sub-Clair
- "Beach Resort" and "Discovery" by PurrpleCat

**Third-party assets**

- three.js, MIT License, © 2010–2023 three.js authors
- DM Sans font, SIL Open Font License 1.1
- Fraunces font, SIL Open Font License 1.1
