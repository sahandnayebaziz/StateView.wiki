`StateView` is simply a subclass of `UIView`. You can add a `StateView` to any `UIView` as a subview or set a `StateView` to be the `view` of any `UIViewController`.

You can create a new view controller with a root view set to your `StateView` subclass by creating a subclass of `StateViewController`. `StateViewController` is a simple subclass of `UIViewController` that adds the `StateView` subclass you provide to the `view` property of `UIViewController`.

To create a new view controller with your `StateView` subclass as the root view, create a subclass of `StateViewController` and provide your `StateView` subclass in the `viewDidLoad` method:

```swift
class HomeViewController: StateViewController {
	
	override func viewDidLoad() {
		super.viewDidLoad()
		rootView = HomeView(parentViewController: self)
	}
}
```

Simply call the `renderDeep()` instance method on a new `StateView` subclass if you are adding the first `StateView` to a view hierarchy with `addSubview()`. This will run the first pass of `render()` and set the view up to update itself when your data changes. All children of this `StateView`will update themselves without any further setup. Calling `renderDeep` is only required on the first `StateView` subclass in a view hierarchy if that subclass was added manually.

You can create a new `UIViewController` 

When you create your first subclass of `StateView`, you have two options for adding it to your view hierarchy. You can add your new `StateView` subclass to 