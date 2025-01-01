> [!NOTE]
> Work in progress! \
> TODO:
> - Add more stuff (none of the sections is fully complete yet, some are plain-empty so far) 
> - Using this list of ideas to make something that remotely resembles a roadmap, or at least some more structure / metadata 
> - Encapsulate a few more things into their own issue threads to link to 


## Potential areas of focus
- [Game UI/UX](#game-uiux)
- [Game Visuals](#game-visuals)
- [UCP Customization and UI/UX](#ucp-customization-and-uiux)
- [User-Generated Content](#user-generated-content)
- [General Gameplay Improvements](#general-gameplay-improvements)
- [AI Improvements](#ai-improvements)
- [Map Editor Improvements](#map-editor-improvements)
- [Multiplayer Improvements](#multiplayer-improvements)
- [Communication and Guidance](#communication-and-guidance)


## Game UI/UX
Consider small UI/UX improvements that provide improved QoL or (easier) access to previously inaccessible features. E.g. additional/improved ingame UI, graphics API replacer improvements, or similar. Besides, especially for input handling / controls, there's some long-desired improvements waiting to be implemented. \
Some examples: 
- [Show load button in skirmish lobby](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/42), 
- [Display ingame indicator for reaching the unit limit](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/50), 
- Make castle builder, historical campaigns and play scenario menus accessible in extreme
- Increase size of unit dots on minimap (exists already as rebalancing entry for the old rebalancer)
- Minimap that displays the entire map
- Fix semi-broken rally points for cathedral monks (ignored by all newly-recruited monks as soon as the first monk arrives there) 
- Fix invisible map descriptions in skirmish / mp lobby screen 
- Additional hotkeys for the game (e.g. selecting different building types or other objects for placement, and/or opening different menus, as is common in many other RTS games). 
- Input remapping system / customizable hotkeys \
  (Note: This and the hotkeys can also be implemented very incrementally, extending the systems over time. If it initially only covers a few things, or is only configurable via some JSON text file, that's perfectly fine - it still provides significant added value and can generate feedback that helps guide further improvements.) 


## Game Visuals
Do not waste time on hugely complex visual changes like generally higher texture resolution / pixel density, higher animation framerate or similar. (The effort to rewrite the game's rendering pipeline and create all-new higher-res textures and animations, while also maintaining stability and compatibility with existing texture packs... is just not really feasible, nor worth it.) \
However, small-scale changes within the existing system's limitations can provide value with reasonable effort. 
- Allow changing texture packs at runtime
- Enable using multiple texture packs simultaneously (one per player), even if only a few things for the beginning, like some buildings and the Lord. 
- Add overlays for more buildings that do not have an overlay in vanilla (e.g. some of the towers, gatehouses) similar to those for the tower1 (watchtower) in vanilla. (Note: Reconquista also kinda requires this.)
- Make the max height for a select few key textures (wall and cliff sides) configurable, because with vanilla they loop for tall walls/cliffs, which looks kinda stupid and heavily limits options for retexturing them nicely. (Working prototype for this exists, iirc) 
- There are 2 "growth stages" for dead trees. Currently, both stages show the same texture, but the sprite sheets for trees actually contain 2 different sprites. 


## UCP Customization and UI/UX
We want to make sure there is no confusion for users in the GUI, and players can effortlessly navigate and use it to customize their game. 
- Improve content search (tagging of extensions, searching by tag and free text search)
- Show dependencies between extensions (reverse dependency search)
- Improve error handling / messages! E.g. _„FATAL Failed to run main.lua (...) [callstack]“_ is NOT understandable to normal users, and does not point them to potential causes or solutions for the issue. Something like _„outdated game version is not supported, please update!“_ or _„your language version of the game seems unusual; the following feature is not supported there: [name of some specific feature / setting]“_ would be a lot more helpful. \
  Note: _We_ might be able to utilize stacktrace info, but it creates a better atmosphere when out of 10 people trying with v1.3, 9 get sufficiently informed how to get v1.4 by the UCP GUI and only 1 guy posts „can’t launch game with UCP!“ on discord or github and needs manual half an hour of manual attention from us, including sending us his log file that contains the stacktrace anyway. Currently it feels rather the other way around where 9/10 do talk to us about how UCP doesn’t work for them. Maybe stacktraces can be put into a log file, or displayed/copied via some button in the error popup, but it shouldn't be the first thing the user encounters. 
- Add periodic or manual update checks without requiring the user to manually restarting the GUI. 
- Translations! UCP2 was available in multiple languages, but UCP3 is not (yet). 
- The „UCP2 Legacy“ extension has been named like this because of plans to modularize and cleanup the features in there and put them into different extensions afterwards. However, until that happens (if it happens?), we might want to think about whether the naming for this plugin is ideal, or what we can do to make it more intuitive for people to use this. Maybe some guidance can solve this, though (see below). 
- Make some UCP-settings customizable at SHC runtime, perhaps? 


## User-Generated Content
Generally, we want to encourage and assist people with adding new, high quality content to the UCP store, as well as improving managing and finding the content you are interested in more easily as the store fills more. But if we can, we should also aid people in creating new content in the first place. 
- See [Map Editor Improvements](#map-editor-improvements) for some improvements for creating new maps. 
- Allow custom trails for regular Crusader as well, and make such custom trail definitions available as extensions via UCP store (for SHC and SHC-E respectively). 
- Maybe even add support for custom campaigns? (See [Custom Campaigns](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/51) for more details.)
- Continue to work with content creators to release some awesome existing community content as UCP store entries. Maps/mission packs, AIs, texture packs (e.g. Monsterfish's adjusted SH1 and SHC texture packs, or also Steinhauer's nordic pack or Salen's "volcanic" pack), etc. 
<details><summary>Example: Salen's pack, quite the change from vanilla visuals :D (**show image**)</summary>

![Salen's Pack Teaser](https://github.com/user-attachments/assets/85df3e40-77c4-4681-b6cc-7168121b8515)

</details>


## General Gameplay Improvements
Improving gameplay, possibly even providing new features, game modes or supporting alternative playing styles is always a plus, if we have good ideas with feasible scope/complexity. 
- Polish, expand and use the rebalancing module (standardized system for many simple small-scale changes / value adjustments)
- Choose building default entrances based on keep orientation (instead of being identical for all players) - which would solve issues with siege tents (for AI and human players) as well as unintuitive player eco asymmetries. 
- New features (like the healers healing units) can provide novelty and help improve overall gameplay. \
  Some example ideas: 
  - Make hunters shoot enemy units (as they already do outside skirmish), 
  - Reworking religion / priests beyond a simple rebalancing value change (see [Priest Behaviour Rework](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/48)
- Make it possible to use map settings like trading, building and recruiting restrictions for skirmish maps (trails and custom skirmish), as well as multiplayer as well. 
- Potentially do improvements to the "fluidity" of gameplay, if possible (like pathfinding updates or how often AI can trade per game month, maybe even reducing the lagspikes happening when larger amounts of units are given movement orders). 
- Finish the replay system! (arguably, this is useful both for multiplayer as well as regular singleplayer, AI battles and game balancing testing or mechanics analysis videos) 
- "Officially" add the "active spectator mode" (both a human player and an AI being present on player 1 slot at the same time) as an option. Currently, it can already be enabled via some tricks/workarounds, but that's always a bit hacky and can potentially "corrupt" maps unintentionally. 
- Make spectator mode configurable in the skirmish lobby (some button for player 1 to toggle between `active spectator (human + AI) | passive spectator (AI only) | off (human only)`
- Fix hunter pathfinding issues (no targetting of deer that is too close to them)
- Fix/improve deer breeding (in vanilla SHC, it is always just a matter of time until they go extinct (unlike for SH1), as their breeding is dysfunctional)
- Adjust aggressive and defensive stance provoking and building targetting ranges to have more relevant use cases; potentially also tweak how they work in general, to improve their usefulness. 
- Make dead units no longer count for taking over (or preventing a takeover) of gatehouses. There's a number of reasons to implement this change: It just doesn't make any sense that a corpse still defends or conquers a structure against (alive) enemy units, and does feel both unintuitive, random/unpredictable (as different unit types have vastly different "death animation" as well as "corpse despawn timer" lengths), and also frustrating. Last but not least, it also happens to make assassins (quite short despawn timer) particularly bad at their original core role in the game - climbing walls and conquering badly-guarded enemy gatehouses (a game mechanic that is already quite underused by most human and AI players). 
- Fix projectile trajectories when aiming at units that are currently slowed down (by swamps, fords, uphill). Currently, all ranged units constantly misfire while targetting slowed-down units, due to ignoring the slowdown and shooting too far ahead of the unit. (Terrain that slows down approaching troops should be a hindrance for assaults, not a nonsensical invincibility cheat code that also works quite inconsistently for different unit types.) 
- Add an option to prevent spawning of „ambience units“ (hovel mothers/children, jesters, drunkards, ghosts, chicken). Especially when playing on non-Extreme, this should save a fair bit in terms of global unit limit usage, which comes very handy in matches with many AIs. At the same time, this would also enable players to not have to deal with those "useless" and semi-randomly wandering units blocking construction spaces in competitive gameplay without requiring more invasive options such as allowing general placement of buildings over own units. 


## AI Improvements
- Work towards fixing long-standing AI issues (especially related to AI attacks and raids). 
- [Implement an actual "Any" target choice](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/52)
- [Improve AttMaxDefault AIC Parameter](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/49)
- Fix AIV unit spots being offset to one side based on the player's keep rotation
- Add an AIC parameter for max siege engines per attack, iterate the list of 8 siege engines in a similar fashion as the lists of farms or def units (i.e. multiple times if the max is set to values larger than 8). 
- Allow monks and tunnelers as sortie units, tunnelers as raid units, and rams as harassment siege engines (or raid units, if that happens to be easier to implement) in AICs. Also allow "None" as sortie unit (which currently leads to the AI malfunctioning). 
- Cancel pitch ditch lighting orders for AI-controlled European archers after one shot. (Vanilla SH1: They shoot once, then stop. Vanilla SHC: They don't shoot at all. Current UCP state: They shoot endlessly if the target pitch ditch tile is obstructed. Desirable behaviour: They shoot once, then stop.) 
- Do not allow AI to order their archers to light pitch ditches from other players with fire arrows. (Currently, they will happily lit allied or even enemy pitch ditches, with often catastrophic consequences such as setting on fire allied castles. Also, human players cannot light enemy pitch ditchs that way (nor see them), so AI shouldn't do it either.) 
- Turn the threshold for "enemy unit power" near a pitch ditch that is required to trigger the AI ordering the pitch ditch to be lit into an AIC variable. Currently, it is a global constant shared by all AIs and by default set to zero, which makes all AIs behave the same in this regard, while also being way too trigger happy most of the time. 
- Make AIs actually use melee unit troop spots in their AIVs properly. Currently, those for swordsmen, pikemen and Arab swordsmen are ignored, and those for slaves sometimes even get filled with ranged units. Ideally, also _add_ the ability to place troop spots for monks and tunnelers to the AIV editor, as those are missing entirely in the vanilla AIV editor UI. 
- Make the behaviour for melee def units (patrolling between available spots / standing in place) an AIC parameter instead of a globally hardcoded constant depending on unit type. (In vanilla, macemen and spearmen patrol; so do horse archars. Assassins and knights don't... and all others just ignore the spots and stack on the keep instead.)
- [Improve and AIC-ify AI panic gold tributes](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/47)
- Allow AI-to-AI resource and help requests: Requests by allied AI players should be treated exactly the same way as requests by allied human players, instead of being skipped. 
- Add AIC parameters for the sortie recruitment probability. In vanilla, sorties are always recruited and prioritized over anything else, which often drains a lot of valuable gold and/or weapons from the AIs for little effect, and also generally heavily limits AI modders' ability to develop differently-behaving AI characters. (As a hacky "workaround" for the complete lack of control over sortie recruitment, many currently use a trick to disable sorties for their AIs entirely by setting Monks as sorties, since those are generally ignored by the AI for whatever reason.) 


## Map Editor Improvements
We want players to be able to create high-quality maps and scenarios with as little avoidable hassle and pain as possible. Many of the community's most experienced mapmakers also regularly use various external tools in recent years, but integrating them with the UCP in some way or another could make them more available, improve their usability and potentially offer new ways to enhance and expand them. 
- Integrate existing map creation projects (mirror tool, upcoming random maps generator by Altaruss, upcoming "image-to-map" tool by gynt, template/utility maps, map testing AIs, etc.) with the UCP as extensions
- There's some CE scripts that extend the map editor's functionality with many little helpful things. However, as the list of those things gets longer and longer, it becomes more difficult to keep a good overview. Also, knowing feasible/usable value ranges for many parameters is not trivial, so some "sanitation of user input" issues can arise when used directly by less "expert" users. 
  - Providing (read-only) info (e.g. number of units, buildings, rocks and vegetation, number of groups and different animal types, etc.), which could probably be displayed ingame as some toggleable info text overlay with relatively little effort. 
  - Making previously inaccessible objects accessible for placement (e.g. all growth stages for trees, SH1 shrubs, SH1 gravel terrain, apple trees, siege tents, some additional building types, signposts for skirmish maps, ...). 
  - Hotkeys and other UX improvements (e.g. providing hotkeys to select and switch between frequently-used objects, submenus and brush sizes, updating the menu even when not currently hovering over it, updating up-to-date random rock rotation preview).
  - Customizing map editor placement tools by changing hardcoded parameters (e.g. spawn counts for animal herds, controlling rock variants, extending min/max height limits for smoothing and other height-change tools, setting (and displaying) plateau tool heights on the fly, customizing wall height values, river depths, etc.). 
  - Customizing map properties (size, player colors, etc.). 
  - Adding and editing events and conditions, including ones that are unavailable in the scenario editor UI or have inadequate limitations for their parameters that limit their configurability in the vanilla editor. 
  - Directly setting game speed to very low or high values for testing purposes. 
  - ...


## Multiplayer Improvements
We want to make multiplayer accessible, enjoyable and configurable so that different people can play to their liking. 
- QoL improvements, e.g. 
  - Improved ingame and/or game-end statistics 
  - Better chat (history) display 
  - Replay system integration 
  - Improved autosave system (cycle between several autosave slots instead of always overwriting the same slot with the very next autosave; or add player names or date/time to autosave; possibly archive old autosaves in a subfolder; allow shorter autosave intervals than 5mins for less loss of progress when loading) 
  - Ability for the host to change game speed in MP at runtime 
  - Additional MP lobby options/UI improvements, etc. 
  - Fix issues with player names and chat messages sometimes turning invisible (seemingly random), both in MP lobbies and ingame
- Multiplayer stability improvements (networking code improvements or parameter customization to avoid issues where possible, e.g. input latency („fake lag“) parameter. Ideally, some parameters could also be adjusted during the game by the host (e.g. via new GUI elements or text-based chat commands), or at least in the multiplayer lobby screen --> ties in with QoL improvements for MP lobby options/UI) 
<details><summary>Example: Settlers United ("the UCP for _Settlers IV_") provides custom options UI in multiplayer lobbies; some of the option can be used/changed during a running game as well. (**show image**)</summary>

![Settlers United Multiplayer Lobby Options](https://github.com/user-attachments/assets/66541431-c6d5-49e9-b564-6937e65e9535)

</details>
- Integrate and polish Showdown's steamworks connection system (RedirectPlay) for MP (small drawback: Steam-exclusivity) to make it more accessible to find a lobby directly ingame
  - Ensure stable functionality: Host migration, preventing late-joining (joining running matches), leaving/joining players in-between matches, private/friends-only lobby options functionality. 
  - Improve UX: Improve lobby creation / pw enter UI, consider adding more info to the lobby search UI (e.g. indicator for running games, player count in lobby, settings/gamemode used by lobby)
- Enable dynamic alliances in MP (in SH1, this setting actually exists as a MP lobby option!)
- Potentially we can make it work to have ranked games, and a ranking system with some ranking tables to be viewed over the UCP website? (see "Settlers United" for a _Settlers IV_ community modding project, similar to the UCP, that did just that!) 
- SH1 had a "king of the hill" multiplayer gamemode. Maybe there's disabled remnants of this still in SHC that could be used to enable this for SHC multiplayer as well? 
- Also, more generally speaking, if possible, some additional gamemodes could be quite interesting. E.g. 
  - "2 Player Co-op": 2 (human) players sharing the same "logical" player slot so they can share and control the same eco, units, etc. (a bit like the so-called "active spectator mode" in singleplayer that allows sharing the same player slot with an AI, something that is possible and used already)
  - "Multiplayer scenarios": Maps with scripted events, invasions (and possibly also AI opponents) that can be played by multiple players. 
  - Perhaps allow starting any singleplayer map in MP via "2 Player Co-op" (i.e. multiple humans interacting all with logical player 1) --> Instantly we get a cooperative "freebuild", cooperative campaigns, cooperative scenarios
- Make MP-relevant info more available in the UCP3 GUI regarding what to do consider / how to play MP with the UCP, promoting relevant discords, setups, helpful info, etc. Maybe even displaying currently open MP game lobbies? 


## Communication and Guidance
We want to make the UCP, its features and general functionality, as well as cool user-generated content more well-known and accessible. The UCP already provides a ton of stuff (and a lot of it is by now even taken for granted / as a baseline for our community), but besides some videos of a few people using the UCP behind the scenes in some way (e.g. for AI battles), there's still rather little presence of it online, and for some aspects of the UCP, many people struggle to find adequate information. 
- Include more info stuff in the GUI directly, or embed/link to resources like explanation or showcase videos on YouTube about individual aspects. The last couple releases of UCP2 featured some images and GIFs to illustrate and showcase new features on the GitHub release pages. Something like this in the UCP3 GUI could help visualize how things work. 
- Generally, create more structured and modular videos, rather than trying to make a single 30min video "UCP tutorial for all the things" that many people have no time to watch, or may simply find to be outdated and ambiguous or obsolete soon after. 
- Also, a good UX-centered "UCP2 to UCP3" video might help people understand which "old and known" aspects of UCP2 correspond to what in UCP3. Not sure whether to best tackle this with a concise video, some info graphics or at least an additional FAQ section on the discord. 
- Add a feedback form / links (to discord's feedback section, to github issue sections) in the UCP GUI. 
- Guide people to the discord (and especially the help/faq resources available there) as well as the UCP website more prominently from the UCP GUI. (Currently you need to find the small banner inside the "credits" modal, and get no context what to expect on the discord; and the website is linked nowhere at all, iirc.)
- The first hurdle to new users is already finding the correct github repository and finding the correct download on there. For tech-savvy people, this is not an issue, but it happens often enough that people don’t find their way and require manual assistance. We can probably improve on this somehow? Can we also make the faq on the discord server more prominent for people who newly join the discord server? 
- Info graphics on certain things can go a long way, combining the static structure and persistence of texts with the visuality of images or tutorial videos. They can be used not only specifically to explain the UCP itself (e.g. "How To Create an Extension", "How To Use a Pack I heard of" or "How Feature XY works / Before-and-After"), but also certain aspects of the game (e.g. "Hotkeys", "Multiplayer caveats and troubleshooting", "Unit stances", or some mapmaking-related topics). \
Things like a proper "Hotkeys" overview... that's info that pro players may know by heart at some point, but it is still a valuable resource to new or casual players, making it more accessible to use these hotkeys by making people more aware of them (both for vanilla and possibly UCP-extended ones in the future). And generally speaking, this sort of thing can make all the difference between a feature getting used vs being ignored for quite many people. (In the year 2024, there's still people who are absolutely amazed after discovering they can simply press F1 in Freebuild mode to access a menu for spawning events and invasions, use number keys to set rally points for unit recruitment, press Ctrl+M to open the trading post menu, etc.) \
<details><summary>Example: Settlers United ("the UCP for _Settlers IV_") uses this approach. You can open an infographic about the game's (SU-extended) Hotkeys in a separate window through the SU-Launcher. (**show image**)</summary>

![Settlers United Hotkeys Infographics](https://github.com/user-attachments/assets/892da70b-0a29-4fd4-8fca-c5c9b7020108)

</details>
- Tutorial / guide texts are currently few and far apart, spread across Github wiki pages, the UCP website and some discord channels. We should try and establish the wiki as a knowledge base where all relevant info can be found, and make sure the github wiki is more easily found by users from elsehwere (UCP GUI, Website, Discord). Writing and/or updating guides as well, ofc (AIC editing in particular!). 
- The UCP GUI itself currently is a bit of a "text monster" (just like this wiki page^^) that is all about reading and reading and reading, with very little to *look at* besides the Reconquista teaser header backdrop image. And with a lack of visualisation and built-in "help resources" in visual or also textual form, a lot of people are currently more confused or scared or overwhelmed than they'd have to be. 



> [!NOTE]
> TODO