> [!NOTE]
> Work in progress!

## Potential areas of focus
- [Game UI/UX](#game_ui_ux)
- [Game Visuals](#game_visuals)
- [UCP Customization and UI/UX](#ucp_customization_and_ui_ux)
- User Generated Content
- General Gameplay
- AI Improvements
- Map Editor Improvements
- Multiplayer Improvements
- Communication/Guidance

## Game UI/UX
Consider small UI/UX improvements that provide improved QoL or access to previously inaccessible features. E.g. additional/improved ingame UI, graphics API replacer improvements, or similar. E.g.: 
- [Load button in skirmish lobby](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/42), 
- [Display ingame indicator for reaching the unit limit](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/issues/50), 
- Make castle builder and play scenario menus accessible in extreme
- Increase size of unit dots on minimap (exists already as rebalancer entry for the old rebalancer)
- Minimap that displays the entire map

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
- 
- Make some UCP-settings customizable at SHC runtime, perhaps? 
TODO

## User-Generated Content

## General Gameplay Improvements

## AI Improvements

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

## Communication/Guidance

> [!NOTE]
> TODO