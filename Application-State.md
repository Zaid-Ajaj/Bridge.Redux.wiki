In javascript with Redux, the convension is that the application state object is usually a simple object literal containing all the data your application needs. Following this same convension, your state object in C# is a class that only holds data with no methods or behavior. To ensure this, you must add the `[ObjectLiteral]` attribute to your class that will translate your C# state class to a simple object literal.

### Example
```csharp
[ObjectLiteral]
class AppState
{
    public int SomeCounter { get; set; }
    public string AppName { get; set; }
    public string[] Values { get; set;}
}
```
Translation goes as follows:
```csharp
// C#
var state = new AppState 
{ 
    SomeCounter = 1, 
    AppName = "MyApp", 
    Values = new string[] { "Apple", "Banana" }  
};
```
```js
// Javascript
var state = { someCounter: 1, appName: "MyApp", values = ["Apple", "Banana"] };
```
Your state object is ready! Next is [Actions](https://github.com/Zaid-Ajaj/Bridge.Redux/wiki/Actions)