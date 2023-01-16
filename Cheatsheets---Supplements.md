# Setup Parameters
## Headless
The first optional argument for initializing ModularBase determines if your window type will be on-screen (default) or use an off-screen buffer.

Ideal for modules that solely generate output in the console. Keep in mind that graphics information will be completely different when loading assets offscreen-- your GPU doesn't have to render anything on the screen!

**NOTICE:** It's likely that this feature may not work out of the box and require some additional tweaking to your Toontown source.

## Hotkeys
ModularBase optionally loads in a couple of hotkeys. For convenience, these debug hotkeys are enabled by default but can be disabled by adding ``wantHotkeys=False`` to the ModularBase() call. Look into the ModularBase module to get the hotkey list.