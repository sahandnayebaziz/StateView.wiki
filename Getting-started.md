### Initializing a StateView

`StateView` is simply a subclass of `UIView`. You can add a `StateView` to any `UIView` as a subview or set a `StateView` to be the `view` of any `UIViewController`.

You can create a new view controller with a root view set to your `StateView` subclass by creating a subclass of `StateViewController`. `StateViewController` is a simple subclass of `UIViewController` that adds the `StateView` subclass you prove to its `view` property.
 
To create a new view controller with your `StateView` subclass as the root view, create a subclass of `StateViewController` and provide your `StateView` subclass in the `viewDidLoad` method:

```swift
class HomeViewController: StateViewController {
	
	override func viewDidLoad() {
		super.viewDidLoad()
		rootView = HomeView(parentViewController: self)
	}
}
```

To add your `StateView` subclass to an existing `UIView`, simply add your subclass with `addSubview()` and call the `renderDeep()` instance method on the new instance of your subclass:

```swift
let homeView = HomeView(parentViewController: self)
view.addSubview(homeView)
homeView.renderDeep()
```

The call to `renderDeep()` will run the first pass of `render()` and set the view up to update itself when your data changes. All children of this `StateView`will update themselves without any further setup. Calling `renderDeep` is only required on the first `StateView` subclass in a view hierarchy if that instance was added manually.

For more on `StateView` and `StateViewController` visit the full documentation.

### Adding subviews

You can use `place()` to add subviews to your `StateView`. You can add any `UIView` or `StateView` as a subview.

On initial render and anytime your data changes, `render()` is called. Any view placed with `place()` in a run of `render()` will be added as a subview. If the previous run of `render()` also placed that view, the existing view will be preserved in the view hierarchy and passed new `props` to update itself with. If a view was placed in the previous run of `render()` and then not placed in the following run of `render()`, the following run of `render()` will cause that view to be removed from the view hierarchy.

**Summary:** Simply `place()` a view to add it as a subview. Simply don't `place()` that view in a following run of `render()` to automatically remove that view. Decide which views to place and which not to place with conditional operators, functions, and anything else you can imagine in your `render()` method.

You can call `place()` with three parameters. 

If you are placing another `StateView`,  `place()` takes the type of the `StateView`, the unique key you'd like to give that view as a `String`, and AutoLayout constraints in the form of a SnapKit `ConstraintMaker`.

If you are placing a `UIView` subclass that isn't a `StateView`, `place()` takes the initialized view as a `UIView`, the unique key you'd like to give that view as a `String`, and AutoLayout constraints in the form of a SnapKit `ConstraintMaker`. 

Your `StateView` subclass can initialize another `StateView` subclass automatically, so you can simply pass the type of that `StateView` to `place()`. Your `StateView` subclass can place an already initialized `UIView` subclass that isn't a `StateView` so you can configure that `UIView` subclass before placing it. This is helpful for doing something like setting the text of a `UILabel`. You can set the properties of your `UILabel` inside the run of `render()` and `place()` that `UILabel` once it's ready to go.

For more on `place()` visit the full documentation.