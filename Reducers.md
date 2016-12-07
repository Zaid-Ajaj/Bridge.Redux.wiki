A "reducer" is a pure function that takes your state object and an action and returns a new state (without mutating the old state) based on the action and it's `type`.

A reducer has the signature:

```Func<TState, TAction, TState> Reducer``` 

or

```TState Reducer(TState state, TAction action)```


In javascript you would check the `type` property in your reducer function to determine what you will do with the state. However, in C#, we will utilize the type system and use generics and static pattern-matching instead of checking the `type` explicitly. This library provides a DSL called `BuildReducer` that will help us with this task. 

## Creating a reducer as a pure function
```csharp
public static AppState ReducerAddValue(AppState current, AddValue action) 
{
    return new AppState 
    {
        SomeCounter = current.SomeCounter,
        AppName = current.AppName,
        // using System.Linq
        Values = current.Values.Concat(new string[] { action.Value }).ToArray()
    };
}

public static AppState ReducerRemoveLast(AppState current, RemoveLastValue action) 
{
    return new AppState 
    {
        SomeCounter = current.SomeCounter,
        AppName = current.AppName,
        // using System.Linq
        Values = current.Values.Take(current.Values.Length - 1).ToArray()
    };
}
```
Here, `ReducerAddValue` and `ReducerRemoveLast` are both pure reducer functions. 

## Composing these pure reducers into one reducer
```csharp
public static ReduxReducer<AppState> AppStateReducer(AppState inital) 
{
    return BuildReducer
             .For<AppState>()
             .WhenActionHasType<AddValue>(ReducerAddValue)
             .WhenActionHasType<RemoveLastValue>(ReducerRemoveLast)
             .WhenActionIsUnknown(state => state) // do nothing to state
             .WhenStateIsUndefinedOrNull(() => initial)
             .Build();
}
```
The `ReduxReducer<AppState>` is a just a wrapper class for a reducer function. 

## Or defining the pure reducers inline as lambda expressions
```csharp
var counterReducer = 
    BuildReducer
      .For<Counter>() 
      .WhenActionHasType<IncrementByOne>((state, action) =>
      {
          // state has type Counter, 
          // action has type IncrementByOne
          return new Counter { Value = state.Value + 1 };
      }) 
      .WhenActionHasType<DecrementByOne>((state, action) => new Counter { Value = state.Value - 1 })
      .Build();
```

Next is [Store](https://github.com/Zaid-Ajaj/Bridge.Redux/wiki/Store)
