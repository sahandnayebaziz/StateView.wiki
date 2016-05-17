### 1.2
_Released on May 15th, 2016_

**Additions**
- The `renderDeep()` method of StateView is now public.


### 1.1
_Released on April 26th, 2016_

**Additions**
- You can now keep instances of any type in props and state, and pass instances of any type between views. See the [latest documentation](https://github.com/sahandnayebaziz/StateView/wiki/Documentation) for more information.


### 1.0
_Released on April 25th, 2016_

**Additions**
- You can now pass values between views by naming them with an enum of your choice. With enums, the names you have chosen for your values are clearer to see together and can make use of Xcode's built-in autocomplete. To use an enum of your choice, create an enum that conforms to the `StateKey` protocol. See the [documentation archive](https://github.com/sahandnayebaziz/StateView/wiki/Archived-documentation) for more documentation.

**Deprecations**
- You can no longer name values being passed between views with Strings. Use an enum of your choice that conforms to the `StateKey` protocol.


### 0.2 (Release Candidate 1)
_Released on April 9th, 2016_

The first public release of StateView.