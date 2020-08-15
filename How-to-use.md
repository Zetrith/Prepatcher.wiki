## For users:
1. Install the mod like any other
2. Order it right below Harmony in the mod list

## For devs:
1. Follow the user steps above
2. In your mod's root directory, add a Prepatches folder (analogous to Assemblies, Defs, etc)
3. There, create a `Fields.xml` file for the field definitions
4. Define the new fields in the XML file. Example contents (the used attributes are all the currently available):
```
<Fields>
        <Field Name="myModString" FieldType="System.String" TargetType="Verse.Pawn" IsStatic="True"/>
        <Field Name="myModInt" FieldType="System.Int32" TargetType="Verse.Pawn" DefaultValue="-1"/>
        <Field Name="myModComp" FieldType="MyMod.MapComp" TargetType="Verse.Map"/>
</Fields>
```
5. Run the game once which is going to generate an assembly with the new fields
6. Reference and use `\RimWorldWin64_Data\Managed\Assembly-CSharp_prepatched.dll` in your mod. Compile against it too.

The type format is the same as for Reflection:
* For nested types: `Verse.SituationalThoughtHandler+CachedSocialThoughts`
* Generics (arity after backtick): ``System.Collections.Generic.List`1[System.Int32]``
* Arrays: `System.String[]`

### Default values
For class types, `DefaultValue="new()"` is a special case and creates an instance with the default constructor if it exists.  
Otherwise default values can be specified for fields of type: `string` or value-type primitive excluding `decimal`.  
An unspecified default value means `default(T)`. `DefaultValue=""` for a string specifies an empty string.  