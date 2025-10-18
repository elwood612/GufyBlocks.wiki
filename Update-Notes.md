Hello future Elwood! Confused about updating the mod / the modpack / the server? You've come to the right place!

# UPDATE MOD #
- Consult porting guide: https://docs.neoforged.net/docs/legacy/porting/
- Change necessary variables in gradle.properties 
- Refresh Gradle project
- If needed, run 'genIntellijRuns' in Gradle tasks on right side
- If needed, remember to update ModDevGradle on the NeoForge page
- Any problems? Try closing IntelliJ, deleting Ray/.gradle and project/.gradle, refresh project
- When uploading to Github & Curseforge, remember changelog
- Remember to delete any errant mods in the run/mods folder!

# UPDATE MODPACK # 
- Use Prism to update all mods in modlist
- Update & zip all resource packs
- In Prism, select export for Curseforge
- Rename modpack correctly
- Make sure to include:
  - 'config' 
  - 'mods' 
  - 'resouce packs' 
  - 'shader packs' 
  - 'icon.png'

# UPDATE SERVER # 
- Create world backup
- Download correct NeoForge installer and install server to "\_MODS\_\NeoForgeServer"
  - **Be sure to select "Server starter jar" option**
- Delete "Libraries" folder on server, USING THE SERVER PANEL (not FileZilla)
- Upload the **entire contents** of the NeoForgeServer folder to the server
- Rename "server.jar" to "customjava21.jar"
- Download all updated datapacks from Vanilla Tweaks
- Upload them directly to save folder, deleting old ones