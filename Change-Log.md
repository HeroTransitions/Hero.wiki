## 0.0.5
* Add live injection example
* Make `snapshotView` available to all HeroAnimators.
* Add `heroWillStartTransition` & `heroDidEndTransition` callbacks to `HeroViewControllerDelegate`
* Fix animation for UIStackView https://github.com/lkzhao/Hero/pull/18
* Smoother UIImageView animation for bounds change https://github.com/lkzhao/Hero/pull/16

## 0.0.4
* Add Carthage support

## 0.0.3
* Cleaner resume animation after an interactive transition.
* plugin API: `seekTo(progress:Double)` changed to `seekTo(timePassed:TimeInterval)`
* plugin API: `resume(progress:Double, reverse:Bool)` changed to `resume(timePassed:TimeInterval, reverse:Bool)`
* provides dynamic duration by default.
  [material design(duration & timing)](https://material.io/guidelines/motion/duration-easing.html#duration-easing-dynamic-durations)

## 0.0.2
* rename `clearSubviewClasses` to `clearSubviewModifiers`. was a naming mistake.
* set default animation to be CABasicAnimation with the **Standard Curve** from [material design (easing)](https://material.io/guidelines/motion/duration-easing.html#duration-easing-natural-easing-curves).
* add the new **arc** effect from [material design (movement)](https://material.io/guidelines/motion/movement.html#movement-movement-within-screen-bounds).
* add **arc** effect to **Basic**, **Menu**, & **ListToGrid** examples.
* add the ability to show arc path in the Debug Plugin.
* ignore `HeroModifiers` for source view when matched with a target view with the same `HeroID`
* some small optimization & bug fixes