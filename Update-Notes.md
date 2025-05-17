This is the wiki for the GufyBlocks mod. This is mainly intended for the mod author as a way of organizing information. The actual mod is very simple to understand, it simply adds more blocks to the game.


	# TO BUILD NEW MOD VERSION: #
- Update project (see above)
- Check that you won't overwrite a build
- Run 'build' in Gradle tasks on right side
- New build will be in '$projectDir\build\libs'
- Update Github


	# TO UPDATE INTELLIJ PROJECT (NEW MC OR NEOFORGE VERSION): #
- !!BACKUP!!BACKUP!!BACKUP!!BACKUP!!
- Change necessary variables in gradle.properties 
- Refresh Gradle project
- If needed, run 'genIntellijRuns' in Gradle tasks on right side
- Any problems? Try closing IntelliJ, deleting Ray/.gradle and project/.gradle, refresh project

	# TO UPDATE SERVER: # 
- !!BACKUP!!BACKUP!!BACKUP!!BACKUP!!
- Download correct NeoForge installer and install server to _MODS_\NeoForgeServer
 -> Be sure to select "Server starter jar" option
- Delete "Libraries" folder AND custom jar on server
- Upload new "Libraries" folder AND server.jar to server
- Rename "server.jar" to "customjava21.jar"
- Upload GufyBlocks mod

	# TO UPDATE MODPACK: # 
- Update all mods in modlist
- Export for Curseforge
- Rename modpack correctly
- Check 'mods' + 'resouce packs' + 'shader packs' + 'icon.png' + 'config' (as long as no one complains)