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
- Click the branch for the new update under "upstream", select "New branch from upstream/XX.X"
- Let project update Gradle, and commit the changes. You don't want any pending changes for the next step.
- Cherry-pick any new commits into your new branch (the "Port to 26.2" and "Merge", as well as any fixes): in the Git area (bottom left), right click the commit you want. Make sure "Merge" merges correctly. For "Squash", you usually want to keep 'theirs' when the file is deleted, and 'yours' when the file is modified. 'gradle.properties' is a special case.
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
- Use MelonCube interface to update Neoforge
- Upload all updated datapacks directly to save folder, deleting old ones
- Upload new GufyBlocks mod file to /mods folder