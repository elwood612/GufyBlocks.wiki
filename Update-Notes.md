Hello future Elwood! Confused about updating the mod / the modpack / the server? You've come to the right place!

# UPDATE GUFY BLOCKS #
- Consult porting guide: https://github.com/neoforged/.github/tree/main/primers
- Change necessary variables in gradle.properties 
- Refresh Gradle project
- If needed, run 'genIntellijRuns' in Gradle tasks on right side
- If needed, remember to update ModDevGradle on the NeoForge page
- Any problems? Try closing IntelliJ, deleting Ray/.gradle and project/.gradle, refresh project
- When uploading to Github & Curseforge, remember changelog
- Remember to delete any errant mods in the run/mods folder!

# UPDATE MEDIEVAL GLASS #
- DO NOT USE GITHUB DESKTOP FOR THIS! Open Idea straight away.
- From the terminal, run `git fetch upstream` to get any new branches.
- Right click the branch for the new update under "upstream", select "New branch from upstream/XX.X"
- Let project update Gradle
- Cherry-pick the 2 commits into your new branch, "Squash" and "Merge": in the Git area (bottom left), right click the commit you want. Make sure "Merge" merges correctly.
- Build for Neoforge and Fabric

# UPDATE MODPACK # 
- Use Prism to update all mods in modlist
- Update & zip all resource packs
- In Prism, select export for Curseforge
- Rename modpack correctly
- Make sure to include:
  - 'config' 
  - 'mods' 
  - 'resoucepacks' (remember to EXCLUDE "Ray's Music.zip")
  - 'shaderpacks' 
  - 'icon.png'

# UPDATE SERVER # 
- Create world backup
- Download correct NeoForge installer and install server to "\_MODS\_\NeoForgeServer"
  - **Be sure to select "Server starter jar" option**
- Delete "Libraries" folder on server, USING THE SERVER PANEL (not FileZilla)
- Upload the **entire contents** of the NeoForgeServer folder to the server
- Rename "server.jar" to "customjava21.jar"
- Upload all updated datapacks directly to save folder, deleting old ones
- Upload new GufyBlocks mod file to /mods folder