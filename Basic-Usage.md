# How to manipulate the backstack?

The [Backstack](https://github.com/Zhuinden/simple-stack/blob/master/simple-stack/src/main/java/com/zhuinden/simplestack/Backstack.java) provides 3 convenient operators for manipulating state.

- `goTo()`: if state does not previously exist in the backstack, then adds it to the stack. Otherwise navigate back to given state.
- `goBack()`: returns boolean if [StateChange](https://github.com/Zhuinden/simple-stack/blob/master/simple-stack/src/main/java/com/zhuinden/simplestack/StateChange.java) is in progress, or if there are more than 1 entries in history (and handled the back press). Otherwise, return false.
- `setHistory()`: sets the state to the provided elements, with the direction that is specified.

Typically, `setHistory()` is used with `HistoryBuilder` class, which allows you to construct the `List<Object>` with a builder pattern.

You can obtain the `Backstack` from `Navigator.getBackstack(context)`, or `backstackDelegate.getBackstack()`, depending on which class you use to integrate the `BackstackManager`.

# Handling state changes

When the state stored by the backstack changes (meaning when you navigated from some view to another), the `StateChanger` is called to let you handle this state change. 

When the state change is completed, the completion callback must be called.