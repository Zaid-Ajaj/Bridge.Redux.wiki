Until now, you have seen actions, and reducers. Now it is time for the final piece of the puzzle, the `Store`.

In Redux, the `Store` keeps track of your app state, dispachtes actions and listens to state changes. Lets create a full example illustrating all three concepts. 

### Counter App Models
```csharp
// Application state, a counter
[ObjectLiteral]
public class Counter { public int Count { get; set; } }

// Actions
public class IncrementBy { public int Value; }
public class Increment { };
public class Decrement { };
```
### The counter reducer
```csharp
public static ReduxReducer<Counter> CounterReducer(Counter initialState)
{
    return BuildReducer
            .For<Counter>()
            .WhenActionHasType<Increment>((state, act) => new Counter { Count = state.Count + 1 })
            .WhenActionHasType<Decrement>((state, act) => new Counter { Count = state.Count - 1 })
            .WhenActionHasType<IncrementBy>((state, act) => new Counter { Count = state.Count + act.Value })
            .WhenStateIsUndefinedOrNull(state => initialState)
            .Build();
}
```
### Creating our store 
```csharp
var initialCounter = new Counter { Count = 0 };
var counterReducer = CounterReducer(initialCounter);
var store = Redux.CreateStore(counterReducer);
```
### Listening for state changes
```csharp
store.Subscribe(() => { 
    var currentState = store.GetState();
    Console.WriteLine(currentState.Count);
});
```
### Dispatching actions
```csharp
store.Dispatch(new Increment());
// '1'
store.Dispatch(new IncrementBy { Value = 10 });
// '11'
store.Dispatch(new Decrement { });
// '10'
```

Thats it!
