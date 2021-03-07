# Set up:
## For end users:
Put the mod in the mods folder along with the dependencies, at the current time being only the Fabric API. You are now ready to run it. To use this mod's capabilities, create datapack with folders as specified in the [Codecs]() page, and any case-specific information will also be there.
## For modders:
Add Jitpack to your dependencies, and use "com.github.AmusingImpala75:DataDriver:<version>" for the modImplementation (or other ones). Data driven things can be added just like you would for other data things (resources, tags, etc), but if you want to add your own codecs, see [Registering Codecs]().