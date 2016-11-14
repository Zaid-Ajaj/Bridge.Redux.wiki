# Usage with [Bridge.React](https://github.com/ProductiveRage/Bridge.React)
First install the ReactRedux library, this library depends on `Bridge.React` and `Bridge.Redux`
```
Install-Package Bridge.ReactRedux
```
The Bridge.ReactRedux library integrates Bridge.Redux with Bridge.React to enable writing React + Redux apps in pure C#. using it is very simple:
- Provide a `Store<TState>` (Store)
- Provide a `Func<TState, TProps>` (StateToPropsMapper)
- Provide a `Func<TProps, ReactElement>` Renderer
```csharp
var counterView = ReactRedux.Component(new ContainerProps<Counter, int>
{
    Store = store,
    StateToPropsMapper = counter => counter.Value,
    Renderer = counterValue =>
    {
        return DOM.Div(new Attributes { },
                 DOM.Button(new ButtonAttributes { OnClick = e => store.Dispatch(new IncrementValue()) }, "+"),
                 DOM.H4($"Counter value is {counterValue}"),
                 DOM.Button(new ButtonAttributes { OnClick = e => store.Dispatch(new DecrementValue()) }, "-")
              );
    }
});
```
Render the component
```csharp
React.Render(counterView, Document.GetElementById("app"));
```