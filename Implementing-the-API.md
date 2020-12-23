**The API is built to allow implementing mods to function, even if HUDTweaks isn't present in the mods.**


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
include "com.github.burgerguy.HUDTweaks:HUDTweaks-api:main-SNAPSHOT"
```
`HUDTweaks-apihelper` has to be included in the mod because it // finish later