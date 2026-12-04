# Sunfield

A cosy Three.js driving game: pick a vehicle, run errands around a painterly valley, and try not to bounce your cargo out of the bed. Finish 5 errands to unlock the gray, fenced-off city in the middle of it, with traffic, police and weather.

Play it at [sun.ajerbi.com](https://sun.ajerbi.com).

Inspired by the work of [iorama.studio](https://www.instagram.com/iorama.studio/).

![Start screen with Bruno, the blue dropside truck](screenshots/start-screen.png)

![Driving through the sunflower field](screenshots/sunflower-field-drive.png)

![Sunflower rows under an open sky](screenshots/sunflower-field-rows.png)

![Golden-hour beach run with a bed full of beach balls](screenshots/beach-evening.png)

## Play

Open `index.html` in a browser (a recent Chrome, Safari, Firefox or Edge with WebGL2). Three.js, the fonts and the icons load from CDNs, so you need an internet connection.

## Controls

| Key | Action |
|---|---|
| W A S D / arrows | Drive |
| Shift | Fire boost |
| Space | Handbrake |
| H | Horn |
| C | Camera |
| T | Skip to the next time of day |
| Y | Cycle the weather: Auto, Clear, Fog, Rain |
| R | Back to the road |
| M | Mute |
| Esc | Pause |

On the start screen, use ‹ › to pick a vehicle and drag to spin it. On phones, touch and drag anywhere to steer, and hold the fire button to boost.

### Game controller

| Button (Xbox names) | Action |
|---|---|
| Left stick / D-pad ← → | Steer |
| RT or A | Gas (the trigger gives partial throttle) |
| LT or B | Brake and reverse |
| X | Handbrake |
| RB, LB or L3 | Fire boost |
| Y | Horn |
| D-pad ↑ / ↓ | Camera / back to the road |
| Select (View) | Next time of day |
| Start (Menu) | Pause |

Menus work with the controller too: pick a vehicle with ← →, start with A, and move through the pause menu with ↑ ↓. A 🎮 badge on the start screen shows when a controller is detected, and it rumbles on hard hits.

Browsers only see a controller after you press one of its buttons with the page open. On macOS, an 8BitDo in Switch mode works in Safari but not in Chrome or Brave, whose own Nintendo driver doesn't accept it.

## Areas

| Area | Where | How to unlock | What's there |
|---|---|---|---|
| The city | The middle of the valley | Finish 5 errands anywhere | Traffic, people, police, weather and town runs |
| The marina and boat yard | On the lake shore, across from the Old Mill | Open from the start | Boats to sail, trailer parking jobs, frogs on lily pads, marina runs |
| The Farm Machinery Depot | Across the road from Lakeside Cottage | Finish 5 farm errands (to or from the Old Mill, Hilltop Farm, Vineyard or Orange Grove) | The tractor and towing jobs |
| The railway yard | Near the Vineyard | Finish 5 hill errands (to or from the Little Chapel, Shepherd's Hut, Hilltop Lookout, Woodcutter's Camp or Lakeside Cottage) | The train, round-the-valley line and railway jobs |
| The Postal Center | On the main avenue past City Hall | Finish 5 city errands | Post trucks and timed mail rounds |
| The valley bus | Beside City Hall | Opens with the city | Bus runs to stops round the valley, each worth 5 errands |

Locked areas are gray and fenced off. Drive up to one and a card shows how many errands are left. Your progress is saved in the browser.

## Features

- Three vehicles: Bruno (blue dropside truck, the default), Bianca (camper pickup) and Pippo (cream 504-style pickup)
- On-road, off-road and beach errands with loose cargo physics
- A sunflower field beside the road: rows of sunflowers that sway in the wind and bend aside as you drive through
- Fire boost: fill it with oranges knocked from trees, completed errands, or a full flock of 3 sheep
- A secret bunker with an engine that adds 3 boost tanks
- A lighthouse to climb, off-road ramps, and a lake with fish
- Day, evening and night cycle with headlights
- Sandy beach with tyre tracks, beach balls and a lifeguard tower

### In the city (once unlocked)

- A grid of streets with traffic lights, cars that stop at red lights and give way at crossings, and people walking the pavements
- Traffic you can shove: hit a car and it slides and spins away, then pulls back into its lane
- Police in 80s black-and-white cruisers: knock over a pedestrian or rear-end a cop car to earn a wanted star (shown beside the sheep count), and dive under the lake to lose them. Their flashing lights wash the road red and blue
- Town runs: errands between nine stops downtown (City Hall, Corner Café, Post Office, Flower Shop, Bakery, Grocer, Fire Station, Bookshop and Town Library), each marked by a shop sign, carrying mail sacks, flower pots, birthday cakes and more
- Orange trees along the streets: bump them to knock oranges down
- Fire hydrants on the pavements: knock one over and it gushes water into the air and soaks the road around it
- Wooden piers out over the lake that you can drive along, and off
- Weather: heavy fog, or rain with wet dark roads that reflect street lamps, traffic lights and headlights at night, and the lights coming on. It changes by itself every minute or two, or set it from the pause menu

## Files

- `index.html`: the whole game
- `ford-model.js`: Bruno's mesh (the truck model, packed so the game loads it as a script)
- `music/`: background music and the grass driving sound
- `screenshots/`: images used in this README

## Credits

- Inspired by [IORAMA Studio] game concept (https://www.instagram.com/iorama.studio/)
- Music generated with [elevenmusic.io Studio](https://elevenmusic.io/studio)
