<div align="center">

# 👁️ Vision Hero

**A gamified vision-training app for children with amblyopia and strabismus.**

Thirty-eight short exercises themed around vehicles, metro maps, rockets, rescue pups and
the zoo — built to make daily eye training something a child asks for rather than resists.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61dafb.svg)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6.svg)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-6-646cff.svg)](https://vite.dev)

<img src="docs/screenshots/home.png" alt="Vision Hero home screen showing the exercise library" width="800">

</div>

## About

Amblyopia ("lazy eye") is usually treated by patching the stronger eye so the weaker one is
forced to work. The patch alone is passive, though — the eye improves fastest when it is
*doing* something visually demanding, which is why eye doctors ask families to add active
exercises at home.

Vision Hero turns that homework into a game. Each exercise targets a specific visual skill
that clinical vision therapy trains — smooth pursuit, saccades, fixation, contrast
sensitivity, acuity under crowding, peripheral awareness, visual memory — and every session
is scored, so a child collects points and levels up instead of counting minutes.

**Compliance is the hardest part of amblyopia treatment.** Everything here is designed
around that: sessions are short, targets are large and friendly by default, mistakes never cost
points, and every round finishes with confetti.

## Highlights

- **Thirty-eight exercises**, each training a different visual skill — including a 3D depth game
  and a passive cartoon for tired days
- **Today's Mission** — one big button plays three short games back to back and awards a
  sticker for the season's album
- **Rescue pups** — eleven games starring ten original rescue pups that a parent
  can name after the child's favourites (stored on the device only)
- **Treatment stages and Patch Pal** — the app follows the stage the eye doctor has set
  (weaker-eye training, recovery, two eyes together, keeping the gains),
  with a patch timer and daily goal
- **Monthly picture check, backup and progress report** — a home vision trend check, a
  backup file for years of records, and a one-page report to bring to checkups
- **Spoken instructions** — every game says what to do out loud, so a child who cannot read
  yet can play on their own
- **English and Russian** — every screen, game and spoken instruction; the device language
  is picked on first start and can be switched in Parent's Corner
- **No countdown numbers** — time is a little car driving towards a finish flag
- **Three difficulty presets** plus manual control over speed, target size and session length
- **Red/cyan anaglyph mode** for dichoptic training with 3D glasses, off by default
- **Animated previews** on every home tile, so a child picks a game by recognising the
  picture rather than reading the title
- **Built for touch** — every control clears the 44px minimum tap target, with type and
  contrast to match
- **Fits the screen** — the home grid and the play area both size themselves to one
  viewport height, so nothing scrolls out of a child's reach
- **Installable and offline** — add it to a tablet's home screen and it launches full
  screen, with no browser chrome, and keeps working without a connection
- **Updates itself** — a new version loads on the next launch or reload; if the app is left
  open, it switches to the new version on its own when it is back on the home screen, never
  in the middle of a game
- **Progress tracking** — XP, levels and per-exercise history saved locally in the browser
- **Sound and haptic-style feedback**: rising tones for hits, a gentle buzz and shake for
  misses; no game ever takes points away
- **No account, no backend, no data collection** — everything stays in the browser

## Exercises

<table>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/rocket-tracker.png" alt="Rocket Tracker" width="100%">

### 🚀 Rocket Tracker
**Smooth pursuit** — a rocket glides along a looping path across the whole screen. Tap it
as often as you can while it moves, keeping the eye locked on a continuously moving target.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/foggy-flight.png" alt="Foggy Flight" width="100%">

### ✈️ Foggy Flight
**Contrast sensitivity** — aircraft appear in thick fog, fading a little more with every
hit. Trains the eye to pull faint shapes out of a low-contrast background.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/traffic-jam.png" alt="Traffic Jam" width="100%">

### 🚗 Traffic Jam
**Visual discrimination** — one vehicle in the grid is different from all the others.
Find it, and a fresh grid appears immediately.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/speedway-saccades.png" alt="Speedway Saccades" width="100%">

### 🏎️ Speedway Saccades
**Saccadic eye movements** — the car jumps from one side of the screen to the other,
forcing the fast, accurate eye jumps that reading depends on.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/lookout.png" alt="Lookout" width="100%">

### 🐶 Lookout (replaces Peripheral Patrol)
**Peripheral awareness with the eyes kept in the middle** — the police pup sits on the
lookout in the centre; when a light flashes briefly at the side, tap the **pup**, not the
light. The answer is always in the middle and the lights are short, so there is no reason to
look away: the child notices them out of the corner of the eye. The old game had the child
tap the edge targets, so they simply looked at them.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/foggy-spotter.png" alt="Foggy Spotter" width="100%">

### 🌫️ Foggy Spotter
**Contrast sensitivity** — every tile looks the same except one, which is slightly faded.
Difficulty controls just how subtle that difference is.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/fire-rescue.png" alt="Fire Rescue" width="100%">

### 🚒 Fire Rescue (replaces Checkpoint)
**Visual discrimination under crowding** — small fires in a block of flats, among look-alike
windows (lamps, flowers, oranges, candles). Tap every fire to spray it out. No clock
pressure: the task is to look carefully, not fast. Windows shrink after each building.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/metro-tracker.png" alt="Metro Tracker" width="100%">

### 🚇 Metro Tracker
**Smooth pursuit** — a train runs slowly back and forth along a winding metro line, and
stations light up as it passes. The wide left-right sweeps exercise full horizontal
eye movement.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/night-search.png" alt="Night Search" width="100%">

### 🔦 Night Search
**Systematic scanning** — the park is dark and a toy is lost. Slide the torch around to
find it; only toys in the light can be picked, so the whole park has to be searched on
purpose. Toys shrink after each find, and the torch is smaller on harder levels.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/sky-catch.png" alt="Sky Catch" width="100%">

### 🚁 Sky Catch
**Pursuit and eye-hand** — treats drift and sway down the sky; steer the pilot pup's
helicopter under them with a finger. A kitten on a balloon is a bonus rescue. Missed treats
just fall away.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/station-hunt.png" alt="Station Hunt" width="100%">

### 📍 Station Hunt
*Needs letters: hidden until **Reading Games** is turned on in Parent's Corner.*
**Acuity under crowding** — find the announced station among look-alike letters packed
close together (E/F/H/L, O/Q/C/G). Crowded fine detail is the core deficit in amblyopia.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/line-navigator.png" alt="Line Navigator" width="100%">

### 🗺️ Line Navigator
**Visual tracing** — follow one colored metro line through a tangle of crossing lines,
using your eyes only, and tap the terminal it reaches.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/railway-crossing.png" alt="Railway Crossing" width="100%">

### 🚋 Railway Crossing
**Pursuit and selective attention** — trains and cars cross the screen on rail lanes.
Tap only the trains and let the cars pass: a go/no-go task that adds impulse control.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/shape-garage.png" alt="Shape Garage" width="100%">

### 🔺 Shape Garage
**Acuity under crowding, for pre-readers** — a car rolls in missing a wheel with a shape on
it; find that wheel on a crowded tyre rack. Uses picture symbols in the spirit of the LEA
Symbols chart (circle, apple, heart, square, house, triangle) instead of letters, with
look-alikes as distractors. Shapes shrink after each find and grow back after a miss.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/pop-out-pups.png" alt="Pop-Out Pups" width="100%">

### 🐶 Pop-Out Pups
**Stereopsis (3D depth)** — every pup is drawn once per eye; one floats out of the screen,
the rest sink behind it. All pups carry the same amount of offset, so only the two eyes
working together can find the odd one. The depth adapts to the child (less after a find,
more after a miss). On hard, every other round is a random-dot stereogram. **Needs red/cyan
glasses, so it only appears while anaglyph mode is on.**

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/cartoon-cinema.png" alt="Cartoon Cinema" width="100%">

### 🎬 Cartoon Cinema
**Passive dichoptic viewing** — a looping cartoon (rocket launch, metro ride, night flight).
With the glasses on, the weaker eye sees the full picture while the stronger eye gets a
dimmer copy with soft patches drifting over it, so parts of the story are only visible to
the weaker eye. Stars pop up now and then; tapping one shows the child is still watching.
Without anaglyph mode it plays as an ordinary full-colour cartoon.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/count-the-carriages.png" alt="Count the Carriages" width="100%">

### 🚇 Count the Carriages
**Visual span and counting** — a metro train rushes past a window for a second or two;
how many carriages did it have? Answer cards show dots as well as the digit. Small numbers
are seen at a glance rather than counted, so this trains taking in a whole picture in one
look. A wrong answer just sends the same train past again.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/rocket-dot-to-dot.png" alt="Rocket Dot-to-Dot" width="100%">

### 🚀 Rocket Dot-to-Dot
**Eye-hand coordination and saccades** — slide a finger from 1 to 2 to 3… to draw a
kite, bus, car, rocket, star or plane, which then takes off. Each number is read aloud as it
is reached. Harder levels use more dots, and hard adds unnumbered decoy dots.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/zoo-hide-and-seek.png" alt="Zoo Hide & Seek" width="100%">

### 🦁 Zoo Hide & Seek
**Visual closure** — zoo animals hide behind bushes, crates and rocks with only an ear,
a back or a tail showing. Find the animal that is named. Less of each animal shows on
harder levels.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/bus-driver.png" alt="Bus Driver" width="100%">

### 🚌 Bus Driver
**Eye-hand pursuit** — drive the bus along a winding road with a finger and pick up the
passengers at each stop. The bus only moves while the finger stays on the road near it.
With the glasses on, the road is drawn for one eye and the bus for the other, so steering
needs both eyes' pictures combined.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/hangar-match.png" alt="Hangar Match" width="100%">

### ✈️ Hangar Match
**Shape discrimination** — drag each aircraft into the hangar that shows its shadow (or
tap the hangar). On hard the shadows are turned at an angle, so the outline has to be
recognised whichever way it faces.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/car-wash.png" alt="Car Wash" width="100%">

### 🧽 Car Wash
**Systematic scanning** — rub every mud spot off a muddy car, then watch it drive off
sparkling. Spots get smaller, more numerous and fainter on harder levels, so the whole car
has to be searched. With the glasses on, the mud is visible only to the target eye.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/spot-the-difference.png" alt="Spot the Difference" width="100%">

### 🐧 Spot the Difference
**Visual comparison** — two small zoo pictures side by side; find the two or three things
that are different (missing, swapped or, on hard, resized). There's no time pressure, and
a sparkle hints at a difference after 15 seconds without a find.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/zebra-stripes.png" alt="Zebra Stripes" width="100%">

### 🦓 Zebra Stripes
**Contrast perception (perceptual learning)** — two grey windows; a zebra hides in the one
with faint stripes (a Gabor patch). The stripes fade after two finds in a row and return after
a miss (a 2-down/1-up staircase), so play settles near the faintest stripes the child can see.
Stripe size is set in cycles per degree for a tablet at 40 cm, using the picture-check screen
calibration.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/rocket-docking.png" alt="Rocket Docking" width="100%">

### 🚀 Rocket Docking
**Localisation** — tap exactly inside a docking ring and the rocket flies in to dock. The
ring shrinks after each docking and grows after a miss, training *where* things are, which
amblyopic eyes are unsure of. The tablet version of the "poke the dot" pleoptic exercise.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/rail-maze.png" alt="Rail Maze" width="100%">

### 🚂 Rail Maze
**Visual tracing** — drive a train through a random maze to the station with a finger.
The train won't cross a fence; it stops until the finger comes back to it. Bigger mazes and
thinner fences on harder levels.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/paint-the-fire-truck.png" alt="Paint the Fire Truck" width="100%">

### 🎨 Paint the Fire Truck
**Fine eye-hand control** — pick a paint pot and tap each part of a rocket, fire truck or
bus to colour it. Harder pictures have more, smaller parts (lights, hubcaps, windows) and
thinner outlines. Calm, so it suits long patching sessions.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/vehicle-pexeso.png" alt="Vehicle Pexeso" width="100%">

### 🃏 Vehicle Pexeso
**Visual memory and detail** — the pairs memory game. Harder levels have more, smaller
cards and look-alike vehicles (car / taxi / SUV, bus / trolleybus / minibus).

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/lion-in-the-cage.png" alt="Lion in the Cage" width="100%">

### 🦁 Lion in the Cage
**Simultaneous perception** — the first step of the orthoptist's synoptophore sequence.
Through red/cyan glasses one eye sees only the lion and the other only the cage; drag the
cage until the lion is inside and tap *Got it!*. Where the child lines them up is saved as a
rough home reading in prism dioptres (a game, not a measurement). **Glasses only.**

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/fusion-stars.png" alt="Fusion Stars" width="100%">

### ⭐ Fusion Stars
**Fusion, with a built-in check** — a night sky drawn for both eyes, with the stars split:
some only one eye sees, some only the other, some both. Only both eyes together see and count
them all. Counting one eye's stars only is a sign of suppression, and the game says "look with
both eyes" instead of marking it wrong. **Glasses only.**

</td>
</tr>
<tr>
<td width="50%" valign="top">

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/crane-tower.png" alt="Crane Tower" width="100%">

### 🏗️ Crane Tower
**Pursuit and timing** — a block swings to and fro on the builder pup's crane; tap to drop
it onto the tower. The eyes follow the swinging block and the tap has to come at the right
moment. A missed block just tumbles away; a finished tower gets a cheer and a new one starts.
Harder levels swing faster, with narrower blocks and a taller tower.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/recycling-sort.png" alt="Recycling Sort" width="100%">

### ♻️ Recycling Sort
**Eye-hand control and shape** — rubbish arrives on the recycling pup's belt; drag each
piece into the right bin: green for glass, blue for paper, yellow for plastic, like the
bins at home. Easy uses two bins. A tap on a bin works too.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/snowflake-match.png" alt="Snowflake Match" width="100%">

### ❄️ Snowflake Match
**Fine detail** — the snow pup holds up a snowflake; find its twin among flakes drifting in
the sky. The flakes differ only in small details (side branches, tips, centre): two
details on easy, one on harder levels, where the flakes are also smaller.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/bubble-rescue.png" alt="Bubble Rescue" width="100%">

### 🐢 Bubble Rescue
**Pursuit and discrimination** — bubbles rise and sway from the sea floor, each carrying a
sea creature. Pop only the ones with a lost baby turtle and let the others float away.
Harder levels send more, smaller bubbles with more sway.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/jungle-trail.png" alt="Jungle Trail" width="100%">

### 🐾 Jungle Trail
**Saccades and scanning** — paw prints lead through the jungle from the jungle pup to a
hiding animal; tap them one by one, in order. Each tap is a small, accurate eye jump to the
next print. Harder levels scatter bird tracks in between, with smaller prints and longer
trails.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/scooter-signs.png" alt="Scooter Signs" width="100%">

### 🛴 Scooter Signs
**Visual acuity** — at every corner a road sign shows an arrow; tap the big button pointing
the same way. The arrow is drawn on a five-by-five grid like the direction charts
(tumbling E, Landolt C) used to measure children's sight. It shrinks after each right
answer and grows after a wrong one, settling at the smallest arrow the child can read.

</td>
<td width="50%" valign="top">

<img src="docs/screenshots/misty-dinos.png" alt="Misty Dinos" width="100%">

### 🦕 Misty Dinos
**Contrast sensitivity** — grey dinosaurs stand in a grey, misty valley and the dino pup
asks for one. The mist thickens after each find and clears a little after a wrong tap,
settling at the faintest shapes the child can find.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/screenshots/ball-fetch.png" alt="Ball Fetch" width="100%">

### 🎾 Ball Fetch
**Tracking in depth** — swipe the ball out of the child's hand towards the park (a dotted
line shows the aim; the swipe's direction and length choose where it lands); it flies in an
arc, shrinks as it goes further away, bounces and rolls behind a bush. Tap the bush it hid behind and the dog
runs to fetch it. Following a target that moves in depth, then holding its place in mind
once it is hidden. On harder levels the ball rolls behind one bush, comes out, and hides
behind another (tracking through a gap).

</td>
</tr>
</table>

## Made for five-year-olds

- **Today's Mission.** The big yellow button picks two games the child has played least
  recently, then finishes with Cartoon Cinema. Each game runs for the *Daily Mission Game
  Length* (2 minutes by default). Finishing the mission earns one sticker per day for the
  season's album (see below).
- **Spoken instructions.** Each exercise reads its instruction aloud when it opens, and the
  new games also speak each round's prompt ("Find the heart wheel!"). This uses the
  browser's built-in voices, so it works offline.
- **No countdown numbers.** The seconds counter is replaced by a little car driving along a
  road to a finish flag. The new games never take points away for a wrong tap.
- **Picture-first home screen.** Every tile, including the new ones, has an animated preview.
- **Works with the glasses.** Every game supports red/cyan mode. Picture-based games recolour
  their emoji into the calibrated target or scenery colour with an SVG filter, and targets
  drawn over scenery (the mud on the car, the bus on the road) are added on top of it, so
  the scenery eye never sees a target-shaped hole.

## Rescue pups

Eleven games star original rescue pups: a police pup (Night Search, Lookout), a pilot pup
(Sky Catch), a fire pup (Fire Rescue), a builder pup (Crane Tower), a recycling pup
(Recycling Sort), a snow pup (Snowflake Match), a water pup (Bubble Rescue), a jungle pup
(Jungle Trail), a city pup (Scooter Signs) and a dino pup (Misty Dinos).

**Ball Fetch** stars the family instead: a boy in glasses and the family dog, a golden
cocker spaniel, with her faceted two-colour ball. The child's and the dog's names are set
in **Parent's Corner → Profile Settings** (the dog is called Sarabi until renamed). In **Parent's Corner → Rescue Pups** a parent can
give them the names the child uses. The names appear in the game titles and spoken
instructions, and are stored only on that device, so the public app carries no one else's
characters or trademarks.

No game takes points away for a mistake: a wrong tap gets a gentle shake and sound, never a
lower score.

## Treatment plan and Patch Pal

Amblyopia treatment runs for years and changes along the way: patching, sometimes surgery,
then training the weaker eye, then both eyes together. **Treatment Plan** in Parent's Corner
lets a parent match the app to the stage the eye doctor has set. Choosing a stage applies
its settings once; everything stays adjustable, and the app never changes stage by itself.

| Stage | What the app does |
|-------|-------------------|
| **Free play** | No restrictions (the default) |
| **Recovery** | Games and missions are paused behind a get-well screen; Patch Pal stays available |
| **Weaker-eye training** | One eye with the patch on, before or after surgery: red/cyan mode off, patch check before playing |
| **Two eyes together** | Red/cyan mode on: Lion in the Cage, then Fusion Stars, then Pop-Out Pups. Start only when the eye doctor or orthoptist agrees |
| **Keeping the gains** | Shorter (1-minute) mission games after patching is reduced or stopped |

- **Patch Pal** is a patch-time companion. A pirate timer runs on the wall clock, so it keeps
  counting with the app closed, and is credited to the day the patch went on. It shows
  today's time against the daily goal, the last seven days, and has ±15-minute buttons for
  a forgotten timer. Reaching the goal earns one pirate sticker per day. A forgotten timer
  is capped at 8 hours.
- **Patch check.** In the one-eye stages, tapping a game or the daily mission while the
  timer is off asks "Patch on, glasses on?" first. One tap starts the timer and the game.

## Monthly picture check and backup

- **Monthly picture check** (Parent's Corner) is a short home check with picture symbols
  (circle, square, house, apple, in the style of the LEA Symbols chart), drawn at their real
  size for a fixed distance.
  - **Setup:** a one-time card calibration (drag a box to the width of a bank card) makes
    millimetres accurate on each screen.
  - **Distance:** 1 m, with the parent tapping what the child names or points to, or 40 cm,
    with the child tapping.
  - **Crowding box:** optional, as crowded symbols are harder for an amblyopic eye.
  - **Procedure:** lines from 0.05 to 1.0 (logMAR 1.3 → 0.0), five pictures a line; three
    right passes a line and three wrong ends the check. It starts two lines easier than last
    time, and never goes below what the screen can draw sharply.
  - **Results:** saved per eye with distance, glasses and crowding, shown as a chart and a
    table. The card shows **Due** after 30 days.
  - This is a **trend check, not a medical test**. Its value is doing it the same way every
    month and bringing the history to checkups.
- **Backup** saves everything to one `vision-hero-backup-YYYY-MM-DD.json` file: progress,
  stickers, game history, the patch log, picture checks and settings. It goes through the
  tablet's share sheet (Files, Drive, email) or as a download.
  - **Restore** checks the file first and asks for confirmation in the page before
    replacing anything.
  - The screen's own colour and size calibration is kept, since the backup's came from
    another screen.
  - Parent's Corner recommends a new backup after 30 days.

## Seasonal sticker albums

Treatment runs for years, so rewards change with the seasons. Each season (by the local
calendar) has an album of **two pages of 12 stickers**: Autumn Forest and Harvest Farm,
Snowy Days and North Pole Express, Spring Garden and Windy Skies, Beach Holiday and Summer
Road Trip. The page order swaps every year, so the same season looks different next time.
Winter runs December to February and counts as one album.

- **Today's Mission** stickers fill the current album in order. Finishing a page gets a
  trophy and a spoken cheer. Once both pages are full, extra stickers come from the
  vehicle set.
- **Patch Pal's** daily-goal stickers are pirates, kept in the album's Pirate Chest.
- **Viewing:** tap the sticker shelf on the home screen to open the album. Stickers still
  to win show as faint shadows, and earlier seasons stay as tabs.

## Progress report

**Progress Report** (Parent's Corner) puts everything the app recorded over a chosen period
(4 weeks, 3 or 6 months, everything, or since a date) on one page to bring to checkups.
- **Patch time:** total, daily average, days the goal was met and days worn, with a weekly
  (or 30-day) chart against the goal.
- **Picture checks:** the home results in the period, as the chart and table.
- **Game practice:** sessions, days and minutes by skill, plus the Lion in the Cage readings.

The period never starts before the first record, so averages aren't diluted by days before
tracking began. **Print / PDF** prints a clean white page (or saves a PDF from the print
dialog), and **Copy as text** puts a plain summary on the clipboard for an email or
message. The report says clearly that it is home data, not clinical measurements.

## Languages

The app speaks English and Russian (Русский). On first start it follows the device
language; switch it any time at the top of Parent's Corner (**Language · Язык**). Speech
uses the device's own voice for that language, so on a tablet without a Russian voice
installed, add one in the system text-to-speech settings.

Texts are written in English in the code and looked up in `src/locales/ru.ts`; a missing
translation falls back to English. Pup names are typed by the parent, so the Russian
sentences keep them in the nominative ("{name} ищет мишку").

**Recorded Russian voice.** Every Russian line the games say (185 of them) is also recorded
with a natural ElevenLabs voice ("Ekaterina"), in `public/voice/ru/`. `manifest.json` maps
each exact line to its clip; `speak()` plays the clip when there is one and otherwise uses
the device's voice. The clips are loaded into memory in the background, so they play
instantly and work offline. Lines with names were recorded with Гонщик, Скай, Маршал,
Крепыш, Рокки, Эверест, Зума, Трекер, Либерти, Рекс, Адам and Сараби: type those names in
Parent's Corner to hear them; any other name is spoken by the device's voice. A new or
changed line has no clip until it is recorded and added to the manifest, and is spoken by
the device's voice until then.

## Parent's Corner

<img src="docs/screenshots/parents-corner.png" alt="The Parent's Corner settings screen" width="800">

Every exercise reads from one shared configuration, so you can tune a session to the child
rather than to the game:

| Setting | What it does |
|---------|--------------|
| **Treatment plan** | Stage and daily patch goal (see above) |
| **Rescue Pups** | Names for the ten rescue pups, stored on this device only |
| **Reading games** | Show games that need letters (Station Hunt); off by default |
| **Picture check / Backup / Report** | Monthly picture check, backup file and progress report (see above) |
| **Difficulty** | `easy` / `medium` / `hard` presets for speed, target size and grid density |
| **Movement speed** | How fast targets travel — lower it for younger children |
| **Target size** | 20–100px; larger targets suit deeper amblyopia |
| **Session duration** | 10–300 seconds per round |
| **Sound effects** | Feedback tones on and off |
| **Full screen exercises** | Fill the whole screen when an exercise starts |
| **Daily mission game length** | 60–240 seconds per game in Today's Mission |
| **Cartoon Cinema length** | 1–10 minutes for a free-play show |
| **Spoken instructions** | Read instructions aloud on and off |
| **Eye angle compensation** | −30 to +30 prism dioptres (+ = eyes turn in). Draws the two eyes' pictures that far apart in Lion in the Cage, Fusion Stars and Pop-Out Pups, so an eye with a residual angle can still line them up. Set it to the orthoptist's near measurement, or leave 0 |
| **Anaglyph mode** | Red/cyan dichoptic rendering, **off by default**, with per-device colour calibration (see below). Pop-Out Pups is only shown while it is on |
| **Cartoon Cinema: strong-eye picture** | 0–100% brightness of the scenery eye's copy of the cartoon (anaglyph mode only) |

Progress, level and per-exercise history are stored in the browser's `localStorage` under
`eyequest_user`; exercise settings under `eyequest_config` and the display calibration under
`eyequest_display` — nothing is uploaded anywhere.

### Red/cyan anaglyph mode

Anaglyph mode is **off by default**, so the app plays in ordinary colours out of the box; turn
it on in Parent's Corner when using red/cyan glasses. With it on, targets render in one
colour and all scenery in its complement — red and cyan by default. Wearing red/cyan glasses, the eye behind the red filter sees the targets
clearly while the other eye sees only the background, so the weaker eye has to do the work
while both eyes stay open. This is the dichoptic principle used in clinical amblyopia
software.

### Display calibration

<img src="docs/screenshots/display-calibration.png" alt="The display calibration panel" width="800">

Panels differ in how saturated their red and cyan primaries are, and inexpensive glasses
differ in what they actually block, so the textbook pure red / pure cyan pair ghosts badly on
some combinations. Enabling anaglyph mode reveals a calibration panel where both colours are
adjustable:

- **Target and scenery brightness** — the strongest control. No filter blocks the opposite
  colour completely, and a full-intensity target leaks the most, so dimming the target is
  what stops it ghosting as a grey outline through the other lens.
- **Colour pickers and hex fields** for the target and scenery colours.
- **Starting points** — presets for dimmer scenery on bright screens and green- or
  blue-shifted cyan for filters that leak.
- **Live preview**, plus a **full-screen test** on a pure black field. Use the full-screen
  test to judge a setting: the lit settings page around the inline preview reaches both eyes
  and masks the very ghosting you are looking for.
- **Swap colours** — if the glasses put the red lens over the other eye.
- **Reset to classic** — back to pure `#FF0000` / `#00FFFF` at full brightness.

To calibrate: open the full-screen test, put the glasses on and cover one eye at a time. Dim
the target until it disappears through the scenery lens while staying clearly visible through
the other one. On laptop LCDs the useful range is usually 50–70%; training in a dim room
helps, because backlight bleed means screen black is never fully black.

The calibration is saved **per device** under its own storage key, separate from the exercise
settings, so it is set up once for a given screen and survives changes to difficulty,
duration and the rest. It does not sync between devices — to reuse it elsewhere, copy the
colours and brightness levels across.

Ask your ophthalmologist or orthoptist whether dichoptic training is appropriate, and which
eye should be behind the red filter.

Pop-Out Pups assumes standard red-left glasses, with the target-colour filter over the left
eye. If the lenses are the other way round, the odd pup sinks into the screen instead of
floating out. It is still the only one that looks different, so the game still works.

## Running it full screen

The home screen and every exercise lay themselves out inside a single viewport height, so
the app already uses the whole window without scrolling. To lose the browser chrome as well:

- **Install it (best for daily training).** On an Android tablet, open the site in Chrome and
  choose *Install app* / *Add to Home Screen*; on iPad Safari use *Share → Add to Home
  Screen*; on desktop Chrome or Edge, use the install icon in the address bar. The
  [web app manifest](public/manifest.webmanifest) requests `display: fullscreen`, so
  launching from the installed icon opens the app with no browser UI at all.
- **Or let exercises go full screen.** *Full Screen Exercises* in Parent's Corner (on by
  default) puts the app into full screen when an exercise starts.

A web page cannot put itself into full screen on load — browsers only grant it in response to
a tap or click — which is why the app asks at the moment an exercise begins, and why
installing is the way to have it open full screen every time.

### On tablets

Several things are tuned for a child using this on a tablet:

- A [service worker](public/sw.js) caches the app, which is what lets Android install it as a
  real standalone app rather than a browser shortcut — and means a session runs with no
  connection at all.
- The screen is held awake for the length of an exercise, so the tablet does not dim while a
  child is watching a slow target without touching anything.
- Pull-to-refresh is disabled, so swiping down on a target cannot reload the app mid-exercise,
  and double-tap zoom and tap highlights are off, so every tap lands on the target.
- The layout keeps clear of camera cutouts and rounded corners via safe-area insets, and
  follows the screen through rotation.

One caveat: **iPhone Safari does not support the Fullscreen API**, so the in-app setting has
no effect there — installing to the home screen is the only route. iPad and Android both
support either.

## Getting started

**Prerequisites:** Node.js 18 or newer.

```bash
npm install     # install dependencies
npm run dev     # start the dev server on http://localhost:3000
```

Other scripts:

```bash
npm run build    # production build into dist/
npm run preview  # serve the production build locally
npm run lint     # type-check with tsc --noEmit
npm run clean    # remove dist/
```

## Deployment

Pushes to `main` build the app and publish it to GitHub Pages via
[.github/workflows/deploy-pages.yml](.github/workflows/deploy-pages.yml).

One-time setup: in **Settings → Pages**, set **Source** to **GitHub Actions**.

The site is served from `https://<user>.github.io/vision_hero_trainer/`, so `vite.config.ts`
sets `base` to `/vision_hero_trainer/` for production builds. Renaming the repository means
updating that value.

## Tech stack

| | |
|---|---|
| **UI** | React 19, TypeScript, Tailwind CSS v4 |
| **Build** | Vite 6 |
| **Animation** | Motion, canvas-confetti |
| **Icons** | lucide-react |
| **Audio** | Web Audio API (generated tones, no audio files) and the Web Speech API for spoken instructions |
| **Storage** | Browser `localStorage` |

Components follow the [shadcn/ui](https://ui.shadcn.com) conventions and live in
[`components/ui`](components/ui). Screens and the original twelve games are in
[`src/App.tsx`](src/App.tsx); the newer games live in [`src/games`](src/games),
together with their shared timer, start screen and anaglyph tint helpers
([`src/games/common.tsx`](src/games/common.tsx)). Sound, speech and colour helpers are in
[`src/feedback.ts`](src/feedback.ts), the in-game progress bar in
[`src/GameHud.tsx`](src/GameHud.tsx), and shared types and presets in
[`src/types.ts`](src/types.ts) and [`src/constants.ts`](src/constants.ts).

## Disclaimer

Vision Hero is a training aid, not a medical device, and it does not diagnose or treat any
condition. It is meant to complement — never replace — the treatment plan prescribed by a
qualified eye care professional, including patching schedules, glasses and follow-up
appointments. Always follow your ophthalmologist's or orthoptist's instructions on how long
and how often a child should train.

## License

Released under the [Apache License 2.0](LICENSE).
