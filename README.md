# Niagara Knockouts!

A 2-player TMNT-style side-scrolling beat-'em-up set in Niagara Falls, Canada.

Fight through Clifton Hill, the gorge and the Falls, face Mecha-Rex, then take on the tall Vampire Lord at the end of Clifton Hill Neon Nights. Watch the seagulls - they steal your food.

## Play
Open `index.html` in a browser. Landscape recommended. Solo, local 2-player, or online co-op with a 6-letter room code.

Controls: P1 WASD or Arrows + F hit, G jump, R block, T special. P2 local Arrows + . hit, / jump, Shift block, , special. Xbox controllers: two pads for two players, Pad1 = P1, Pad2 = P2, independent movement/buttons/rumble. Stick/D-pad move, X hit, A jump, B block, Y special, Start pause. Rumble ON/OFF in pause settings.

## Credits
- Created by Axe & Merv
- Art by Luna
- Code / Music / Mayhem by Cyber Fuzz
- AI Advanced Robotics

## Status
v41, actively developed. Built with AI assistance, directed, tested and shipped by Axe.

Free to play. All rights reserved by the creators.

## Changelog
### v40
- Alpha/shadow cleanup, all characters checked: baked ground shadows removed from every sprite (fortune, vampire, Vampire Lord/King, punk, Mecha-Rex, Falls Warlord, biker) - the game draws its own shadow, no double shadow
- White fringe/holes/specks removed: white under fortune dress, around bruiser shoes, under KO hoodie body, under vampire shoes, under arms/between legs; neighbour fragments and grey shadow remnants gone; legit whites kept (tank top, seagull, shoe soles, glowballs, sparks, smoke, water)
- Mecha-Rex breath beam tapered to a point, no longer cut off at the frame edge
- 200 images cleaned, same dimensions, never stretched; build 19.5MB
### v39
- Repo build compressed to 19.5MB for GitHub upload (PNG/JPEG art recompressed to WebP, same dimensions, no stretch); white wedge/fringe alpha cleanup on new sprites (under arms/cape/legs), legit white clothing and seagull preserved
- Boss walking backwards fixed: Vampire Lord/King art faces left, flip rule corrected per sheet; punk/Rex/Warlord face right
- Way more sprites: punk 34 frames (walk/punch/kick/hurt/block/down/getup), Vampire Lord 52, crown King 32 (phase 2 transform, phase 3 enrage), Mecha-Rex 16, Falls Warlord 16, all walk/attack/hurt/KO facing correct
- Distinct walk cycles per character: stride speed, bob, lean, arm swing and sway differ for heroes, thugs, vampire, fortune and bosses
- Hearts: max 5 total, heart pickup +3 to +5 hearts capped at 5, heart drops much rarer (3%, rotation every 30 kills)
### v38
- Missing legs fixed: fortune teller and vampire frames recut full-body (walk/attack/hurt/KO legs visible), Vampire Lord cape is now an effect behind his full body
- New baddies only reduced 15% (hoodie/biker/casino/punk/bruiser/vampire/fortune/seagull/Vampire Lord); heroes and original characters unchanged; Lord still tall at 1.36x hero
### v37
- Vampire Lord boss at the end of Level 5 Clifton Hill Neon Nights: tall (about 1.36x hero height), boss intro and named health bar, blink dash behind you, cape sweep, glowballs, bat swarm, phase summons, KO wins the game
- Seagull food thief: any food/health pickup (hamburger, heart, funnel cake, cotton candy) can trigger a gull swoop - it steals the food and flies away; swat it to make it drop the food, roll to dodge the head hit
- Sprite animation frames for thugs, vampire, fortune teller and seagull (fly/dive/steal/carry), cut clean, never stretched
### v36
- Seagull size fix: sprite scaled to about 1/3 (104px to 36px, wingspan about hero torso width), swoop retargeted to head height, hitboxes shrunk to match visual, roll/jump-swat still work
### v35
- Level 5 Clifton Hill Neon Nights: flat walkable neon background, flickering signs, Ferris wheel chase lights
- New baddies: hoodie/biker/casino/punk/bruiser thugs, vampire blink-dash, fortune teller glowballs, realistic seagull that swoops at your head then flies off (roll to dodge, jump to swat)
- Funny weapons: cotton candy (sticky), glow sticks, funnel cake, snow globe (thrown), prize mallet, rubber chicken (squeaks); hamburger heal
- Baby stroller rescue: push it through the level and protect it for +2000 and a team heal
- Sprite animation pass: hero walk bob/attack lunge/motion ghost, enemy bob/lean/lunge/recoil, no stretched art
### v34
- Xbox rumble + hit feedback: hit taken, block, shield, KO, boss hit/KO and pickup buzz, scaled intensity, safe no-op if unsupported
- Two controllers for two players: first connected pad is Pad1/P1, second is Pad2/P2, independent input and rumble per pad, Pad1/Pad2 connected indicator on title/pause
- Pause XBOX RUMBLE ON/OFF toggle, saved; KO hit-stop freeze 60ms, boss KO 70ms
### v33
- Combo + score system: hits build a per-player combo counter with a 2.5s decay timer bar in the HUD, taking a hit breaks your combo
- Milestone popups and bonuses at 10 / 25 / 50 hits (+250 / +750 / +2000)
- Score for hits, KOs (combo bonus on top), bosses and pickups (+100, overflow heart/shield worth more)
- Win and game-over screens show total score, best combo and rank S/A/B/C; title shows best score and best combo, saved per save slot
### v32
- Arrow keys fixed: they move P1 in solo and online co-op (before, arrows were P2-only, so they did nothing in solo). In local 2P arrows stay with P2. Title screen: Left/Right pick fighter, Up/Down cycle buttons, Enter confirms
- Xbox controller support: left stick or D-pad move, X hit, A jump, B block, Y special, LB block, RB special, Start pause. Pad 1 is P1, pad 2 is P2 in local 2P. Connected indicator shows on screen
### v31
Improvement pass borrowed from AXE & SPICE, plus its studio sounds and extra Gamers Score music.
- Shield pickup: carry one, SPECIAL activates a bubble that blocks all damage for 6s or 3 hits
- Every 20 KOs drops a heart/shield rotation drop; bosses drop both
- Weapons have uses left, shown in HUD; used-up and swapped weapons tumble away
- Pickups expire after 14s and blink for the last 3s
- Hit sparks with performance caps, screen shake on heavy hits, specials and boss deaths
- Held weapon follows the hand by pose
- 16 studio SFX: melee, swing, KO boom, hurt, pickup, weapon up, shield up, revive, special cyclone, Mecha-Rex stomp and more
- New Gamers Score loops: title intro, pause, credits, and Mecha-Rex boss theme

## v41
Axe/Merv exact-source sprites, punch/roundhouse/uppercut/down-punch combos, alpha/shadow cleanup.
