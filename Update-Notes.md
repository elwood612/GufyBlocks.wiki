This is the wiki for the GufyBlocks mod. This is mainly intended for the mod author as a way of organizing information. The actual mod is very simple to understand, it simply adds more blocks to the game.

# UPDATE MOD #
- Consult porting guide: https://docs.neoforged.net/docs/legacy/porting/
- Change necessary variables in gradle.properties 
- Refresh Gradle project
- If needed, run 'genIntellijRuns' in Gradle tasks on right side
- Any problems? Try closing IntelliJ, deleting Ray/.gradle and project/.gradle, refresh project
- When uploading to Github & Curseforge, remember changelog

# UPDATE MODPACK # 
- Use Prism to update all mods in modlist
- Update & zip all resource packs
- In Prism, select export for Curseforge
- Rename modpack correctly
- Include 'config' + 'mods' + 'resouce packs' + 'shader packs' + 'icon.png'

# UPDATE SERVER # 
- Create world backup
- Download correct NeoForge installer and install server to _MODS_\NeoForgeServer
    **--> Be sure to select "Server starter jar" option**
- Delete "Libraries" folder AND custom jar on server
- Upload new "Libraries" folder AND server.jar to server
- Rename "server.jar" to "customjava21.jar"
- Download all updated datapacks from Vanilla Tweaks
- Upload them directly to save folder, deleting old ones