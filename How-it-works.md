The mod's goal is to rewrite the game's assemblies at runtime during the game's startup, potentially applying patches useful to other mods and then swapping the assemblies in place without disrupting the starting sequence too much.

Rewriting and patching is handled using Mono.Cecil. Prepatcher orchestrates the last step.  
In short, it abuses ReflectionOnly assemblies to hide and duplicate code and restart the game in-place. The longer explanation is below.

## Constraints
* The game process shouldn't need to restart as this isn't user friendly
* The earliest entry point for a mod in RimWorld is during Mod instance creation. This happens after all game AND mod assemblies are loaded.

## Startup timeline
(As assemblies/types are duplicated during runtime I'm going to denote them by (1) and (2))  
* RimWorld process starts
* Unity loads Assembly-CSharp(1), caches RW's Unity component types: Verse.Root_Entry(1), Verse.Root_Play(1), etc.
* Control is handed over to RW
* Root_Entry.Start(1) runs, creates a new thread and starts loading game data there:
  * Assemblies(1) for ALL mods are loaded into memory
  * Mod types(1) are instantiated, their constructors run:
    * The Harmony mod(1) runs, patches VersionControl.DrawInfoInCorner
    * Prepatcher(1) runs:
	  * Collects data about new fields from mod files
	  * Creates Assembly-CSharp(2) using Cecil (this also contains the new fields)
	  * Sets Assembly-CSharp(1) as ReflectionOnly
      * Loads Assembly-CSharp(2)
	  * Caches Assembly-CSharp(2) on disk as `Assembly-CSharp_prepatched.dll`
      * Unsets Assembly-CSharp(1) as ReflectionOnly
	  * Empties Verse.Root_*.Start(1), Verse.Root.OnGUI(1) using Harmony
	  * Patches Verse.Root_*.Update(1)
	  * Sets all mod assemblies(1), Assembly-CSharp(1) and internal MonoMod assemblies(1) as ReflectionOnly (this effectively hides them)
	  * Loads mod assemblies(2)
	  * Freezes the loading thread using `Thread.Sleep(Timeout.Infinite)`
* The patched Verse.Root_Entry.Update(1) runs (on the main thread):
  * Destroys RW's Unity components(1)
  * Creates RW's Unity components(2)
* Root_Entry.Start(2) runs, RimWorld code loads all data again
  * Harmony(2) runs
  * Prepatcher(2) runs, detects that it's (2) and doesn't do anything anymore
  * All other mods(2) init and run as if nothing happened
* The only place where anything (1) is referenced after duplication is in Unity's internal caches (second starting step)  
* When a user chooses to load a map: 
  * Verse.Root_Play.Start(1) runs but it's empty
  * Verse.Root_Play.Update(1) runs
    * It's patched to do the same thing as Verse.Root_Entry.Update(1) (i.e. transfer control to (2) code)