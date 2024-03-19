# Welcome to the UnofficialCrusaderPatch3 wiki!
Here you can find all documentation for the modification framework.

## Components
The modification framework contains several components, which are listed here in order of execution at runtime.
Note that the game uses a single thread.

### Hijacking
Once `Stronghold Crusader.exe` or `Stronghold Crusader Extreme.exe` is executed by the user, the main process is fired, and the DLL's that the .exe (the process) requires are loaded into memory and a function named `DLLMain` is executed for each of them. One of the required DLL's is `binkw32.dll`.

The `binkw32.dll` we supply is a special version which modifies the main process to execute our code before continuing with running the game.
Then it loads the original DLL supplied by the game creators, which has been renamed to `binkw32_real.dll`, and makes sure that every call from the main process to this DLL is directly passed on to the real DLL.

The code we inject in the main process is a call to `core::initialize()`, which is in `ucp.dll`

### Initializing the framework
The code in `ucp.dll` is responsible for getting the modification framework started. In order to do this, it relies on [`RPS.dll`](https://github.com/gynt/RuntimePatchingSystem), and `lua.dll`.

For detailed information on the initialization process, visit this page.

At the very end of initialization, it runs `main.lua` the bootstrap file for setting up the user configuration and loading all extensions.

### Loading extensions
Extensions come in two forms, modules and plugins. Modules are .zip files and can have an accompanying .sig file.
Modules can modify the game's code directly, using `RPS.dll` and `ucp.internal.*` functions.
The .sig file is meant for protection of the user, since a module from an untrusted and malicious source has access to the executable memory of the process.

Plugins are not zipped and usually contain configurations and files that the game loads during execution (custom map files, castle files, graphics, sounds, etc.).

For detailed information on extensions, visit this page.

When all extensions have been loaded with the right configurations, execution is handed back to the game.

The game continues execution by showing the loading screen. Right after this screen and right before the game's main loop (event processing, processing game ticks, etc.), control is given to a piece of lua code which executes callbacks registered by modules, these callbacks apply changes that weren't possible earlier (think of C++ class constructors that should have been called before applying changes, such as applying custom AI Characters, or UI menu structures).

After this, execution is handed back to the game.

Extensions should have registered their hooks and detours at this time.