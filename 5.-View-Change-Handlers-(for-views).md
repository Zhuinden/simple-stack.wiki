# Animating the state change

By default, the library provides the following view change handlers (for both state change directions):

- AnimatorViewChangeHandler: base class for animations based on `AnimatorSet`
- FadeViewChangeHandler: a basic fade animation between two views
- NoOpViewChangeHandler: just swap the two views out
- SegueViewChangeHandler: left-right and right-left animation

Additional custom animations are possible by implementing the `ViewChangeHandler` interface.

However, this is used by `DefaultStateChanger`, which means that using it is entirely optional.