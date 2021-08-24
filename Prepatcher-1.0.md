Prepatcher provides means of rewriting assemblies in a way which ensures compatibility between mods. The currently supported rewriting operations are the ones listed below.

### Adding fields to types
New field definitions are requested by creating static **accessor methods** with a `Prepatcher.PrepatcherFieldAttribute` attribute. The **field type** is provided as a reference type in the method's return type and the **owner type** of the field is provided as the type of the first parameter of the method.

Example:
```csharp
[PrepatcherField]
public static ref int MyInt(Pawn pawn) => ref MyInt(pawn);
```

The method can have any body but at runtime it will be changed by Prepatcher into (effectively) the form below. The recursive body is used here and is generally recommended due to its brevity.

```csharp
[PrepatcherField]
public static ref int MyInt(Pawn pawn) => ref pawn.myInt;
```

The name of the generated field is currently an implementation detail. The name shown above is an example.

Adding fields to generic types works as expected (the generic arguments of the owner type must be the generic parameters of the accessor method):
```csharp
[PrepatcherField]
public static ref List<List<T>> MyList<T>(this ThingOwner<T> thingOwner) where T : Thing => ref MyList(thingOwner);
```
As the code above shows the accessor method can be and is recommended to be an extension method of the owner type.

To inject the reflection handle to the generated field the following pattern can be used.

```csharp
[PrepatcherFieldInfo(typeof(WhereverMyIntIs), nameof(WhereverMyIntIs.MyInt))]
public static FieldInfo myIntFieldInfo;
```
The field is set by Prepatcher right before the moment the Mod instance of the mod which owns it would be/is constructed. Note that the static constructor of the type the field is defined in may be be called when the field is set.

The following pattern allows a mod to function both with and without Prepatcher running.
```csharp
public static Dictionary<Pawn, MyPawnData> cache;

[PrepatcherField]
public static ref int MyInt(Pawn pawn) => ref cache[pawn].myInt;
```
Without Prepatcher, the caching body would be used unchanged. The field attribute is searched by name and need not be a reference to an external assembly thus not causing any type load exceptions.  
With Prepatcher, the body would be replaced with a field access.  
Note though that this is not recommended as one of the goals of Prepatcher is to eliminate the need for such often cumbersome and error-prone caching.

### Adding methods to types
TODO

### Patching with Prepatcher
Prepatcher extends Harmony's method patching capabilities. It allows for patching of generic methods and guaranteed patching of inlinable methods.
TODO