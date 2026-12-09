Hello future Elwood! Confused about updating the mod / the modpack / the server? You've come to the right place!

# UPDATE GUFY BLOCKS #
- Consult porting guide: https://github.com/neoforged/.github/tree/main/primers
- Consult Neoforge Mod Generator (preview): https://neoforged.net/mod-generator/
- Change necessary variables in gradle.properties (don't forget ModDevGradle version)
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
- Cherry-pick any new commits into your new branch (should just be "Portable feature set"): in the Git area (bottom left), right click the commit you want. Double check any conflicting files (shouldn't be too many). 'gradle.properties' is a special case, and needs to be merged.
- Build for Neoforge and Fabric
- If you add any more features, simply select the OLDEST commit from which you want to hide newer commits (probably "Portable Feature Set") and select "Interactively rebase from here". In the popup, select the newer commit ("New commit") and mark it "Fixup", then select rebase.

# UPDATE MOUSE TWEAKS #
- DO NOT USE GITHUB DESKTOP FOR THIS! Open Idea straight away.
- Similar to Medieval Glass, except should be simpler
- You need to cherry pick "Add Inverse Push Order" & "Create settings.gradle"
- You need both to be able to build!

# UPDATE MODPACK # 
- Use Prism to update all mods in modlist
- Update & zip all resource packs
- In Prism, select export for Curseforge
- Rename modpack correctly
- Make sure to include:
  - 'config' 
  - 'mods' 
  - 'resoucepacks' (remember to EXCLUDE "Ray's Music.zip" and "Deprecated Visualizer.zip")
  - 'shaderpacks' 
  - 'icon.png'

# UPDATE SERVER # 
- Create world backup
- Use MelonCube interface to update Neoforge
- Upload all updated datapacks directly to save folder, deleting old ones
- Upload new GufyBlocks mod file to /mods folder