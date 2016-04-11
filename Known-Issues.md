# Wiki Known Issues

Thank you for making it here to the known issues page. If you would like to contribute to this project or if you're simply curious what issues this project currently has, you're in the right place.

Before making formal Github issues around the following, here is a list of what I can think of at first release of StateView.

- There are properties that should be `let` and not `var` in `StateView` (like `shadow`)
- There are methods that should be private in `StateView`
- If you initialize and the place a `UIView`, and then place a `StateView`, the `StateView` and any following views can have AutoLayout constraints that directly reference the `UIView`. This currently doesn't work in the opposite direction. You can't place a `StateView`, and then use the `ShadowElement` that it returns to expose a `UIView` that could be used for AutoLayout constraints. This could possibly be done by exposing some sort of placeholder UIView in the `ShadowElement` that returns from the placement of a `StateView` so that other `UIView` instances can create AutoLayout constraints referencing that view, and then somewhere in `Shadow.didPlaceAll` resolving that constraint from the placeholder view to the initialized, or kept, `StateView` itself.
- Documentation is currently incomplete
- There are lifecycle methods that should be added to complement the render cycle, like viewDidUpdate(props, state) after a render is completed, viewWillUpdate(props, state) just before, etc 
 