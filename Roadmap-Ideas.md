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
- [Load button in skirmish lobby](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/42), 
- [Display ingame indicator for reaching the unit limit](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/50), 
- Make castle builder, historical campaigns and play scenario menus accessible in extreme
- Increase size of unit dots on minimap (exists already as rebalancing entry for the old rebalancer)
- Minimap that displays the entire map
- Additional hotkeys for the game (e.g. selecting different building types or other objects for placement, as is common in many other RTS games). 
- Input remapping system \
  (Note: This and the hotkeys can also be implemented very incrementally, extending the systems over time. If it initially only covers a few things, that's fine - it still provides significant added value and can generate feedback that helps guide further improvements.) 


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
  Note: _We_ might be able to utilize stacktrace info, but it creates a better atmosphere when out of 10 people trying with 1.3, 9 get sufficiently informed how to get 1.4 by the UCP GUI and only 1 guy posts „can’t launch game with UCP!“ on discord or github and needs manual half an hour of manual attention from us, including sending us his log file that contains the stacktrace anyway. Currently it feels rather the other way around where 9/10 do talk to us about how UCP doesn’t work for them. Maybe stacktraces can be put into a log file, or displayed/copied via some button in the error popup, but it shouldn't be the first thing the user encounters. 
- Add periodic or manual update checks without requiring the user to manually restarting the GUI. 
- Translations! UCP2 was available in multiple languages, but UCP3 is not (yet). 
- The „UCP2 Legacy“ extension has been named like this because of plans to modularize and cleanup the features in there and put them into different extensions afterwards. However, until that happens (if it happens?), we might want to think about whether the naming for this plugin is ideal, or what we can do to make it more intuitive for people to use this. Maybe some guidance can solve this, though (see below). 
- Make some UCP-settings customizable at SHC runtime, perhaps? 


## User-Generated Content
Generally, we want to encourage and assist people with adding new, high quality content to the UCP store, as well as improving managing and finding the content you are interested in more easily as the store fills more. But if we can, we should also aid people in creating new content in the first place. 
- See [Map Editor Improvements](#map-editor-improvements) for some improvements for creating new maps. 
- Allow custom trails for regular Crusader as well, and make such custom trail definitions available as extensions via UCP store (for SHC and SHC-E respectively). 
- Maybe even add support for custom campaigns? (See [Custom Campaigns](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/51) for more details.)


## General Gameplay Improvements
Improving gameplay, possibly even providing new features, game modes or supporting alternative playing styles is always a plus, if we have good ideas with feasible scope/complexity. 
- Polish, expand and use the rebalancing module (standardized system for many simple small-scale changes / value adjustments)
- New features (like the healers healing units) can provide novelty and help improve overall gameplay. \
  Some example ideas: 
  - Make hunters shoot enemy units (as they already do outside skirmish), 
  - Having building default entrances be aligned based on keep orientation - which would solve issues with siege tents (for AI and human players) as well as unintuitive player eco asymmetries. 
  - Reworking religion / priests beyond a simple rebalancing value change (see [Priest Behaviour Rework](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/48)
- Make it possible to use map settings like trading, building and recruiting restrictions for skirmish maps (trails and custom skirmish), as well as multiplayer as well. 
- Potentially do improvements to the "fluidity" of gameplay, if possible (like pathfinding updates or how often AI can trade per game month, maybe even reducing the lagspikes happening when larger amounts of units are given movement orders). 



## AI Improvements
- Work towards fixing long-standing AI issues (especially related to AI attacks and raids). 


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
- Finish the replay system! 


## Communication and Guidance
- Feedback

> [!NOTE]
> TODO