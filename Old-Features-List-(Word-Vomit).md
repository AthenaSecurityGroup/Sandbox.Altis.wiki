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