# Beach Volleyball Rally Lab

A 3D reconstruction of a single beach volleyball rally, built from one handheld video with GPT-6.3 Astra in Codex.

Live demo: https://ambitstream.github.io/beach-volleyball-rally-lab/

## Why

Disputed calls are common in casual beach volleyball. I wanted to see how far a model can get from one phone video. This is a variation of Blake Harkness's experiment: https://www.harknessai.nz/volleyball

## What I changed compared to the original

- The camera moves. Players and the ball often leave the frame.
- Beach volleyball, 2 vs 2, no uniforms (players are identified by clothing).
- Location and conditions were described in the prompt (Las Palmas de Gran Canaria). The surrounding scenery is generated and approximate.

## What is in the demo

- 3D replay with several camera views, slow motion, and a side-by-side mode with the original video
- Timeline of 12 events, each with a confidence level
- Ball trajectory, speed and height
- CSV export (data/Rally-tracking.csv)

## What is observed and what is estimated

- Observed: 448 frames at 30 fps. The ball was found in 412 of them. Contact times match audio peaks within 0.01 s.
- Estimated: all depth and 3D positions. Player positions are partly interpolated because the camera often leaves them (players visible in 36% to 75% of frames).
- Assumed: net height 2.43 m, court 16 x 8 m, player heights. If the real net is lower, heights and speeds shift.

## Limitations

- The outcome of the rally is derived from the rules, not seen on camera. The referee's decision is not part of the video.
- The last frames, after the ball leaves the view, are extrapolated. Speed values there are not reliable.
- Spin and wind are not modelled.
- One rally is not a benchmark. This is an experiment, not a validated tool.

## Prompt

Analyse this video of my 2-on-2 beach volleyball match using both the video and audio.

I want you to recreate the entire rally as an interactive, animated 3D simulation that I can explore from any camera angle.

First, analyse the footage:
• Identify and track all 4 players throughout the rally.
• Track the ball’s trajectory, speed, height and direction.
• Identify every serve, pass, dig, set, attack, spike, block and ball contact.
• Use the audio to help determine the timing of ball contacts.
• Estimate the ball’s position when it leaves the camera’s view using its previous trajectory, realistic physics and player reactions.
• Determine which team wins the point and explain why.
• Clearly distinguish directly observed events from estimated or reconstructed events.

Then build the 3D recreation.

Use Three.js to create a polished and realistic 2-on-2 beach volleyball simulation. Recreate a regulation beach volleyball court with sand, accurate boundary lines, correct court dimensions and an appropriately sized and positioned net.

The match takes place at Playa de Las Alcaravaneras in Las Palmas de Gran Canaria. Recreate it as a relatively small urban sandy beach, with the sea and the commercial cargo port visible in the background. Include recognisable port elements such as cargo ships, cranes, industrial harbour structures and breakwaters where supported by the footage. Match the lighting, weather, time of day and general atmosphere shown in the video. The location should feel authentic without inventing highly specific details that cannot be observed.

There are exactly 4 players, divided into two teams of two. This is a casual beach volleyball match, not an indoor professional match. The players do not wear volleyball uniforms, jerseys or visible player numbers. They wear ordinary beach or sports clothing suitable for playing on sand, such as shorts, T-shirts, tank tops, sports tops or swimwear, based strictly on what is visible in the footage.

Recreate each player’s approximate appearance using observable characteristics such as:
• Clothing type and colour.
• Approximate height and body build.
• Hair colour and hairstyle.
• Skin tone.
• Any clearly visible accessories or other distinguishing features.

Keep the players visually consistent throughout the simulation. Do not invent team uniforms, jersey numbers, logos or details that are not supported by the video. Distinguish the two teams using the actual clothing colours and appearances visible in the footage. If an appearance detail is unclear, use a neutral approximation and label it as estimated.

Create articulated 3D players with realistic beach volleyball movements, including movement on sand, jumping, landing, diving and reacting to the ball. The volleyball must follow physically realistic trajectories and synchronise with player contacts. Include an optional ball trajectory trail and clearly mark estimated sections of the trajectory.

Include interactive controls for:
• Play and pause.
• Timeline scrubbing.
• Slow-motion playback.
• Playback-speed selection.
• Free camera rotation and zoom.
• Broadcast, overhead, courtside and first-person camera perspectives.
• Following an individual player.
• Switching between the original footage and the 3D recreation.
• Synchronised side-by-side playback of the footage and simulation.

Make the result look like professional sports analysis software. Prioritise accuracy, smooth movement, realistic sand movement and believable ball physics.

The entire user interface must be in English, including all buttons, menus, labels, tooltips, event names, camera options, analysis notes and uncertainty indicators.

Do not invent details or claim exact measurements when the footage does not support them. Clearly label every uncertain value or reconstructed event as an estimate and, where useful, provide a confidence level.

## Credits

Idea and prompts: Blake Harkness. Adaptation and experiment: Ievgenii Kholiavkin.
