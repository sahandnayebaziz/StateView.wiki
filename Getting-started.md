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

### Adding subviews