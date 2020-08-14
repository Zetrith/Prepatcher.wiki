## For users:
1. Install the mod like any other
2. Order it right below Harmony in the mod list

## For devs:
1. Follow the user steps above
2. In your mod's root directory, add a Prepatches folder (analogous to Assemblies, Defs, etc)
3. There, create a `Fields.xml` file for the field definitions
4. Define the new fields in the XML file. Example contents:
```
<Fields>
        <Field Name="myModInt" OfType="System.Int32" InType="Verse.Pawn" IsStatic="True"/>
        <Field Name="myModComp" OfType="MyMod.MapComp" InType="Verse.Map"/>
</Fields>
```
5. Run the game once which is going to generate an assembly with the new fields
6. Reference and use `\RimWorldWin64_Data\Managed\Assembly-CSharp_prepatched.dll` in your mod. Compile against it too.