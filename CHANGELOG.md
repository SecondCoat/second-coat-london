# Changelog

## 0.7.1

### Changed
- Smoke is softer and there is less of it: a crash or a bullet's hit
  raises less dust, spinning tyres burn white and billowing, and what
  stands between the sun and the smoke shades it. The disc's own
  impact puffs and glow are left to the Original look.
- Drums, gas bottles, glass and ammunition react to gunfire, blasts and
  cars in both games: gas leaks, glass bursts and ammunition burns.

### Fixed
- On Linux the newest AMD cards, those FSR 4 runs on natively, crashed
  at start-up.
- On Windows the strand hair could lose the graphics device with a
  recent NVIDIA driver.
- Buildings at the end of a street no longer flicker.
- Faint smoke no longer ends in a sharp disc on a dark street.
- Wet car glass no longer sparkles with the open sky in a tunnel.
- Dirt and tyre marks laid over the ground no longer float with a
  shadow of their own: they are lit as the ground under them, without
  a straight edge in the shade, and lying snow covers them.
- The men upstairs in the drug factory can be shot from the yard:
  shots and sight lines go through the doors and windows from where
  the shooter stands, as in the original.
- Someone fighting at your side points the gun at whom they fight, not
  at where you aim.
- A gun being reloaded goes with the hand instead of staying turned
  to the aim and lying twisted in it.

### Black Monday
- Its London has the grass, the generated trees and the London ground
  mod, as The Getaway's has.
- In the High look its blasts, fires and burning people are fire and
  smoke in three dimensions, as The Getaway's are.
- Guns: Mitch starts with his Glock and his MP5, keeps both, and a gun
  he walks over gives him rounds for his own of that kind. Every gun
  has the disc's own rounds and damage, and is aimed, fired, reloaded,
  carried and swapped in the disc's own clips, with their own reload
  sounds and the other hand round the gun; so are the jabs, the raised
  guns and blind fire over and round a wall.
- Fighting: blows follow on as on the disc, enemies strike one at a
  time and as hard as their rank, and cover has its own stances. The
  cuffed fall and lie on the floor instead of freezing in mid-fall, and
  the police cuff the gang themselves.
- Enemies fight whoever is nearest, and alerted ones walk on along
  their route: Harvey survives the courtyard in the first mission, and
  its boss can be killed. The armed police no longer stay in the flat's
  doorway, the flat's stair can be climbed, and Mitch climbs out over
  the attic window's ledge.
- Resting at a wall and healing go by the disc's rules, in each
  character's own clips: healing goes on while others shoot at each
  other, works crouched behind a low wall, and a medi box gives all
  your health back.
- The partners start in their seats, ride along into the next mission
  and get out by rear doors that open, hinged or sliding.
- A new game no longer plays a scene of the first mission before it
  starts.
- The camera on foot stays inside walls and ceilings, and the rooms
  round you are always drawn; a restart in the courtyard no longer
  leaves most of it undrawn.
- When a mission drives your car for you, the traffic keeps off its
  path.
- The torch is a soft hot spot in a weak spill, not a white disc.

### Mods
- Mod API 0.160 to 0.165: a mod can draw the characters' heads and
  hands larger or smaller; fighters in groups who fight, defend, flee
  or surrender, chase and flee in cars and shoot from them; zones,
  several objectives, checkpoints and a camera for a mod's own
  cut-scenes; props that are pushed, carried and thrown; the world can
  be asked for lines of sight, the ground and a way to walk, and blown
  up or set on fire; a mod can tell which game is played; and a person
  playing a clip can be moved without ending it.
- London ground 0.16.1: for Black Monday too, and fewer leaves, above
  all along the walls and kerbs.
- Cheats 1.2.0: plays under Black Monday too, with its own cars and
  guns.
- McDonald's 0.2.0: customers walk all the way to their seats, between
  the tables and along a booth's bench, and nobody sits in the air
  over a basement seat.
- Pubs & bars 0.1.2: the regulars at a bar sit on its stools again,
  not beside them.
- Update them from the mods page.
- New: Smaller heads 1.0.0, for Black Monday, whose people have large
  heads for their bodies: everyone's head is drawn a little smaller, in
  play and in the cut-scenes (90 % by default, 85 to 100 % in the mods'
  settings, F5). What a shot hits stays the same. The game ships it,
  on in a new installation; in an existing one turn it on in the Mods
  tab.

## 0.7.0

### New
- Volumetric smoke (the Atmosphere group's HIGH, and the Graphics
  preset's HIGH): tyre smoke, the dust of crashes and bullets, a
  burning car's column, steam, the world's fires and the exhausts near
  you are real smoke in three dimensions, billowing and lit through by
  the sun and the street. Every puff is stirred by the cars driving
  through it and their wakes, and held off by the walls and the
  ground. In the cut-scenes cigars and cigarettes give a thin thread
  that curls and follows the hand, and a breath of smoke.
- Blowing snow: the wind lifts the lying snow and sweeps it along the
  ground, walls and cars shelter it, moving cars push it aside and
  drag it in their wake, and tyres throw up powder. At its HIGH the
  wind heaps and scours the deep snow and drives streaks of powder
  over it. The Atmosphere group sets it.
- Snow quality (Advanced, beside Deep snow): the snow's sheen and blue
  hollows, its fine relief and ripples, and the tracks' own shade.
- FSR 4 on AMD cards that offer it: natively on Windows, and on Linux
  as the Upscaling row's FSR 4 levels marked EXPERIMENTAL. Where it
  cannot run, FSR 3.1 takes its place.
- Blood by what made the wound: a shot sprays through onto the wall
  behind, a beating splashes aside and gets wetter with each blow, a
  blade throws a sheet, fists draw little, and the drops leave their
  marks where they land.
- Options > Controls > Controllers lists the connected devices, each
  on or off, with a mark on the one giving input. Steering wheels,
  pedals and shifters start off: a pedal at rest no longer turned the
  camera or walked the player by itself.
- VR: haptics in each hand (a shot in the hand that fired it), the body
  under your eyes when you look down, a body of only hands and
  weapons if you prefer, and a VR tab in the options (resolution, HUD,
  snap or smooth turning, body, steering, haptics). With a pair of
  guns the second is held in the left controller and fires along its
  own barrel.
- Touch controls: one thumb aims and fires (a drag that starts on
  FIRE, AIM, RUN, COVER or the throw turns the camera), lock-on works
  by touch, the buttons are pictures that show only when they are of
  use, in the car pedals for the accelerator and the brake, and a
  TOUCH tab in the options moves them where you want them.
- Apply asks to restart when the saved settings wait for one: RESTART
  NOW, or IGNORE. Where the game cannot restart itself (the PS5, the
  phones) it asks you to.
- The Graphics preset's EXTRA HIGH, above HIGH: an 800 m view, whole
  hedges, the finest shadow cascades and the Lighting group's EXTRA
  HIGH.
- Light count on the Advanced graphics page: how many local lights a
  frame may light (128 to 1024).
- Shader quality on Android and iOS: Full, or Lean, a lighter lit
  shader for phones and tablets. A new installation starts on Lean.

### Changed
- Reflections hold still and stay sharp: every reflection is kept over
  frames, the street's and the river's mirror too, and stochastic
  screen reflections with AMD's denoiser are on, so windows reflect
  better and steadier on the move. Windows reflect the street round
  them without blocky roofs flipping in them while driving, the traffic
  in the reflections no longer moves in steps, and the nearby
  reflections no longer fade in and out while you stand still.
- A wet street reflects to 110 m and the reflection fades out instead
  of ending in a line across the road. The water lies on the paving's
  relief and wears unevenly, so each slab breaks the reflection and the
  lamps' glints its own way. The wet grit's glints up close come with
  the Lighting group's HIGH and above.
- Reflections HIGH keeps the street mirror and the nearby reflections;
  a settings file at the old HIGH gets them once. With the reflections
  off no screen reflection is left on the windows.
- A mod's interior (a shop, a pub, a station) has a reflection of its
  own: its floor no longer mirrors the street, the sky and the lit sign
  outside, nor shows a pale band beside every person on it. With ray
  tracing on, what the screen cannot reflect is traced.
- Under the High lighting the lights add up as light: two lamps on a
  wall no longer give several times the light of one, and a wall the
  sun meets at an angle no longer darkens too fast. Ambient occlusion
  and the bounced light are counted once, and the bloom, lens dirt,
  light shafts and flares open and close with the eye's adaptation.
- The post-processing group's local tone mapping makes way for local
  exposure: bright areas are pressed down and dark ones lifted where
  they are.
- The cars' headlamps look like lamps, a bulb before its reflector
  behind fluted glass, not white discs, with a halo in the rain and a
  tint of each car's own; their beam on the road is weaker and even.
- 512 local lights a frame (256 on phones): a night drive often had
  more lamps about than the 256 before.
- Fair-weather clouds are heaps in three dimensions at every level, and
  a weather front's storm has a natural look.
- Free roam starts under the sky of a random mission, as in the
  original, not always the same sunny morning.
- With the generated trees, the parks are closed: no sky between the
  trunks (St James's Park seen from The Mall, Hyde Park), shrubs along
  the parks' edges and under the walls of trees, Hyde Park's stacked
  hedges grow from the ground, and lawn covers the cracks round them.
  A far tree is lit as the tree itself, and no bare branches float in
  mid-air in winter.
- The remaster's police: a patrol that sees a crime, or that you ram,
  joins the chase whatever the heat, and a witnessed crime starts a
  pursuit from heat 25. Patrols no longer vanish as soon as they are
  out of sight; in a pursuit they drive by road on their sirens to
  where you were last seen, their crews stay in the car unless you are
  on foot or all but standing, and more cars come with the heat. In
  free roam a pursuit lasts 20 s without contact, and the two nearest
  patrols answer a car theft. A mission's police can be shaken off as
  before.
- Traffic: cars no longer drive through each other at junctions, one
  of two cars that meet waits, and the three-point turns are gone:
  parked and wrecked cars, and your own standing car, are passed over
  the centre line when the way is clear.
- Wall cover: a shot round a wall's end leaves from past its end, not
  into the wall; a doorway's edge is an edge you can step out past or
  fire blind round; stepped out by the stick with a gun drawn, the body
  aims with the view. Enemies duck into a crouched cover and rise from
  it by the crouching clip, not at once.
- Steep stairs are climbed at the pace of the original's climbing
  clips, no longer hopped up from tread to tread.
- The chase camera comes fully to rest: it no longer crept on for
  seconds, which shimmered in the car's reflections.
- Cut-scenes: the camera's exposure holds every face in the frame, so a
  face by a window and the street outside no longer burn white. The
  world round every place a scene cuts to is loaded before the cut; a
  cut that is not ready waits behind the loading screen with the
  soundtrack paused, instead of the city streaming in on screen. The
  light on a character no longer jumps as the cast moves.
- The Advanced tab keeps the choices that are the player's, some 43
  rows instead of 118; Strand hair and Ray tracing are groups on the
  Graphics tab, and Vehicle damage is on the Gameplay tab under
  Assists.
- The first start's look page shows two views of each look,
  Westminster Bridge and The Mall.
- The packages carry London's baked lighting: the High lighting no
  longer bakes it on a first start, on the phones neither.
- On Windows and Linux there is a package per CPU level: the default
  for most PCs, one for older CPUs, and two for newer ones. A CPU too
  old for its package is told which one to take.
- Android: a new installation starts without strand hair and without
  indirect light; a start that fails while preparing the graphics steps
  down on the next one and says so on the main menu.
- iOS: strand hair is off by default; a new installation starts on the
  MEDIUM preset from the A16 and on every M chip, older ones on the
  lighter graphics. The menus and the touch buttons keep inside the
  notch.
- On phones the player's car is not drawn into its own side mirrors:
  it took a fifth of the GPU's time on an iPhone.
- The drops on the lens are off by default and come with the
  Post-processing preset's CINEMATIC alone.
- The Android and iOS apps have the PS5 title's icon.
- macOS draws the remaster's graphics by deferred lighting, as Linux,
  Windows and the PS5 do.

### Fixed
- The game did not run on a Mac: the graphics did not come up, and
  then the device was lost within seconds or the picture had black and
  magenta patches. It starts and keeps running now, and a first start
  no longer shows the spinning wheel for some 40 s while it prepares
  the graphics.
- On some Android tablets with an Adreno 650 the game crashed while
  preparing the graphics, or ran at about 10 frames a second; on some
  phones and tablets with a Mali GPU it died there too. Such devices
  started and played in our tests.
- On iOS the app ended before its window opened.
- On Android the touch buttons were missing, and so were the
  subtitles, the prompts, the street life and the grass, tree and
  glass data, while the lighting was baked again on the device.
- On Windows VR fell back to the screen whatever runtime was active:
  the package now carries the OpenXR loader.
- The lighting's bake no longer runs out of memory: it waits for the
  loading screen and goes in blocks when memory is short. A texture
  that finds no memory waits and goes up a level smaller, where it
  ended the game, and far textures give up their sharpest level when
  memory runs short.
- In the shade on the deferred path the darkest parts were nearly
  black.
- Frank turned nearly black in McCormack's lock-up, and the cast in the
  lab of one of Frank's cut-scenes; a pedestrian could glow white
  indoors, and people on a mod's underground platform far under the
  street were black at night.
- Under a broken cloud deck all the shade round you no longer
  brightens or darkens at once as you pass under a cloud's edge.
- A damaged car's doors and boot lid no longer cast shadows of their
  own as blocks beside it, and a car beside a street lamp no longer
  throws a shapeless block.
- Distant cars' tail lamps no longer flicker, and brake lamps no longer
  blink.
- FSR 3.1 and the TAA no longer smear glass, water, glows, particles,
  smoke and hair, and a camera cut no longer leaves a frame of motion
  blur or ghosts of the shot before.
- A car passing by no longer leaves white patches in the windows'
  reflections, nor wobbles a curved roof's traced reflection.
- With MSAA no thin fringe runs along wet ground and cars' outlines.
- Patches of another facade's windows no longer show through the upper
  floors of a frontage.
- A mod's shop front, where the disc had lit windows, is no longer
  painted flat white in the traced reflections, and no ground cover
  grows in doorways or under a roof.
- Turning ambient occlusion off turns off nothing else, and when FSR
  3.1 cannot run the picture is still upscaled and smoothed.
- Missions: a retry no longer blows up a parked car against a barrel
  and wakes the guards; the getaway cars leave the depot through its
  gate instead of ramming it; a saved game at the warehouse no longer
  sets off a wreck again and alerts the gang before you arrive; the
  stair into the cargo ship's cabin climbs to its top, and the cabin is
  drawn from there; mission characters no longer stand for good off
  their path.
- Black Monday: its missions were checked through and what held them
  up was fixed: race opponents drive the course, keep their place and
  no longer fall through the world, and a wreck no longer finishes;
  characters walking a path keep to it; Sam takes occupied cars in two
  more missions.

### Performance
- The packages are built with a profile of the game played, for speed:
  about 6 % less CPU time on Linux and Windows. macOS, Android and iOS
  are built with it too.
- The default Windows and Linux package takes 3 to 5 % less CPU time
  on the main thread than the one for older CPUs.
- Strand hair behind walls or out of view is neither posed nor
  simulated, far figures' strands give way to their hair cards, and a
  slow frame no longer makes the hair slower and the next frame slower
  still (down to 3 frames a second).
- Mods' buildings come in without hitches: their uploads are spread
  over the frames, the openings they cut stay in the city, their
  collision is built when something first touches it, and only what
  changed is looked at again.
- People that the view cannot see are not posed, nor are mods' moving
  models in rooms out of sight.
- Mods' scripts are compiled once and kept, and after a hitch they
  catch up two steps, not four.
- A cut-scene loads only what its next shots show, less than half of
  what it held.
- The generated trees' leaf cards are cut to their leaves: about 0.2 ms
  of the GPU off a park view at 1440p.

### PS5
- From this version on the launcher updates the title itself: a newer
  release is downloaded, its signature checked, and the title starts
  again on it.
- The title's graphics driver is RADV from a newer Mesa, which puts a
  large allocation together from pieces of free memory: rain no longer
  ends a drive for want of one. The first start after updating compiles
  the shaders again.
- Free roam should no longer run out of memory as it loads, a first
  start with no shaders compiled yet included: memory is kept back for
  the graphics and fewer shaders compile at once.
- Installing the HD textures no longer fails with "Broken pipe", and an
  install that does not fit says so before it starts.
- The disc helper starts on firmware 14.x, up to 14.42.
- Rain costs less: the wet ground's reflections are traced only where
  the screen has no answer, and the rain's sound no longer takes 4 to
  5 ms a frame.
- A new installation runs at 60 fps by the dynamic resolution, and
  starts without the volumetric smoke (still in the options).
- A frame of 80 ms every 2 seconds, from the log, is gone.
- The title no longer turns the system's variable refresh rate off.
- The side mirrors cost less, and a first start sets the reflection
  probe to TRACED.

### Mods
- Mod API 0.159 to 0.160: a car's headlamps can be Xenon or LED in its
  `vehicle.ron`; a placement hidden in the world stays loaded, so a
  train's doors or a shop's shutters hide and show at once; a
  placement's cuts open the city wherever you are; a model's node can
  end its faces' draw distance (`far`); a mod's zones and trains come
  alive only while you are inside one of that mod's interiors; scripts
  are compiled once and cached, catch up two steps after a hitch, and a
  script file that is bytecode is refused.
- London ground 0.15.0: the leaves on the ground are whole leaves,
  strewn one by one.
- London Underground 0.8.1 and Pubs & bars 0.1.1: lighter to draw. The
  train cars have a quarter of the triangles, a pub's bottles and rooms
  are drawn only from nearby, and the stations and pubs come alive only
  for a player on foot at their doors, not while you drive past.
- Car pack 0.2.2: its cars' headlamps look like lamps, as the game's
  own do now.
- Strand hair 2.0.1: Jake is clean-shaven as painted, his beard no
  longer over his lips, and Liam's twists are his hair, not a hat.
- New: Piccadilly lights 1.0.0. Piccadilly Circus's signs light up at
  night and throw their colours on the Circus, its cars and its people,
  and the facades round it are floodlit.
- Update them from the mods page.

## 0.6.3

### Changed
- With the generated trees, hedges stand as narrow walls behind the
  pavement, not as wide bushes over it, and trees keep their lower
  trunks clear of side branches and leaves.

### Fixed
- On Android phones with a Snapdragon 8 Gen 2 or 8 Gen 3 the game
  stopped at "PREPARING THE GRAPHICS" on every start. It starts now.
- On Android the first start no longer shows "not responding" while it
  prepares the graphics, and quitting during that time no longer
  crashes.
- A PC without Vulkan (a virtual machine, Remote Desktop, a missing
  driver) is told so and what to do, instead of being offered a crash
  report.
- The centred on-foot camera takes effect as soon as it is chosen in
  the options, not only when a game starts.
- At Low and Medium shadows the parked cars cast theirs again: a
  street's pedestrians and birds no longer take every shadow.
- Under a low morning sun cars and pedestrians cast their full
  shadow, not a quarter of it.
- The Embankment's lanes stayed dry and without puddles in the rain;
  they get wet now.
- McCormack's lockup, the cargo ship's hold, Charlie's depot and the
  Soho restaurant's entrance hall are lit and kept dry as the rooms
  they are, not as streets under the sun.
- Dark specks no longer show through a distant tree's crown.

### Mods
- Mod API 0.158 to 0.159: a placement can stay in the world wherever
  you are (its cuts and collision too), and the draw distance has no
  4 km limit any more.
- The London Eye 1.4.0: only its own Eye is seen, from every distance;
  from about two kilometres away the original's showed beside it.
  Update it from the mods page.

## 0.6.2

### New
- On-foot camera on the Gameplay tab: OVER THE SHOULDER as before, or
  CENTRED, the player in the middle of the screen with the free view
  kept. Aiming still goes over the shoulder.
- Rebinding a control onto a button another action already uses asks
  first: the row reads "ALSO <action>: SWAP?", confirm swaps the two,
  back cancels.
- The performance overlay (F3) shows each GPU pass's draw calls and
  triangles, and how much the culling left out.

### Changed
- Occlusion culling is always on; its option is gone.

### Fixed
- On some AMD graphics cards under Windows the game could crash at the
  main menu as it built its graphics, and the window could stop
  answering for half a minute at the start. The graphics are now built
  beside the window, which keeps answering.
- Crouch and Take Cover bound to the d-pad no longer zoom the camera
  as well.
- Every shader is now optimized on Windows, Linux and the PS5, as the
  lighting's already were. 0.6.1 lost the graphics device on an NVIDIA
  card whose settings used two that were not (traced ambient occlusion
  at half resolution and variable rate shading).
- When the graphics device is lost, the crash report says which pass
  the GPU was in, and on NVIDIA under Windows it carries the GPU's own
  crash dump.

### Performance
- The London Underground's trains running beneath the street are no
  longer drawn while you are above ground: they could push the GPU's
  time to 60 ms and more in bursts while driving.
- The Underground's stations and other mods' interiors are drawn only
  while they can be seen, and the city's parts the view cannot reach
  are left out.
- The reflections draw less: each face of the reflection probe leaves
  out what is hidden or too small to see, and the traffic in it is
  drawn coarser.
- Large models of mods get coarser versions for the distance, made
  once and kept in the cache.

### Mods
- Mod API 0.157 to 0.158: an interior placement takes portals, its
  openings, and is then drawn only while one of them is in view or you
  are inside.
- London Underground 0.8.0: its stations have portals, so they are
  drawn only from underground or while a way down is in view. Update
  it from the mods page.

## 0.6.1

A hotfix for Windows and Linux. The other platforms get the same build,
with its faster first start and the new mod API.

### Fixed
- On some AMD graphics cards under Windows (older Radeons on AMD's own
  driver) the game could crash as it built its texture cache. On those
  cards the textures are now converted on the CPU instead.
- The texture cache's first build runs at full speed again behind the
  loading screen. 0.6.0 held it back there as it does in the menu and
  in play, which made the first start much slower.
- A crash report now says more when the game stops answering: how
  long a frame had hung. On Windows it also names the error that ended
  the game and where it came from.

### Mods
- Mod API 0.156 to 0.157: a mod's placed model can plant trees and
  bushes the game grows itself (with the generated trees), and its own
  look of them for the original's trees.

## 0.6.0

### New
- The London Eye turns and takes you up: the gate to its plaza is
  open, a capsule's doors open as it passes the boarding platform, and
  it carries you 135 m over the Thames, two minutes a turn (London's
  half an hour in its settings), with its drive, its steel and its
  doors heard quietly. Online too. The packages ship it, turned on.
- The options explain themselves: a line under the options says what
  the selected row does and what it costs most (GPU, CPU or video
  memory), and when the cursor rests on a row a panel beside it tells
  what each choice means, what it costs and when a change is felt.
  Setting help under Advanced > Display turns it down or off.
- Subtitle language: the cut-scenes' and story movies' subtitles in
  French, German, Italian, Spanish or Dutch, whatever the speech
  language. The disc has them in English alone; the translations are
  the remaster's own.
- Volumetric clouds at three levels (LOW, MEDIUM, HIGH): towering
  cumulus with flat bases and round crowns, lit from above and below.
  At HIGH the deck casts its own shadows on the city, shows in the
  reflections, and a weather front crosses the sky before each spell of
  rain or snow: a band of dense cloud coming up the wind with a dark
  storm line, anvils on its tallest towers and a veil of rain under it.
- Natural turning on foot: the body turns with its own weight, the walk
  follows it round a curve, a sharp turn from standing steps round on
  the spot, and the body leans into the turn. Turning on foot on the
  Gameplay tab: NATURAL, or QUICK for the turning as it was.
- The driver's feet work the pedals: the right foot between the
  accelerator and the brake, the left on the clutch at a change.
- A side mirror shows your own car's flank along its inner edge, and
  under the High lighting the car itself; with the ray traced
  reflections the mirror is traced.
- Cast models (Advanced > Characters): DETAILED draws the cast in the
  game as its cut-scene models, with their heads, fingered hands and
  sharper textures.
- Interiors lit by their own light: under the High lighting a room
  lights the people and cars in it from its painted light, place by
  place, they cast soft shade on it, its lamps give their highlights,
  the eye opens indoors and the air is the room's, not the city's.
  Relight prelit parts (off by default) makes a room's painted light
  again from its lamps, with the day through its windows.
- Anti-aliasing: FSR 3.1 NATIVE AA, the picture at its own resolution
  through FSR 3.1; OFF and 2x MSAA beside it.
- Dynamic resolution on the Display tab: with FSR 3.1 the resolution
  follows the frame time.
- Reflection quality TRACED goes with the ray traced reflections,
  traced ambient occlusion can run at half resolution (OFF / HALF /
  FULL), and variable rate shading is an option (off by default).
- The graphics benchmark draws the same frames on every PC, times the
  options one by one at a day and a night view, suggests more than a
  preset (single steps down that are hard to see, the dynamic
  resolution, steps up with time to spare), and checks a suggestion it
  applied at the next start. A first start aims it at the display's
  refresh rate.
- After a crash in the graphics driver as the texture conversion
  started, the crash page offers to convert on the CPU instead
  (Texture conversion on the GPU, Advanced > Graphics).

### Changed
- On Linux, Windows and the PS5 the remaster's graphics are drawn by
  deferred lighting, the same picture for less of the GPU's time. The
  original's lighting, MSAA, VR, macOS and the phones draw as before.
- Anti-aliasing is temporal by default, without MSAA; ORIGINAL keeps
  4x MSAA and LOW runs none.
- Street lamps light the street between them, not a small pool under
  each mast.
- Struck enemies give with the rounds, step back, and fall to the heavy
  ones, the round leading the fall.
- Kerbs are taken by the tyre and the wheel: the tyre folds round the
  edge, the wheel rides up on its spring, and a car driven aslant onto
  or along a pavement no longer hops, rocks or is thrown.
- In the first person the driver's eyes sit over the wheel and the
  dashboard.
- The indicators' tick is louder from the seat.
- Work in the background (the texture cache, the lighting bake, the
  mods' images) holds back while the frames suffer, and the menu's
  badge lists each task: no more menu at one frame a second on a weak
  GPU.
- On a CPU with slow and fast cores the frame's threads keep to the
  fast ones.

### Fixed
- On some Macs the game did not start ("static world pipeline").
  MoltenVK's own messages are in the log now.
- The hospital's patients lie in their beds.
- The hospital's main stair climbs to the ward floor.
- Big Walter is no longer held in place by every hit.
- McCormack, hit on the gun arm, no longer puts his hands up and stands
  there unkillable: a hit disarms no mission character on its way.
- The gangs shout the right lines for the story: Frank's enemies no
  longer say Hammond's name at first sight.
- No rain or snow inside a car's cabin.
- Rain no longer splashes in the air over the Embankment.
- No dark ring round the camera on a wet street.
- From the seat, a door's window no longer shows the road's leaves
  blown up over the pane.
- Lines of light across the floor and down the arches of St Pancras's
  arcade.
- Blocks that only cast a shadow cast it from every heading.
- The wall round a lit window no longer sparkles.
- The clouds no longer jump when the weather changes their set, nor
  their shadows.
- Strand hair: no pale patch over an ear, no box round the eyes, a
  buzz cut keeps its stubble, and dark hair no longer shines white or
  silver.
- A lamp that reaches your car's cabin casts its shadow first, and a
  room's lamps under the road no longer glow through the street.
- A part of the world loaded again is there at once, not faded in.

### Performance
- Deferred lighting takes 0.5 to 3 ms off a frame's GPU time on a
  desktop card, and the frame is recorded on several threads at once.
- The traced sun shadows at half rate, the sun's shadow maps without
  the casters hidden behind the buildings, the local lights, the
  mirrors and the lit passes without work no pixel reads.
- The clouds' LOW costs half of MEDIUM.
- A room's light is kept for the session, so a street streamed again
  bakes nothing.
- The mods' placements are loaded, drawn and felt only near you.

### PS5
- Deferred lighting by default; a first start's volumetric clouds at
  MEDIUM.

### Mods
- Mod API 0.142 to 0.156: a placement turns round an axle (a wheel
  and its gondolas, online too) and tells its clock; a mod's people
  play its models' clips, wear clips in layers over what they do
  (carrying a tray as they walk), are sent to stand at a place and
  find their way round what stands between; the mods hear what the
  pedestrians hear (a shot, a blow, an explosion) and their people
  cower, put their hands up and say the disc's lines; a mod's copy of
  one of the disc's files under a name of its own; escalators that
  carry people; a placed interior lit by its own bake; a mod's glass
  as clear glass with rain running down it (Glass panes, the Lighting
  group's EXTRA HIGH) and its mirrors traced with the ray traced
  reflections.
- The London Underground 0.7.0: King's Cross St. Pancras on the
  Metropolitan line, escalators with moving steps and handrails,
  handrails on the stairs, and people keeping left.
- London's monuments 1.2.2: the Victoria Memorial's water stays inside
  its basin's rim.
- Cars converted from Assetto Corsa: the driver's hand takes the car's
  own gear lever to its gear and the indicator stalk, the pedals,
  paddles, clutch and handbrake move, the dashboard's tell-tales and
  dials light, the needles follow the revs and the speed, the car's
  own indicator tick is heard, a door card opens with its door, and
  the driver sits under its maker's eyes. Materials its maker blends
  or cuts out are drawn so.
- Update them from the mods page.
- New on the mods page:
  - The London Eye, as the packages ship it.
  - Pubs & bars: every pub and bar of London to walk into, sixty of
    them, each with a front of its own and a room behind it with its
    bar, pumps and seats. The one you walk into is full: regulars at
    the tables, the fruit machine, the darts and the fire, staff who
    pull you a pint, a jukebox, the murmur and the regulars' talk. A
    shot empties it in a panic. On the map view and the minimap.
  - McDonald's: the twelve McDonald's of London as they were in 2002,
    each with its front, counter, menu boards, kitchen, dining room
    and basement. Customers queue, order, carry their trays and eat,
    the crew in their caps serve and call the kitchen, and you can
    order too. On the map view and the minimap.

## 0.5.0

### New
- The first start asks how you want to play: the remaster's graphics
  or the original's, the remaster's gameplay or the original's, and a
  free or a locked camera, each with a picture of what it gives.
- Street life: with the remaster's pedestrians, in free roam, people
  are about something. They sit on London's benches and on the rims of
  Trafalgar Square's fountains, stroll over its squares, wait under the
  bus shelters, stop at shop fronts, run errands and talk to each other
  in London voices. They look about as they go: at whom they talk to, a
  car going by, somebody coming the other way, you. Online too.
- London's monuments: the fountains of Trafalgar Square, the Victoria
  Memorial and Hyde Park run with water, their basins filled, with
  their sound near by and lamps under the water at night. The packages
  ship it, turned on.
- The London Underground: real stations under the streets, dressed in a
  kit of our own: tiled halls and platforms, posters, lit train
  indicators with the next trains, trains with cabs whose doors open,
  people who wait, get on, sit and get off. The trains and platforms are
  heard as in 2002: where the train goes, the next station, "mind the
  gap", the doors. The packages ship it, turned on.
- FPS mode: in the first person on foot the drawn gun is held in view
  by your own arms, raised to the eye to aim, lowered to sprint; a long
  gun's butt in the shoulder, the SMG and the sawn-off low in both
  hands.
- First person in the car only: the seat's view when you drive, the
  camera over the shoulder on foot.
- Combat: every shot kicks the gun and the aim and they come back, and
  Aim locks on to the next target as in the original (on a pad). The
  crosshair opens with the shots' spread and the kick; a dot alone is a
  choice on the Gameplay tab.
- A car's spray in the rain: the tyres throw droplets and a fine mist
  lit by the lamps, red behind the tail lamps, white in a following
  car's beam.
- Rain rings on the Thames and on open water.
- Indoors, the world outside is muffled the deeper you go, and the rain
  is not heard.
- The London map: with a pad the map's centre is the cursor, and R1 sets
  the waypoint there.
- Cheats: Repair my car makes your car as new.

### Changed
- Strand hair is groomed: each character's hair is the groom made on
  their own head, up to 160 000 strands, drawn and lit as fibres,
  shadowed through itself and moving with the body, and the nearest
  pedestrians wear theirs, body hair too, in natural colours, the scalp
  painted under them. The grooms come with the Strand hair mods; the
  hair the game grew itself is gone.
- The grass is a mown lawn of real grass sprigs, thinner under trees
  and worn along walls and kerbs.
- The parks have their ground: Hyde Park's, Green Park's and St James's
  lawns and the gardens behind the tree walls are grass with trees on
  it, where the sky showed between the trunks.
- The trees are shaded as a crown: darker deep inside, lit through at
  their edges.
- The streets' facades are dressed with downpipes, cameras, lamps and
  cabinets, the open streets too, not the alleys alone.
- The weather keeps to the sky: the clouds and the wet streets come and
  go with the rain, so the dry, sunny hours are back.
- At dusk the sun sets below the horizon and the moon takes over in the
  dark, where the light stopped at six and came back up.
- The wet streets glint on the asphalt alone, in finer points near by,
  not over smooth paving like noise.
- At night a face lit by a lamp keeps its colour, and the lamps' light
  off the ground reaches the figures: no grey metal faces in the dark.
- A strike plays its own animation at its own speed and lands when the
  blow does. A policeman's truncheon reaches you instead of striking
  the air beside you.
- Knocked-over objects are heavier, never left hanging in the air, and
  knock people down.
- The remaster's pedestrians notice a car late, as people do, and leap
  out of its way with the animation.
- Reflections on windows, the river and the puddles hold still, and
  windows reflect further, the one behind a car's glass too.
- In a jam a car honks once and shouts once, as in the original, not
  every few seconds.
- Less dust from a crash or a shot.
- The cut-scenes' cast no longer squints.
- Under the original's gameplay your steps fall with your feet.
- Settings: Tuned is now called Remaster.

### Fixed
- Dotted lines of sky down facades and across the streets: the cracks
  between the world's pieces are closed.
- Facades that flickered in and out beside some roads.
- A crash after a minute or two of play on Intel graphics under
  Windows ("you must wait on the current flight frame before
  acquiring").
- A start that died on some Windows PCs as the window was made again
  after the splash.
- Present timing is really off on Windows: a first start turned it on.
- A crash on Windows that is no panic is logged, with where it
  happened.
- With FSR 3.1 chosen on a GPU that cannot run it, the picture is
  upscaled the simple way instead of not at all.
- On Android a second launch no longer quits the running game, and
  some phones draw the world in the rain again. On a phone a menu tap
  that resumes the game no longer leaves Fire held.
- On the PS5 textures are converted on the GPU, the strand hair is off
  by default, and the title keeps within its memory.
- FSR 3.1's history no longer flickers from a pass that wrote it in the
  wrong format.
- In a cut-scene the cast is no longer coloured by the room's lamps,
  which the original never lit them with (Frank went blue-violet in
  one).
- A pad without a known mapping has its triggers.
- A kerb made of one long sloping face is stepped onto.
- Getting into a car no longer leaves you stuck holding a body that does
  not come out.
- At Low damage a single crash no longer makes the engine steam.
- In the tailing missions the lights ahead are held only close to the
  car you follow, not three junctions on.
- A guard without a patrol no longer stands still at a junction.
- A row of benches stands on its sloping pavement, not in it or over
  it.
- A lamp's own post no longer casts a black square round its foot.
- Towers that stood across a road are drawn only where their street is
  seen.
- Some traffic lights had no glow at night; every light glows.
- Some cars' brake lamps lit white with the headlamps.
- A long gun stays in the gun hand during a carjack.
- Online, a server no longer stands still when bodies fall in two
  places at once.

### Performance
A third measured pass, every change keeping the picture and the game
as they were.
- The graphics: trees behind buildings are not drawn, the world's
  depth is laid before its colour, the static world, the figures'
  bones, the occlusion test, the shadow casters and the local lights
  do less work every frame, glass is left out of the opaque pass, an
  interior casts no sun shadow, and the lit shaders are optimized on
  every platform, not on Windows alone.
- Cars: their shadows in the lamps' light are cast from a coarse model,
  the traffic's beams within a budget, and a crash in a detailed car no
  longer stalls the frame.
- The simulation and the mods: the traffic, the pedestrians, the
  placements and the mods' passes keep their work between frames; the
  mods' models load a few at a time and keep less in memory; free
  roam's save is written beside the game.
- The packages' assets are compressed archives, read in place.

### Multiplayer
- London life online: the gun you carry is yours again when you come
  back to the server, unless you died with it.
- The other players' pedestrians sit, talk and look about as yours do.
- A mod's gun can sound otherwise when somebody else fires it.

### Mods
- Mod API 0.127 to 0.142: a mod's people follow another or the player,
  take the street's pedestrians and seat them, and crowds on a square;
  a moving placement carries people; fountains, still water in a
  placement and the disc's effects hidden round a place; facades on the
  open streets; the lawn and a fifth texture in a surface shader; a
  car's lit screens, its mirrors' glass and outline; a gun's shot when
  others fire it; grooms for strand hair; a mod's folders as compressed
  archives, and a locked mod's as encrypted ones that unlock in a few
  large writes. The mods' scripts have twice the time they had.
- The mod manager imports Call of Duty 4's guns from your own install.
- Cars converted from Assetto Corsa: their own handling, engine sounds
  inside and out, played as the car's sound bank plays them and as loud
  as the disc's cars, gears, backfires, skid, wind and doors; a model
  detail level, up to the model as its maker made it; its original and
  districts picked from lists; door mirrors from the car's own
  settings; a download without its textures is refused. A car added to
  the traffic no longer empties the streets.
- Cheats 1.1.0: Repair my car.
- London ground 0.14.0: the open streets' facades dressed, fewer
  air-conditioning units, no grass of its own on the lawn, and much
  cheaper to draw.
- A mod's window shortcuts hear their pad buttons too.
- London map view 1.2.0: the pad's cursor. Minimap 1.4.1: cheaper.
  Open interiors 1.2.1: Mark's flat's wall in free roam alone, not in
  the story's cut-scenes.
- Strand hair 2.0.0, Strand hair: pedestrians 2.0.0 and Strand hair:
  Yasmin long 2.1.0: the grooms, made on each character's head.
- The London Underground shows no captions of the announcements.
- HD textures and Generated materials 2.0.1: the same as 2.0.0, as a few
  compressed archives your disc unlocks, so they install much faster.
  No need to update from 2.0.0.
- Update them from the mods page.
- New on the mods page:
  - London's monuments and the London Underground, as the packages
    ship them.
  - Pedestrian dogs: some of the people on the pavements are out with a
    dog, a labrador or a puppy, and passers-by stop for a word about it.
    Free roam.

## 0.4.2

### New
- Online, other players wear their own figures: a character made with
  the MakeHuman characters mod is what everyone else sees, the cast's
  model until it is built.
- A server joined from the main menu is asked for its mods there: one
  join view in four steps (connect, mods, download, enter) with the
  server's mods as a table and the download's speed and time left, and
  the game loads once, straight into the server.
- Emergency vehicles in the traffic: a car on a call drives faster, the
  cars on its way pull over, it goes by them on their other side and
  crosses a red light at a crawl once nothing crosses, on its lights
  and siren.
- "Present timing" under the advanced window options, applied at the
  next start. It is on by default on Linux alone.

### Changed
- Online the sky and the weather are the server's: the same sky and
  rain for everyone, whatever each player's own time of day and rain
  settings, and a player who joins in the rain finds soaked streets.
- The rain's haze by day is lit by the overcast, so the end of a street
  and the skyline no longer turn white.
- Joining a server no longer prints lines of mod names in the chat.

### Fixed
- The lost graphics device of 0.4.1 on NVIDIA cards under Windows
  (drivers 610 and newer) once it rains.
- A lost graphics device in the rain with FSR 3.1, at the moment the
  first drops reach the lens.
- Present timing is off by default on Windows, where a start could die
  in the graphics driver right after the splash.
- Memory the graphics card was still reading is kept until its frame is
  done; a busy frame could hand it out again.
- A shader's loop can no longer run without end on a count that was
  never written.
- A crash when a vehicle narrower than 0.6 m caught fire.
- The cut-scenes' cast no longer looks cross-eyed.
- No faint dashed line across the night sky, far from the moon.
- No seam in a glossy road's highlights over a rise under a low sun.
- A mod's panel with a width wraps its text at that width, not at the
  width of its first line (the chat's lines broke a word a row).
- A mod's placed interior takes the disc's objects that stand in its
  doorway or its walls out of the way.

### Multiplayer
- A server sets how much traffic it keeps (`--traffic`) and the damage
  every player's cars take (`--damage`); `TRAFFIC` and `DAMAGE` in the
  Docker server's settings.
- Server mods can name where a player lives again after a death, hear
  every death, lay the street's dead on a model and carry them, send a
  vehicle on an emergency call, seat people through a car's doors and
  set the snow. Two examples: a hospital (a player who died comes back
  at the nearest hospital's door) and ambulances.

### Mods
- Mod API 0.119 to 0.126: a shield for the player's car; a server's
  mods asked for from a mod's menu page; the pad's button symbols in a
  script's lines; every death as an event, the street's dead and
  emergency calls; people out of and into a mod's vehicle through its
  doors; the player as anyone of the cast; glass in a placement's
  model; a normal map on a plugin's figure; 128 blips a mod.
- Multiplayer 1.4.1: the new join view, server cards that show how
  full they are, a line at the top while a join is under way and a
  notice when it failed.
- MakeHuman characters 0.3.0: the clothes' normal maps and baked
  ambient occlusion, a smoother body and clothes on the player, and the
  police and others in a uniform keep the cast's model. Other players
  see your character online.
- Sky race 1.2.7: the car takes no damage from the pick until the race
  is left, nobody is left up on a course (whoever falls off is put back
  at the last checkpoint, on foot too), and the prompts show the pad's
  button symbols.
- Tuning garage 0.2.6: the sky race is off while the garage has the
  car.
- London life 1.8.0: the postman's depot is a Royal Mail delivery
  office, a sorting hall with a van bay behind a brick front.
- Seasons 1.2.1: single player only (online the weather is the
  server's), and less snow in winter, mostly light falls.
- Character creator 0.3.5: another mod can open it.
- Update them from the mods page.

## 0.4.1

### New
- Assetto Corsa cars and tracks from your own copy of that game, made
  into mods by the mod manager:
  - Tools > Assetto Corsa cars… makes a car you can drive, with its own
    cabin in first person (its dials' needles turn), its skins' colours
    as paints, its handling from its data, its own wipers, lamps that
    light and bodywork that dents. A model without doors of its own has
    its front doors cut out of the body.
  - Tools > Assetto Corsa races… puts a track in a mod of races; K in
    the game lists them. A track is hung over your car and timed from
    line to line, with its grass, water, lamps and smoke.
- A crash handler beside the game: when the game stops without warning,
  also before the menu or with a lost graphics device, a message box
  asks whether to send the report. A lost graphics device's report
  carries what the driver says went wrong.
- Mirrors: the door mirrors and the rear-view mirror are convex,
  silvered behind their glass and a little dusty, and show a mirror's
  view from the driver's seat.
- The Windows programs carry their version, an icon and a manifest.

### Changed
- First person at the wheel: the hands hold the rim from outside and
  feed the wheel through, a MakeHuman figure's fingers bend at their
  joints, the cabin is drawn brighter, and a mod car's dials light with
  its lamps.
- Lamps at night: a lamp's glow spreads as a glare does, with a hot core
  and fine rays round it, and a headlamp's glow sits in its beam. Rear
  lamps and indicators shine away from the car, so brake and reversing
  lamps no longer light its own cabin. A dented car's lamps move with
  its bodywork.
- Wipers: a blade leaves a smear that dries behind it, and the beads
  grow back from specks instead of popping back at full size. A mod
  car's own wipers take the place of the game's blades.
- A mod's vehicle is placed beside other cars: only a car in its spot
  refuses it, not any car within 12 m, which made the cheat menu's spawn
  fail again and again in traffic. A car that cannot be spawned says
  why.

### Fixed
- A light that moves, such as a car's headlamps, keeps its shadows
  instead of dropping them until its turn came, and a car no longer
  casts a shadow into its own beam.
- GTA V cars made into mods dent the right way round and as an ordinary
  car whatever their weight.
- A car with wipers of its own shows its dents and opens its doors.
- No error from the graphics driver's checks on presenting a frame or
  on a fire seen in the traced reflections.

### Performance
A second measured pass, every change keeping the picture and the game
as they were.
- Starting: the shaders' cache is written only when it changed and off
  the main thread (five of a start's eight writes of 160 MB were not
  needed), and the start goes on the moment the lighting's shaders are
  built.
- The graphics: grass, leaves and trees are cheaper to draw, the city's
  walls are tested for the view over several cores, as is what hides
  what, the strand hair's resolve skips pixels without hair, and a
  lamp's shadow map is kept while nothing in it moves.
- The simulation: fewer copies and lists made every frame for the
  player, the pedestrians, the ragdolls and the traffic's contacts; dry
  streets and scenes without strand hair no longer wake the worker
  threads for nothing.
- London map view's script takes a quarter of its time per frame.

### Mods
- Mod API 0.111 to 0.117: a car with a cabin of its own (its dials,
  lever, pedals and rear-view mirror), its own wipers and cabin lights;
  the pad's button symbols in a mod's text; an event when a placement is
  placed, a placement's grass, rain and water by its materials, and
  smoke in the world.
- Tuning garage 0.2.5: its menu plays with a pad: B goes back and drives
  out, the right stick turns the camera round the car, the triggers
  bring it closer and farther.
- Tuning garage, London map view 1.1.3, Sky race 1.2.3, Multiplayer
  1.3.1, London life 1.7.1 and Virtual keyboard 1.1.1 draw the pad's
  buttons as symbols in their prompts and hints.
- Car pack 0.2.1 and Car pack (2002) 0.2.1: the cars dent the right way
  round.
- Update them from the mods page.

## 0.4.0

### New
- Black Monday, the sequel, plays in the remaster from your own disc
  (NTSC-U SCUS-97408). It is an early preview: much of it has not been
  played through yet and its story missions are still being built, so
  expect missions that do not finish and things that are missing. What
  is there:
  - A switch at the top of the main menu picks The Getaway or Black
    Monday. Each game has its own disc page (`bm_iso_path` in
    settings.ron), intro movie, saves, free roam, chapter select and
    credits; switching leaves nothing of the other game behind.
  - Free roam in its London as Mitch, under its own sky, with its
    traffic, parked cars, pedestrians, police and gangs, its lamps and
    flares at night, and its own sounds, engines, music, speech, street
    ambience and room echo. Get into its cars, carjack their drivers,
    and ride its motorbikes: they lean into bends, brake with ABS and
    lift a wheel on the rider's weight (Sprint and Crouch).
  - Its movies (the intro behind the menu, the making-of, the credits)
    and its cut-scenes, with their cast, cars, guns, weather, lighting,
    gunshots, smoke and subtitles.
  - New Game and Chapter Select walk its story, with its branches,
    checkpoints and saves during a mission. Mitch arrests and cuffs (the
    gangs surrender to him), throws tear gas and swaps his guns; Eddie
    holds a man in a grapple with blows, throws and knock-outs and
    shoulders doors open; Sam creeps unheard, crawls through low spaces
    and opens a door a crack from cover. Doors swing, the dead can be
    dragged, a car hands you the gun it carries, and the extras are
    there: races, black-cab shifts and timed chases.
  - Mods say which game they are for; those made for Black Monday load
    under it. Its textures can be upscaled into a mod of their own.
- The HD textures and the Generated materials are downloads on the mods
  page, locked to the disc: the mod manager (and the PS5 launcher)
  unlocks them with your own disc image as it installs them, so you no
  longer need to upscale on your own graphics card. Tools > Upscale the
  textures… still makes them yourself.
- In first person at the wheel: dials behind it (speed, revs, fuel,
  temperature, tell-tales), a gear lever, handbrake, pedals and a
  rear-view mirror; the hands hold the rim at ten to two and go hand
  over hand as it turns with the car's steering. The side mirrors sit
  in their housing, and the rain stays out of the cabin.
- Window recesses: the facades' windows sit in their walls, with a
  reveal around the glass and their reflection in the recess (on above
  ORIGINAL in the Reflections preset).
- Bullet impacts as the disc plays them: holes only where it keeps
  them, dust, debris and glow by the surface hit, splinters off crates,
  leaking water, and a shot fire extinguisher bursting in a cloud that
  makes those in it cough. A smoking car makes those in it cough too,
  and a seat in a car that burns long catches fire. Advanced > Damage
  and physics > Impact craters everywhere (off) adds a crater where the
  disc leaves no hole.
- The European disc (PAL SCES-51159, v2.03 and v3.00) plays. The early
  v1.03 is recognised but not played.
- With Black Monday's disc set up as well, The Getaway's rain is heard:
  Black Monday's rain in the open and on the roof under cover (Options >
  Audio > Rain sound).
- RecompLauncher support in the Linux and Windows packages, and
  `--game <path>` to name the disc image for one run.

### Changed
- One release package per platform: the "-materials" packages are
  gone. London ground and the MakeHuman characters, which they carried,
  are downloads on the mods page like any other mod.
- Cars: a physical clear coat on crowned panels and curved glass, so
  reflections bend over them as on a real car; flakes that glint in the
  sun; road film low on the body by how dirty the car is; the High sky
  and its clouds in the traced reflections, and no more white patches
  from fill lamps. The road is shaded under a car and its wheel arches.
- The High rain: short streaks that lean with the camera's motion and no
  longer brighten what is behind them; drops running down a car leave a
  thin line of water that breaks into beads; splashes are a spray with a
  ring and some mist; your own headlamps no longer light one band of
  rain; beads on the glass glitter less and stay round. Rain and snow
  veil the High sky in the distance too.
- The High exhaust is a trail of puffs that follows the pedal.
- Blood on a car runs down in rivulets that halt and let go in their
  own time, instead of sliding off as one piece.
- The wipers are fitted to each windscreen, so the glass in front of
  the driver is wiped, and the blades are longer on a tall screen.
- The tuned police no longer put a car on your trail just behind you
  once you have lost them; there are more patrols in the traffic
  instead (two when calm, up to four as the heat rises).
- Fewer false windows: shutters, doors and bricked-up or boarded
  windows no longer shine as glass.
- Mods load after the mods they need, whatever their order in
  settings.ron: the order no longer turns a mod off.
- The mod manager makes a mod of GTA V cars from any download, under a
  name of your own: it finds the models, handling and credits itself.

### Fixed
- The game starts on Macs: it stopped with a fatal error after the
  splash.
- No crash on Windows from a pad that connects as the game starts.
- The upscaled textures and generated materials no longer show lines
  between street textures (upscale again, or download them).
- Strand hair no longer turns into a veil at a low resolution, such as
  under FSR 3.1 Performance.
- Facade windows no longer flicker, and a glass facade no longer shows
  a line where its near and far reflections meet.
- A gang car its crew left is an empty car to take, not a carjacking.
- Mark and Frank each say their own lines when they crash or are hurt.
- The driver's side mirror shows what a driver sets it to, and the
  Voyager has its windscreen and roof from the driver's seat.
- A mod car's headlamps no longer leave dark wedges on the road, and
  its light bar lights from the bar, not from inside the cabin.
- Mods' markers in a colour no marker used before are drawn.
- A server's mods are put in place with their own progress (on the PS5
  they stood at 100 % for minutes).

### Performance
Faster starts and fewer waits.
- The lighting's shaders are much smaller and partly built in the
  background while the world loads: on a first start the renderer is
  ready in well under half the time.
- A game starts behind the loading screen, which says what it is doing:
  the player loads on a thread of his own, and the main menu prepares
  Mark and a new game's first cut-scene (on the PS5 New Game froze for
  up to 49 seconds).
- Reflections on the walls, the wet streets and the cars are traced
  once per pixel in a pass of their own.

### Multiplayer
- Players' cars collide once and drive on: a crash no longer pushed
  both cars twice, a touched car no longer stopped for a second and then
  slid, and the traffic lights run on one clock for everyone.
- MULTIPLAYER under FREE ROAM on the main menu joins or hosts.
- Going back to the main menu ends the session: the next game no longer
  ran online.
- Voice chat's microphone works on the PS5 (it only listened before).
- On the official server you come back where you left. A server knows
  you again by a key your game keeps, and server mods can give a player
  doors of their own, park cars for players, run the police and put
  fighters in the world.

### PS5
- The launcher's first start is a set-up: the disc image, the
  recommended mods, preparing the game, then Play. The disc image comes
  from a browser on your computer (an address and a QR code) or from
  the PS2 disc in the console's drive, in about twenty minutes.
- The launcher plays and upscales either game, unlocks the locked mods
  with your disc image, installs packages copied to its packages folder
  and the recommended mods in one go, and marks the tiles that need you.
- The console's keyboard types into the game's text fields; the title
  no longer ships the Virtual keyboard or the Generated materials.
- Large files no longer slow to a crawl as they are written, the
  launcher's words fit their room, and the mods' windows show the pad's
  focus.

### Mods
- Mod API 0.100 to 0.110: the police's heat, crimes, dispatched cars and
  whereabouts; armed characters on your side, against you or neutral,
  who can ride in your car; vehicles that make room among the parked
  cars; lit lamp lenses and flashing lights on mod cars; which game a
  mod is for; rows in the main menu; mods locked to the disc; and the
  rounds a player keeps.
- London life 1.7.0: jobs in free roam from a firm's counter, paid into
  your wallet: black-cab fares, Royal Mail rounds, haulage, trade plates
  at Park Lane Motors, cars stolen to order for a fence at Surrey Docks,
  a chauffeur at the Cumberland Hotel, the car pound and repossessions,
  package runs, getaways with a crew (the alarm brings the police) and
  McCormack's protection round. Fares, guests and the crew's man ride
  along. A 2002 phone (d-pad up) brings messages, the firms' numbers, a
  minicab, your bank balance and a route to a firm's door. The dealer
  sells the Beta cars' new models.
- Beta cars 1.1.0: five more of the disc's unused cars on the road, a
  BMW 3 boy-racer, a Skoda, a Ford Cortina, a Granada estate and an
  Aston Martin V8.
- Car pack 0.2.0 and Car pack (2002) 0.2.0: the lamps' lenses light up
  (headlamps, brake lamps, indicators, reversing lamps, the Met
  Transit's flashing lights), and eleven cars have their windscreens
  back, with rain, blood and wipers.
- HD textures 2.0.0 and Generated materials 2.0.0: our own upscale of
  the disc's textures and the maps made from it, locked to your disc
  (see above). Install them with the mod manager's Install mod… or the
  PS5 launcher's Mods page.
- Minimap 1.4.0: the police on the map, cars as arrows and officers as
  dots, red while they chase (its "The police" setting).
- Multiplayer 1.3.0: MULTIPLAYER on the main menu.
- Character creator 0.3.4, London map view 1.1.1, Sky race 1.2.2 and
  Tuning garage 0.2.3 play with a pad, their prompts naming its
  buttons; the creator opens with d-pad down, shows which button the pad
  is on, and builds what you choose again.
- Update them from the mods page.
- New on the mods page:
  - Pigeons: flocks of pigeons about the city that peck, walk, take
    fright when you come close, fly a round and land again.

## 0.3.1

### New
- The original's camera as an option: Locked camera (Off, Original) puts
  the PS2's cameras in place of the free view, on foot holding its
  bearing while you move and swinging behind you when you stop, at the
  wheel with each car's own framing, the reverse and wall swings and the
  cab views. Car camera (Close, Medium, Far, Original) sets how far the
  chase camera hangs behind. The Gameplay preset's Original level sets
  both, and both apply at once from the pause menu.
- A First person switch on the Gameplay tab. In first person a car's
  indicators show as two green arrows at the bottom of the screen and
  blink the controller's light bar amber.
- Options > Mods > Mod controls rebinds every mod's keys and pad
  buttons, as the Controls tab does the game's.
- The mods' windows are played with a pad: the d-pad moves through them,
  LB and RB go from window to window, the right stick scrolls, B backs
  out. A mod can give the pad a pointer of its own, and an on-screen
  keyboard (the new Virtual keyboard mod) types with the pad.
- The mod manager says when the texture cache lacks textures for the
  mods you turned on, and prepares them there and then.

### Changed
- A failed mission's result stays on the screen for 4 seconds, long
  enough to read why, before the mission starts again.
- The city is silent under a cut-scene or a film: its police radio,
  sirens and crashes no longer play through them.
- Long hair hangs looser and falls over the shoulders: in the opening
  cut-scene Yasmin's hair no longer turns with her head as one bundle.
- A wiped windscreen beads up again as fast as the rain falls on it.

### Fixed
- The shoot-out with the Soho gang ends once they are down, and its
  groups surrender: the mission never ended, however many of them died.
- The Yardies can be killed: they kept the full health their paths gave
  them.
- The prison van in the escort mission no longer stops for the cars of
  its own escort.
- In the drug factory, the masked men stand on the lab's floor, in
  sight: they stood on a hidden floor just above it and shot through
  the walls, unseen. Feet no longer float there either, and after a
  restart the lab is drawn instead of a grey box.
- The car you tail through the city keeps left, overtakes only when the
  other lane is clear, waits for the go on its handbrake (it reversed
  across the police station's courtyard) and no longer gets stuck at the
  lamp post under the arch or behind a closed road.
- A mission's cars that follow a route brake before bends and get
  unstuck.
- The river under a bridge no longer flickers to the sky in the
  reflections.
- Upscaling the textures no longer fails on NVIDIA graphics cards.
- The Windows package no longer needs the VC++ runtime installed.

### Performance
- Shoot-outs: the debris knocked off walls is simulated off the main
  thread and over several cores, and a settled pile lies still until
  something reaches it. Before, it could take most of the main thread.
- Deep snow and the falling flakes are much cheaper to draw.

### Mods
- Mod API 0.92 to 0.99: messages between mods, map blips on the minimap
  and the London map view, the player's outfits, dark rooms, muffled
  sound indoors (where the rain and the night also stay out), the pad's
  buttons in prompts and scripts, the pad's pointer, the on-screen
  keyboard, and a hair style's front line.
- Safe house 1.2.1: the flat furnished, with first-aid kits, a laptop to
  order guns and kits, a wardrobe of outfits, a light switch, a house on
  the maps and your last car parked at the door.
- Open interiors 1.2.0, Minimap 1.3.0 and London map view 1.1.0 for the
  above; Strand hair: Yasmin long 1.1.0 keeps her hair behind her
  shoulders, in front only beside her face; Cheats 1.0.3 and
  Multiplayer 1.2.4 use the touch pad only where the pad has one; Sky
  race shows the pad's buttons.
- Update them from the mods page.
- New on the mods page:
  - London life: buy the missions' buildings and Reggie's pub, keep a
    stash in each, collect their daily takings, and shop on a 2002 web
    from the laptop: an estate agent, a car dealer whose cars wait at
    your door, an importer of guns, a bank and an evening paper. Needs
    Economy and Safe house; free roam, offline.
  - Economy: a wallet the other mods pay from and into, £2,500 to start
    and a statement; online the server keeps it.
  - Virtual keyboard: an on-screen keyboard to type with a pad, for
    other mods' text fields such as London life's address bar. The PS5
    title ships it.

## 0.3.0

### New
- Upscale the textures yourself: the mod manager's Tools > Upscale the
  textures… makes the HD textures from your own disc on the graphics card
  (4x-UltraSharpV2, the ground 4x-PBRify), the cars' paint, lamps and
  cut-scene cars included, and the generated materials (DeepBump) with
  them, into the HD textures and Generated materials mods. The networks
  are downloaded once from our file host. On the PS5 the launcher's HD
  textures page has Upscale from the disc. No PCSX2 pack needed (Linux,
  Windows and the PS5).
- A new mod manager: the mods in load order with their switches, the
  ones that are off below, a search and filters (All, On, Off, Problems)
  with why a mod does not load in its row, a page per mod with what it
  needs and what needs it, and mods installed by dropping them on the
  window.
- Faces: the original characters' painted eyes shade as eyes (a round
  iris with a limbal ring, the whites kept, no glint under the lids),
  their lips have a wet sheen, and brows and lashes grow as strands with
  the strand hair. Lip sync is smooth in the cut-scenes (Options >
  Gameplay > Lip sync: ORIGINAL or SMOOTH). Face enhancements can be
  turned off under Advanced Graphics > Characters, and are off in the
  Original preset.
- Saving in a mission: a save from the pause menu during a mission
  resumes it where you saved, at a quiet moment (otherwise CAN'T SAVE NOW
  and why). Retries still start the mission over.
- Free roam is kept: where you were, your health and guns, and your car
  wherever you left it, with its paint and damage. Free Roam offers
  CONTINUE and RESTART when there is a save.
- Proximity voice chat in multiplayer: push to talk, heard from where
  the speaker stands, on servers that offer the Multiplayer voice mod
  (which the packages ship). Linux, Windows and the PS5, where the
  DualSense's microphone works and voices play on the TV or the
  controller's speaker.
- Reflections at the lower settings: a planar mirror on the wet streets
  and local reflection probes around the camera, on in REMASTER MEDIUM.
  Where reflections are traced, night puddles mirror the lit windows and
  tremble with the rain.
- Android: a gamepad plays the game, a device's own controls or a
  Bluetooth pad; the touch controls hide while it plays.
- A small "Baking lighting" spinner at the top right while the lighting
  bakes in the background during play.

### Changed
- The options are simpler: Display, Graphics and Gameplay show a row per
  group (lighting, shadows, reflections, traffic, damage, assists, …),
  each a preset that reads CUSTOM once you change one of its settings.
  Every single setting is still there on the Advanced tab.
- Strand hair: long hair stays out of the body (it lies on the shoulders
  and moves aside for the arms and hands), holds still at rest, starts
  at rest after a cut, and no longer curls in the rain. Without MSAA the
  strands blend instead of speckling under FSR 3.1 or the TAA; with MSAA
  fine hair no longer turns into a veil. Light scatters through long
  hair, so it keeps a soft sheen in its depth. The simulation runs on the
  graphics card.
- Cut-scenes: the depth of field focuses on the speaker's eyes, a face in
  close-up stays sharp with the street behind it soft, and the focus
  moves to the next speaker as they begin. Rain drops on a windscreen
  blur with the depth of field, and a car's cabin seen from inside stays
  dry.
- The graphics benchmark asks before it applies what it suggests.
- `menu_font` in settings.ron sets the menus in a font you have
  installed, such as the original's Gill Sans.
- The packages no longer ship Dawn.

### Fixed
- The aim assist locks onto police officers coming for you.
- The Republic's restaurant no longer vanishes as the camera comes in
  from the entrance hall or looks down in the bar.
- A police car on your trail no longer appears inside a building (on
  The Republic's first floor).
- Stepping past the end of a wall in cover no longer counts as sneaking.
- An oncoming car's headlamps no longer leave a white blob or cloud
  down a wet street at night.
- A new game starts the sky afresh: a second new game of the same
  mission kept the last one's clock, and its rain came early.
- No triangles in the faces' ambient occlusion with CACAO (the PS5's
  settings).
- In the opening cut-scene a lamp no longer lights Mark's car red from
  inside: a cut-scene car takes the scene's lamps as in the original.
- The player no longer gets stuck half way down some stairs.
- The loading screen's count no longer jumps.

### Performance
A measured pass over the whole game, every change keeping the picture
and the game exactly as they were.
- Loading: behind the loading screen the city is placed as fast as it
  comes in instead of a piece a frame, textures are read in half the
  time with half the memory, a pedestrian's far model shares its near
  model's textures instead of loading its own, and the clouds' noise is
  made in the background and kept for the next start. The shaders'
  pipelines are built side by side, and with AMD's driver on Linux the
  pipeline cache now finds them again at the next start.
- Fewer stutters: pedestrians', enemies' and crowd figures' textures and
  models come in on the loaders instead of the main thread, the drivable
  cars are read once instead of at every swap, a mod car's normal maps
  are not decoded again, and the combat sounds are prepared once.
- The simulation: the traffic's drivers decide side by side on every
  core, and a getaway driver plans its lines several times faster (it
  cost up to 19 ms a frame on a PS5). The pedestrians, the enemies'
  poses, the paths on foot, the collision lookups, the night's lights
  and the lit windows, the feet on the ground and the strand hair all do
  less work or share it over the cores. Mods' placed interiors no longer
  cost up to 14 % of the main thread in free roam.
- The graphics: the skin's light scattering runs only with a face near
  enough to show it, the city's plain walls lay their depth without a
  shader, and the rain's drops, the TAA, the motion blur, the shadows, the
  reflection probe and the rain on the lens are all cheaper. Fewer of
  the GPU's waits between passes.
- The PS5: the title is built with link-time optimisation for the
  console's own CPU, and its memory comes from eight heaps so the
  threads no longer wait on each other to allocate.

### Mods
- Mods can let the player ride along in their vehicles and let the
  world's time pass at once (a taxi, a bus, a bed to sleep in), keep a
  panel behind the others, set how much litter a tyre kicks up, and hear
  when free roam starts.
- London ground 0.9.0: thin autumn leaves on the road are kicked up far
  less.
- Tuning garage 0.2.2: a click beside an item no longer locks the
  garage, and its car list offers only cars you can drive.
- Strand hair: Yasmin long 1.0.1: her hair stays on her shoulders and
  rises from the crown.
- Update London ground, Tuning garage and Strand hair: Yasmin long from
  the mods page.
- New on the mods page: Faster cars (every car with 1.5 times the power
  and 1.15 times the top speed, traffic and police included), Safe house
  (Mark's flat in free roam: a crate that keeps your guns and a bed that
  sleeps the clock forward and heals; needs Day cycle) and Open interiors
  1.1.0 (Mark's flat to walk in).

## 0.2.0

### New
- The PS5. A jailbroken PS5 with native homebrew (etaHEN) runs the
  remaster as the title "Second Coat: London" (PPSA99020): install it
  under `/data/homebrew/` or through ProsperoStore and copy your disc image
  to `/data/secondcoatlondon/game.iso` over FTP. A launcher in the style
  of the console's home screen checks the disc, moves the PCSX2 HD pack
  into place, prepares the textures, and turns mods on and off, updates
  and installs them from the mods page. The first start is set for 40 to
  50 fps (FSR 3.1 Performance, REMASTER MEDIUM effects with the ray
  tracing kept), with PlayStation prompts. The DualSense's haptics carry
  the rumble, its adaptive triggers follow the gun in your hand and the
  car's pedals, the police radio plays from its speaker and the light bar
  flashes in a pursuit. The touch pad's left half opens the cheats, its
  right half multiplayer. Generated materials, London ground, the
  MakeHuman characters, strand hair, the cheats and multiplayer ship with
  it.
- The cut-scenes' particles: cigar and cigarette smoke and the breath
  they exhale, a lighter's spark and flame, the steam off a coffee, spat
  blood and the cars' smoke, as the original plays them.
- REMASTER MEDIUM effects: the remaster's effects with cheaper settings
  for the costly ones (reflections, light shadows, indirect light and
  clouds), between ORIGINAL and REMASTER HIGH. The graphics benchmark now
  tunes the effects too, and steps them down before the resolution. It
  aims at a frame rate you choose (30 to 165 fps, Options > Display >
  Benchmark target), times the CPU beside the GPU and says when the CPU
  sets the frame rate.
- Playing in VR no longer needs a setting edited by hand: the Linux and
  Windows packages carry `getaway-vr`, which starts the game in the
  headset.

### Changed
- Strand hair looks more real: the hair shadows itself and the skin and
  clothes under it, catches the lamps' and the sky's highlights, and
  clumps and hangs heavier in the rain. It no longer flickers, shows
  triangles or covers the ears, covers the whole head, and is lit as the
  skin beside it (Susie's blonde no longer goes grey at night). Long hair
  lies over the shoulders and down the back, slides off them and falls
  with gravity, and trails the head's moves. The hair no longer bounces
  at an uneven frame rate or lags a walking figure at a low one, and
  under FSR 3.1 it is no longer speckled. A Strand hair quality setting
  (LOW, MEDIUM, HIGH) sets how much of it you get.
- Local lights and the indirect light are cheaper, with the same picture.
- Fewer stutters at speed: London ground's cover and facades are placed
  near the camera first, and the rain's puddles move with you more
  cheaply.

### Fixed
- Wet ground with screen reflections off no longer mirrors the bright
  sky under facades and roofs, where the puddles read as snow.
- The game no longer stops with a fatal error when a multiplayer server's
  world opens again.
- Starts on more graphics cards: Intel's UHD 620 on Windows, and the
  Adreno 650 and 740 phones (the 740 without the fire's volumes). Android
  phones trace rays only when an option asks for it.
- A car no longer shows itself in its own ray-traced reflections: in
  the opening cut-scene the gang's car mirrored its beige cabin on its
  bonnet and roof.
- One failing pedestrian figure no longer leaves every figure after it
  missing.

### Mods
- Mods can give strand hair flyaways, baby hairs at the hairline and
  coiled locks (dreadlocks, braids).
- London ground 0.8.0: the autumn leaves keep off the road's lanes, lie
  in drifts drawn out along the wind, and turn from golden to russet in
  the distance.
- Strand hair 1.0.1: Susie's hair is fuller.
- Update London ground and Strand hair from the mods page.
- New on the mods page: Strand hair: Yasmin long, with Yasmin's hair let
  down from her bun to the middle of her back, in the cut-scenes and in
  the game. It loads after Strand hair.

## 0.1.10

### Fixed
- In Mark's chapter after the boiler-suit escape, the van is waiting
  where the mission sends him again: it was placed far away before he got
  there and was gone by the time he arrived. Continuing the story with
  the Tuning garage mod also no longer swaps that van for your tuned car.
- In the next mission, McCormack walks his route upstairs again instead
  of standing in the corridor until Mark set off the triggers downstairs.
- No more strips of snow on the floors indoors along the walls in a
  winter fall.
- A mod's panel without a set width no longer wraps its text one letter
  a line: the Day cycle mod's clock went narrow at 11:50 and stayed so.

### Changed
- Fewer stutters while driving: the leaves and debris on the streets and
  the puddles in the rain do their work off the main thread.

### Mods
- Update Tuning garage to 0.2.1 from the mods page.

## 0.1.9

### New
- Gamepad rumble. The PS2's vibration is ported: crashes, kerbs,
  misfires, fire, being hit, blasts, shots and a mission's end. A Rumble
  setting (Options > Controls) picks the original's patterns, or Tuned
  (the default): as strong as what happened and silent in the menus, with
  a strength slider.
- Button prompts for the pad you hold: Xbox, PlayStation, Steam Deck or
  Switch. The Controls tab shows the pad's buttons, there is a Button
  prompts setting, and Options > Controls > Controller layout shows the
  whole pad.
- In a police car, an ambulance or a fire engine, a tap of the horn turns
  the roof lights and siren on and off; held, it is still the horn. With
  the siren on, the police lose interest as they do in a pursuit. The
  recovery truck only has its lights.
- As in the original, the holster key throws a big gun away: it lands
  behind you with the rounds in its magazine and can be picked up again
  after a moment, but the spare ammunition is gone. The pistol stays
  drawn. Not while you aim, fire, reload, pick something up or hold a
  hostage.

### Changed
- Healing against a wall ends by itself at full health: you stand up off
  the wall and do not lean again until you are hurt.
- The game starts faster: the renderer's shaders are built side by side.

### Fixed
- The game no longer starts below the street when a mod has built
  something under the start point.

### Mods
- Mods can place their own models in the world: buildings, interiors,
  stairs and moving platforms that carry you along, with their own
  collision and openings cut into the city's ground. Online the server
  places them for everyone. Placements are written in `world/<name>.ron`
  or from a script, and the placement editor (F9, F10 saves) places them
  in the game.
- Mods can play their own sounds and music (Ogg, MP3, FLAC, WAV), at a
  fixed point or on the car, the player or a character, in 3D.
- The Car radio mod: your own music as radio stations in the car, tuned
  with the mouse wheel or the d-pad on a station wheel. Out of the car it
  sounds muffled behind the doors.
- London ground 0.7.0: the autumn leaves lie as a real layer on the
  paving, and wheels and footsteps kick them up; a car's wake carries
  them along. Falling leaves take their shapes.
- Mod shortcuts can use the game's own actions.
- Update Multiplayer to 1.2.3 and Cheats to 1.0.2 from the mods page.

### Multiplayer
- The protocol has changed: 0.1.9 and 0.1.8 cannot play together.

## 0.1.8

### New
- Volumetric clouds under the High lighting: a deck of real cumulus that
  drifts with the sky's own cloud layers, gathers a minute before rain and
  clears over the two minutes after it. A Clouds setting picks them, a
  faster version of them or the flat layers.
- A full moon in the High night sky, behind the clouds.
- Rain, much wetter:
  - Puddles form where a street holds water: in the gutters at the foot of
    the kerbs, in dips, between the cobbles before over their tops. They
    have a depth and a murky bottom, fill in a minute and a half and take
    ten minutes to dry, after the rest of the street.
  - Wet streets read as a sheen with highlights and glints, the grit of
    the asphalt catching the light, and dry in patches: the sunlit side
    and the crown first, gutters and shade last.
  - Drops beat on the pools and the soaked street; wet materials darken
    as they really do; facades facing the rain soak and streak.
  - Water drips from awnings, balconies, eaves and cars; a heavy downpour
    hangs a mist of splashes over the street and draws the fog in.
  - Wet cars bead up and pick up the road's grime on their lower body.
- Snow keeps the traffic's ruts far down the street, not just near you.
- The hedges behind London's railings are real bushes, and keep the view
  closed in every season.
- Cars knock down police officers and mission characters on foot as they
  do pedestrians: they get up again, or die from a hard enough hit.
- The mouse pointer hides while you play with a gamepad.
- The Mods tab shows each mod's version.

### Changed
- The High graphics preset grows its trees with lighter hedges (Generated
  fast), for frame rate.
- Characters and cars collide with the rooms and stairwells they walk and
  drive through as the original does, room by room.

### Fixed
- The brothel mission (Frank):
  - The street's facade no longer stands across the corridors and the hall.
  - The back stair no longer stops you at its foot.
  - On the ledges over the collapsed floor, turning the camera no longer
    pulls you out of cover and fails the mission.
  - The police no longer shoot the disarmed Jake: they arrest him, and the
    mission completes.
  - People in the street by the doorway are no longer lit by the light
    inside.
- The van chase to Snow Hill no longer fails ("YOU LOST THE VAN!") while
  the van is still in sight, before you have rammed it.
- The skips with planks are ramps again, as in the original: cars drive up
  them and jump off.
- Bodies slide off cars and can be driven over, instead of being pushed
  along on the bonnet.
- Cut-scenes: the inside of the van no longer crushes to black, and a
  half-lit face no longer burns white.
- Faces near a car at night no longer shine like metal, and a street full
  of headlamps is no longer too dark.
- The river's reflections lose their blocky dark outlines, and the
  bridge's piers stop flickering in them.
- The loading screen's texture count no longer disappears while textures
  are still being converted.
- A game that cannot start FSR 3.1 uses TAA instead of quitting.
- A possible crash when a multiplayer game reopens the world.

### Performance
- Fewer stutters while playing: car models and paints load and upload in
  the background and are shared between traffic and damage, a dent's new
  body is built in parallel, blood on a car is cheaper, and the pause
  menu opens at once.
- The mods' shaders are compiled behind the loading screen and kept on
  disk.
- Dry streets under the High lighting draw with lighter shaders.
- Two settings trade a little of the picture for speed: Clouds
  "Volumetric fast" and Trees "Generated fast".

### Multiplayer
- A server can play its own mods: when you join a server with another
  world (a car pack, say), the game offers to download it and opens the
  server's world. It asks once per server, and again when its mods change.
- Car tuning, decals and neon, stunt tracks and the sky race work online,
  through the server's mods.
- The official server runs the character creator, the tuning garage and
  the sky race: on your first join you make your character, and the
  server keeps your look and your car under your name. Nothing to
  install: the server hands you what it needs, and a mod you already have
  at the server's version is used as it is.
- A carjacked driver gets out for everyone, not just for you.
- The player name starts empty and must be filled in before you join or
  host.
- It needs Multiplayer 1.2.2 from the mods page.

### Mods
- Mod API 0.67 to 0.77: a server's mods offered to its players; paint and
  tuning of the player's own car; decals and lights on cars and models; a
  waypoint and a route by road; boost pads and stunt tracks a car drives
  loops on; traffic lights as a mod's models; and one settings window for
  every mod (F5).
- New on the mods page:
  - Tuning garage: at the wheel of your own car, stopped, press U to drive
    into a workshop and change its model, paint, tuning, decals and neon.
    In a car taken from the street, U makes it your car.
  - Sky race: ten stunt courses in the sky, with jumps, loops and wall
    rides. Press O anywhere outside a mission.
  - London map view: M opens a map of the whole city to search, set a
    waypoint, or jump onto a street.
  - Car pack and Car pack 2002: modern cars, or only those on the road in
    2002, in place of the game's and in traffic.
- Minimap 1.2 draws the route to your destination; the minimap's, the day
  cycle's and the seasons' settings moved to the F5 window (F11 is gone).
- The character creator is redone: tabs, undo and redo, random looks, and
  looks saved by name.

## 0.1.7

### New
- The pause menu's MISSION BRIEFING, as in the original: during a story
  mission it shows the current objective in the game's language, lets you
  page back through the chapter's earlier ones (COMPLETE / ACTIVE) and
  plays the spoken briefing.
- A failed mission says why under "Mission failed", as the original does:
  "YOU RAN OUT OF TIME!", "YOU LOST THE VAN!", "YASMIN WAS KILLED!".
- A memory meter on every options tab, in both menus: the video memory in
  use now, an estimate for the page's settings, what the selected setting
  costs, and on the Mods tab what each mod takes. A new Texture memory
  setting (Auto, or 1 to 12 GB) under Texture quality caps what the
  textures may use.
- A Frame rate cap (Off, Below refresh for VRR screens, or 30 to 144 fps)
  and Low latency (on by default), which starts each frame as late as it
  can so your input is fresher.
- Vehicle damage has two new steps below Original: Low and Medium, the
  original's rules at a quarter and at half strength.

### Changed
- Smoother motion: with v-sync on, the game no longer drops to a fraction
  of your screen's rate, the game's clock follows the display's own
  timing, and ragdolls, knocked objects and the driving camera move
  smoothly at any frame rate.
- What the game would build the first time it is seen is built behind the
  loading screen, and kept on disk for the next start: fewer stutters the
  first time a car, an effect or a street comes into view.
- Pedestrians on Tuned traffic (the default) walk somewhere: they follow
  the pavements to a destination, cross at junctions and lights rather
  than in the middle of a street, and keep to their side of the road.
  They react in proportion: they step aside only for a car that is
  actually heading at them, complain at one that nudges them, flee from
  an attack they see close by, and raise their hands only at a gun aimed
  at them. The Original setting keeps the PS2's behaviour.

### Fixed
- Retrying a failed mission starts it afresh, as the original does. Before,
  the last attempt carried over:
  - In chapter 7's van chase the van came back still smoking and failed
    every retry at once.
  - On mission 1's retry the police and the gangs were hostile again, and
    traffic stayed five times thinner than it should, in later missions
    too.
  - Mission 2's warehouse kept the last attempt's broken props, and its
    retry could undo what mission 1 had done.
  - The street sounds and the engine of your car stayed silent.
  - Bodies, skid marks, bullet marks and a burnt-out van stayed lying
    around, and the player could walk back to the car he had been getting
    into.
- Passengers (your companion, pursuers' crews) poked through the car's
  roof when it bounced over a kerb.
- Reflections on car paint and glass shimmered around thin things such as
  fire escapes.
- In a cut-scene, a speaker seen in profile at the edge of the frame lost
  the focus.
- The Effects tab's titles in the options sat under the top bar.
- Opening or redrawing the pause menu could freeze a frame for 90 ms on
  wide screens.

### Performance
- Fewer stutters while playing: textures, car and pedestrian models,
  lighting and ray tracing data are uploaded a little per frame instead
  of all at once, the sun's shadows refresh one layer per frame, the log
  is written on its own thread, and traffic and pedestrians do their
  checks only against what is near them.

### Multiplayer
- A server browser: public servers are listed, and you join without
  forwarding a port, through your router. Public hosting is off by
  default; the host page warns that players who join see the host's IP
  address. It needs Multiplayer 1.1.0 from the mods page.

### Mods
- Mod API 0.63 to 0.66: scripts can read the player's health, guns, the
  police's heat, the car and the story, and hear events for them; draw a
  HUD of their own (hiding the game's, with their own fonts); build a
  weapon wheel with slow motion; manage an inventory; draw their own
  widgets in their own style; and use other mods as libraries.
- Seasons for the world: mods can set the day of the year for the sun,
  turn and drop the generated trees' leaves, colour the grass and pile
  leaves on the ground. The new Seasons mod on the mods page runs a
  London year in two hours, with rain and winter snow. Driving in snow is
  easier.

## 0.1.6

### Fixed
- Inside buildings the world could vanish around the camera, worse since
  0.1.5: going up the stairs of the Soho restaurant, or aiming a gun on
  them, the restaurant disappeared and only the city's far skyline showed
  over an empty grey plane.

### Android
- Mods go in `Android/data/dev.secondcoat.london/files/mods/` on the
  phone's storage, where a file manager or a PC over USB can put them.

## 0.1.5

### Fixed
- The prison van mission (Mark's chapter 4) could still get stuck: the van
  stood behind the convoy's burning police car and never drove off, and
  the road blocks the mission lifts at the van stayed standing.
- Ramming a car you chase from the side works as in the original: the hit
  counts by how fast you close in across its flank, kicks the car aside,
  breaks its tyres loose for a moment and rocks it. Only your car pins it,
  no longer the traffic waiting at a light.

### Performance
- Less CPU time per frame on busy streets: pedestrians are posed in
  parallel, the police look for you once per officer per frame, dents
  and ragdolls near cars do less work, and the game finds pedestrians,
  enemies and traffic without searching through all of them.

### Android
- The app was renamed, so 0.1.5 installs beside 0.1.4 instead of updating
  it: delete the old app and choose your disc image again.

## 0.1.4

### New
- On a Steam Deck, a phone or any touchscreen: ONLINE and CHEATS buttons at
  the top right open the multiplayer and cheats windows with a tap, and a
  text field brings up the on-screen keyboard (Steam's on a Steam Deck).

### Multiplayer
- Other players' cars and the traffic move smoothly: busy streets update
  every tick, the cars steer and roll their wheels, keep turning through a
  bend between updates and no longer jump when an update catches up.
- A car you ram stays where you pushed it, for everyone.
- The server checks every player's moves: no driving or running faster
  than the game allows, and no passing through walls.
- A hosted game plays the disc's London: world mods are left out while you
  host and come back when the session ends. Joining a server whose world
  differs from yours opens that world and joins again.
- Cancelling a join while it connects goes back to playing offline.
- 0.1.4 cannot play online with 0.1.3.

### Fixed
- Guns are held as in the original: long guns such as the shotgun and the
  AK47 with both hands, and every gun aimed, drawn, holstered, carried in a
  roll, in cover and around a corner with its own arm poses. Enemies too.
- In Charlie's warehouse (mission 2), the stairwell could vanish into the
  sky half way up, with the camera pressed against its wall.
- In story missions only the police report a crime, as in the original:
  in chapter 7 so many police cars and road blocks came after the van
  that the missions could not be finished in time. In free roam passers-by
  still call the police.
- Road blocks go up as in the original: never on the sites only missions
  use, the streets you just drove or while a getaway route runs, and only
  when the traffic has room for their cars.

## 0.1.3

### New
- A Contrast setting beside Brightness (Options > Display > Picture), and a
  Brightness & contrast page that shows both as sliders over a clean picture.
  From the main menu you set them on a live London street, with the traffic
  and pedestrians passing by; from the pause menu, on the paused game.

### Fixed
- With eye adaptation on Full (the default), a strip of sky over a shaded
  street burned white; the street now keeps its shades and the sky its
  colour.
- The prison van mission (Mark's chapter 4) never ended: the van could not
  be rammed to a stop. The same goes for the later convoy mission that works
  the same way.
- Mission cars that stand waiting, such as the convoy before it leaves,
  were empty; their drivers now sit in them until they get out.
- Police cars could drive into Hammond's museum through its doors and down
  its stairs.
- Looking sideways across the park beside the road in Kensington, the
  ground could vanish, leaving the trees standing over the sky.

### Performance
- Indoors, such as in Hammond's museum, the trees outside no longer cost
  GPU time: up to 10 ms a frame less. Outdoors, trees hidden behind
  buildings are cheaper too.

## 0.1.2

### Changed
- Eye adaptation is now Full by default. Under the High lighting, shaded
  streets and the cars in them look the way your eye would see them in the
  street, where before they were nearly black.
- Car glass is now High by default and part of the Effects preset (Effects >
  Cars): car windows break like real glass. The ORIGINAL preset keeps the
  PS2's glass.

### Fixed
- A "device lost" crash on NVIDIA cards the first time a car hit a wall.
- Under the High lighting, shaded streets were far too dark and the cars in
  them looked black under their reflections.
- Under the High lighting, the sides of a car (Mark's car's doors, for
  example) could turn black.

## 0.1.1

### New
- **macOS**: a universal Getaway.app for Apple silicon and Intel, macOS 12 or
  newer. Not tested on a Mac yet, as we have no Mac hardware; if it does not
  start, please report it.
- Resting against a wall, as in the original: hurt and standing still beside
  a wall, you lean on it with one hand and recover faster.
- A log file: the game writes `logs/getaway.log` and keeps the last five
  sessions. Attach it to a bug report.

### Fixed
- A crash in Hammond's museum mission when an enemy changed route mid-fight.
- An occasional "device lost" crash on NVIDIA cards with FSR 3, more likely
  at higher settings.
- A blurry picture on the Steam Deck and other AMD APUs: they now start at
  Medium with FSR 3.1 Quality. Integrated GPUs pick their texture quality by
  the memory they can use.
- Xbox controllers over Bluetooth with a firmware the game did not know lost
  the right stick and the triggers.
- Cut-scene soundtracks and combat grunts follow the speech language instead
  of always being English. With subtitles off, the scenes with foreign-language
  lines still subtitle those lines, as on the PS2.

## 0.1.0

The first test release, for Windows and Linux.
