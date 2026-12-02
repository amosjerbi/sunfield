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

## The city

One map, all in one file. The city stands in the middle of the Valley, gray and fenced off, until you've finished 5 errands. Drive up to the fence and a card shows how many are left. On the fifth errand the fence comes down, the colour comes back, and traffic, people and police move in. Your progress is saved in the browser.

## The marina and boat yard

On the lake shore, down a switchback road across from the Old Mill. It's gray and gated until you've finished 5 beach errands.

- Narrow waterfront roads, a plank quay and finger docks you can drive on, and a boat ramp into the lake
- Boat storage racks, a boat hoist, a chandlery and a small service station, with sailboats, tugs and a steamer moored alongside
- Trailer jobs: hitch up a boat trailer and reverse it into the marked bay. The straighter you park, the better the pay
- Boats to sail: touch a moored boat with your truck to take the helm and roam the lake, and press R (D-pad down) to get back in the truck. Motor boats, sailboats, tugs and the steamer all handle differently, and leave a foam trail that spreads and fades
- Frogs on lily pads out on the lake: sail close and they leap into the boat, each one topping up a third of a boost tank. They hop back onto their pads a while after you've gone
- Marina runs: fishing rods, tackle boxes, bait, outboard motors, propellers, rope and anchors

## The Farm Machinery Depot

A big red barn you can drive into, with a silo, a machinery yard and a corn patch, across the road from Lakeside Cottage. It's gray and gated until you've finished 5 farm errands (anything to or from the Old Mill, Hilltop Farm, Vineyard or Orange Grove).

- Touch the blue tractor with your truck to drive it. R (D-pad down) puts you back in the truck, and your errand picks up where you left it
- Slower and heavier than the truck, but it keeps its grip and speed on grass, sand and hills
- Towing jobs: hitch a hay wagon, water tank, plough or disc harrow and take it across the valley, by road or straight over the fields

## The railway

A single-track line runs all the way round the valley, over three stone viaducts. Its workshop yard, with a level crossing, engine shed and signal box, is near the Vineyard. The yard is gray and gated until you've finished 5 hill errands (anything to or from the Little Chapel, Shepherd's Hut, Hilltop Lookout, Woodcutter's Camp or Lakeside Cottage).

- Touch the red engine with your truck to drive the train: a diesel shunter with two coaches and a boxcar. R (D-pad down) puts you back
- It stays on the rails: fast, self-steering, and the only way over the viaducts
- Railway jobs: take sleepers, signal lamps and spare parts to five halts round the line
- Narrow service roads run beside the track on both sides of the yard

## The Postal Center

A sorting warehouse with loading docks and mail cages, on the main avenue past City Hall. It opens after 5 city errands.

- Touch any of the little red post trucks to drive it. **R** (D-pad down) puts you back in the truck
- It is small and quick: it accelerates, brakes and turns harder than your truck on city streets
- Mail rounds: load five envelopes at the docks, then post them to houses around town. A spinning envelope marks each door; ease through the ring on the street outside and the envelope flies to the door. Finish before the clock runs out for a bonus
- The valley bus: once the city opens, touch the green-and-cream bus beside City Hall to drive it. Stop in the ring at a bus stop and the villagers waiting by the shelter climb aboard (you'll see them in the windows), then drive them to a stop in another part of the valley: the Railway Station, Marina Gate, Beach Road, the farms, the Chapel or Lakeside. They hop off and stroll away, and each run counts as 5 errands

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
