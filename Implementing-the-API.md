Before going about writing code, we have to add the mod to the environment.

First, add JitPack to the repositories.
```
repositories {
	maven {
		name = "JitPack"
		url = "https://jitpack.io"
	}
}
```
Then, we add the mod, as well as the API, to the dependencies.
```
modImplementation "com.github.burgerguy.HUDTweaks:HUDTweaks:main-SNAPSHOT"
modImplementation "com.github.burgerguy.HUDTweaks:HUDTweaks-apihelper:main-SNAPSHOT"
include "com.github.burgerguy.HUDTweaks:HUDTweaks-apihelper:main-SNAPSHOT"
```
**The API is built to allow implementing mods to function even if HUDTweaks isn't present.** 

`HUDTweaks-apihelper` includes only one class: `MatrixUpdater`. This class has runnables that are filled by HUDTweaks with matrix updating functions when attached to a `CustomHudElementEntry`. The runnables default as empty, so when the main HUDTweaks mod isn't present to fill them, it simply does nothing. This mod is required to be packaged with whatever mod implements the API, as it removes any possibility of a mod calling functions from HUDTweaks when it isn't there.

// TODO: finish