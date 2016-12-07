Actions in Redux describe what changes in your application state object. Idiomatic actions in javascript are simple object literals with the requirement of a `type` property attached to them. In C# we will use a class to hold the data, but without having to explicitly have the `type` property because this library will inject it to the class before dispatch runing run-time.

### Examples of the preferred way to model actions
```csharp
class EnableItemVisibility { }

// This actions says that a value should be added 
class AddValue
{
    // data associated with action
    public string Value;
    public int Index;
}
```

Next is [Reducers](https://github.com/Zaid-Ajaj/Bridge.Redux/wiki/Reducers)