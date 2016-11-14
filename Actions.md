Actions in Redux describe what changes in your application state object. Idiomatic actions in javascript are simple object literals with the requirement of a `type` property attached to them. In C# we will use a class to hold the data, but with subtle differences.

### Example
```csharp
// empty class, which is fine to use
class EnableItemVisibility { }

// This actions says that a value should be added 
// with payload included
class AddValue
{
    // data associated with action
    public string Value;
    public int Index;
}
```
Observations:

1. No `[ObjectLiteral]` attribute
2. Using fields instead of properties
3. No `type` property 

### No `[ObjectLiteral]` attribute
Using `[ObjectLiteral]` will erase the type `AddValue` at run-time and make it an `Object` which is not what we want because later on we will need the type information at run-time as well. 

### Using fields instead of properties
As a consequence of not using `[ObjectLiteral]`, we use fields instead of "Properties" because otherwise the properties are translated into `getter` and `setter` methods. 

### No `type` property
By default, this library will inject this `type` property at run-time to equal `typeof(TAction).FullName` right before we `dispatch` this action from the store. This way every action satisfies the requirment implicitly! 

Next is [Reducers](https://github.com/Zaid-Ajaj/Bridge.Redux/wiki/Reducers)