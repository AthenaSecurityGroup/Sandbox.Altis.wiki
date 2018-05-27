AI Military Systems:
Strategic:
Occupy
Fortify
Supply
Tactical:



Technical:
Attack
Hold
Defend
Secure
Fortify
Garrison
Fire support
Air support
Recon
Security
Break contact
React to casualty
React to ordnance
Capture
Surrender
Maneuver
Area denial (tactical, close, and nuisance mines.)

Necessary Tactical Actions:
Survey (Recon)
Attack (Occupy/Seize)
Secure (Defend/Garrison/Fortify/Survey)



Policing System:
- Investigative Cases:
-- Extortion
-- Murder
-- Theft
-- Vandalism

- Action Cases:
-- Active Shooter
-- Hostage Situation

Player Location Persistence
    Untrained players spawn at the associate training center.
    Upon completion of training, players are transported to the theater MOB.
    When players login, they are placed at the last base at which they logged off.
    If the base at which a player was stationed has been moved or deleted, that player will spawn at the MOB.
    If players are disconnected with gear in their inventory, then their bodies are not cleaned up and if they reconnect within thirty minutes, then they spawn on their old location and have their gear returned to them from the old body, before the old body is cleaned up.
Gear Storage
    Persistent gear, easy storage and equipping.

Dynamic Groups

Full Spectrum AI:
- Attack
- Hold
- Defend
- Fortify (Rural/suburban)
- Garrison (Urban fortification)
- Fire support.
- Air support.
- Reinforcement.
- Recon
- Security
- Break Contact
- Combat Medics
- Engineers
- Capture
- Surrender
- Platoon and company maneuver.
- Utilize tactical, close, and nuisance mines.
Civilian System:
- Interactive traffic and pedestrians.
- Hostile to friendly populace, based on local reputation.

Upgradable Bases
Enhanced Mine Warfare:
- Minefields will be systematically placed between AI and player positions.
- AI artillery will randomly place scatter mines from close to their own positions to deep in ASG territory.
- AI will appropriately react to mines.

Enhanced Artillery:
- AI may detect artillery location after it fires, and target with their own artillery.
- Certain player vehicles may detect AI artillery and give data for counter fire.

Enhanced Mine Warfare:
- Minefields will be systematically placed between AI and player positions.
- AI artillery will randomly place scatter mines from close to their own positions to deep in ASG territory.
- AI will appropriately react to mines.

Urban Fortification:
- AI or Players.
- Fortified versions of abandoned civilian buildings.

Enhanced Movement:
- Keydown based scripts for jumping and climbing as appropriate.
- Notable Animations:

Expand Engineer and Engineer Vehicle Roles:
- Engineering vehicles may be used to clear forests, minefields, other terrain for bases, LZs, etc?

Personnel Jackets:
- Players may view their lifetime stats in game.
- Players of x rank may edit certain stats of subordinate players.
- Personnel Jackets are reset if player character dies.

Signal System:
- Custom radio channels
- Limit range for radio and drone.
- Boost signal range with bases and special vehicles.
- Creative use of remote laser designators?
- Remote vehicle hacking?
- Data Link System?
- Allow interception of enemy signals.
-- AI radio chatter will be in most appropriate language. Chatter will include random lines of dialogue with occasional reports of locations, planned movements, halts, recon, etc. Expand or contract as practical.

Civilian Interaction and Speech
- Add interaction action.
- Action removed on use?
- Spawn a separate thread?
- 15 minute cool down on use.
- Remote callback query for location's reputation.
- Return and execute based on local rep.
- Low area rep returns uncooperative speech.
- Medium rep gives low to medium chance for vague details, cardinal direction only.
- High rep gives high chance for specific details, cardinal direction, rough estimate of numbers, special details, special weapons, vehicles.

- Test animating civilian agence in houses.
- Run combat behavior tests for civilian agents.
- Test civilian agent FSM modifications.

Persistence Location Tracking:
- Track on player locally.
- If logged out for less than thirty minutes, log back in on body position with old gear, delete old body.
- If logged out within one hundred meters of base, treat as if logged out at base.
- If player dead or incapacitated when logging out, reset and call from logistics chopper.
- Implement ARAC module?

Fighting Positions with action hold.
- Two deep for hill placement.
- Immersive location marking and deployment.
- Add hold action to the center of marker to begin building.
-- Must face marker to continue deploying.
-- Must keep spacebar held.
-- Animate only when spacebar held.
--- Try to find better animations for building.
- Sandbags build layer by layer.
- Stops building when spacebar is released.
- If cancelled early, retains an action to finish the position.
- Positions built within x meters of bases are persistent.
--- Deploy the composition under terrain level by x.
Fore each item in the composition get the surface normal at terrain levels.
Begin to raise sandbags in chunks, stopping as appropriate.
Add a second level below the first to help with shoring, if necessary.


64-bit Server exe.
64-bit HC exe.
Server profile.
Server config file.
HC1 profile. (Military).
HC1 Config file.
HC2 profile. (Militia).
HC2 Config file.
HC3 profile. (Civilians/traffic).
HC3 Config file.

Server Initialization:
- Get player UID.
- Match UID to database.
- Assign rank from database or create new database entry.
- Default rank 0, admin rank 99.

Player database
- Ensure rank and symbol tie in.
- Ensure base deployment and location tie-in.

Advanced Medical Script, in which players may be stabilized by a medic in order to stop bleeding, but must be physically inside of a medical facility to be revived. Requires larger player base.

Fortifications take inventory space in backpacks or vehicles.

Player portable crew served weapon ammunition as an inventory item.

Improve off duty AI behavior.

Improve LTV and rep updater.

Location data scraper.
Location reputation.

Persistent player territory
Player faction reputation
	Local Reputation and Global Reputation
	Local Reputation is for each individual Location and will be on a scale from -100 to +100.
	Global Reputation is for military targets. Will also be on a -100 to +100 scale.
	Local Reputation is modified by Global Reputation.
Player faction bank
Based on previously working implementation.
Base inventory storage, vehicles, vehicle inventories.
Players of sufficient rank may order supplies delivered via AI Hurons to the main operating base.
Players of sufficient may sell captured weapons and vehicles via the logistics huron.
Player disconnect cleanup.
Based on previously working implementation.
Rank restricted slots.
Based on previously working implementation.
Trainee platoon for people holding no rank.
Trainees cannot leave the trainee area.
In-game promotions.
	Can be in the Communication Menu, or could be moved to a Control Panel-like interface.
Player built fortifications:
Hasty fighting position
Deliberate fighting position (team leader)
Rec Hides (squad leader)
Patrol Bases (Platoon leader/Platoon sergeant)
Combat Outposts/Field Command Posts (Company Commander/Company Executive Officer/Company Master Sergeant/Company Operations Sergeant)
Forward Operating Base (Battalion CO/Battalion XO/Battalion FSG)
Main Operating Base/Tactical Operations Center (Regimental CO/Regimental XO/ Battalion SGM/Brigade CO/Brigade XO/Brigade CSM).
Based on previously working implementation.
Player bases serve as both “safe zones” and as targets for enemy attacks. The safe zone keeps enemies from ever spawning within two thousand meters of the base, but whenever enemies attack, they will attack bases that are occupied by players. Whenever eight or more players are within one hundred meters of a player base, there is a dice roll. There is a twenty percent chance of an enemy attack occurring. If the attack is triggered, there begins a three hundred second countdown. After the countdown, players are counted. If there are eight to sixteen players in the base, then the enemy will attack with one platoon. If there are seventeen to twenty four players in the base, then the enemy will attack with two platoons. If there are twenty five or more players in the base, then the enemy will attack with three platoons.
This system may have to be revisited and redesigned due to changing factors in the core sandbox design, and with how the AAW system will work, but this remains to be seen.
Enemy AI break contact when casualties are sustained.
Implemented by the AI Break Contact scripting - 2016-09-28.
AI Officer
Use to be determined. This roll may be filled sufficiently by the ACC, depending how robust the ACC bocomes.
AI Medics
	No problems foreseen.
AI Radio Operator (JTAC)
Helicopter AI is retarded.
Aircraft will have to be heavily scripted.
Jobs system
No problems foreseen.
Reputation system and consequences.
	Integrated into AAW module.
Login multiplier based on reputation.
No problems foreseen.
AI spawn based on player position and grid system.
A combination of the AAW, AES, and ASC systems will fulfill this goal.
Sectors are four digit grids (1KM square), but scanning of sectors should be 2.2km from group leaders.
Enemies, civilians, militia, etc., delete if they are more than 2.4km from nearest human player.
Investigating integrating a cache system. It is unlikely that it will be a custom implementation. I have seen community-made caching systems that look promising.
Specific enemy AI compositions, based on faction.
Occupied towns and buildings with pedestrians, vehicles, and traffic.
Due to framerate considerations this will be VERY sparse; a couple of vehicles, a small handful of civilians per Location type, with more\less depending on the Location size (for example Kavala vs Niri). Antistasi Altis is a prime example of too many civilians and traffic affecting framerates in a bad way.
Civilian faction police.
No problems foreseen.
Login money (each unique ID that logs in per 24 hours grants the company $100 USD).
No problems foreseen.
Reputation will turn militia hostile, friendly, or neutral.
No problems foreseen.
Players on login will spawn at the base that their nearest parent element has deployed. If a player’s platoon has a deployed patrol base, that’s where the player will spawn, if not, then they will spawn at their company’s combat outpost, if not, then at their battalion’s forward operating base, if not, then at their regiment or brigade’s main operating base or tactical operations center. 
Based on previously working implementation. May need a slight redesign if the base deployment system is modified for Sandbox v4.
Players have custom ASG uniforms.
Based on previously working implementation.
Players ranks are displayed as custom insignias on their shoulders.
Based on previously working implementation.
Player faction owned offroads are all beige color.
Based on previously working implementation.
Player faction owned Buzzards are all custom skinned (skin to be determined)
TBD.
Medical System
Based on previously working implementation.
Replace medical addActions with new hold-button action.
Drill and ceremony animations.
As a general rule of thumb, as long as the animation is somewhere in the game we should be able to leverage it. If not in the game, not possible to do.
Parade Rest
Chair sitting [?]
Would possibly work best as an addAction on each chair instead of something tied to the player.
Earplugs.
With integrated custom button for enabling\disabling.
Surrenders or Criminals can run.
	eventHandler to prevent immediate death when running and to encourage wounding in legs.
	Unit can topple when hit. Go to wounded animation.
	Prisoner would need to be treated medically within timeframe.
	Will then become docile prisoner.
