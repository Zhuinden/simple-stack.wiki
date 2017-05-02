# Understanding the defaults

If you don't like writing the same thing over and over again, you come to expect *sensible* default behavior.

In **Simple-Stack**, the behavior of `DefaultStateChanger` is the following:

- it persists the state of the previous view (both hierarchy state, and by `Bundleable` interface if implemented)

- it inflates the specified layout, then restores the state of the new view (both hierarchy state, and by `Bundleable` interface if implemented)
 
- and executes a "view change" in-between to animate this transition using the specified "view change handler".

Of course, for this to work, and **in order to use `DefaultStateChanger`, your state keys must implement `StateKey`**, which specifies the layout resource id, and the view change handler.

The default state changer uses a `KeyContextWrapper` as the base context of your view, thus allowing you to obtain the key associated with your view directly via `Backstack.getKey(getContext())`.

# StateKeys

By default, `StateKey`s provide the layout to inflate, and the view change handler used during forward and backward animation.

In the following example, this is an auto-value generated immutable class that is parcelable, and also properly implements `equals()` and `hashCode()`.

``` java
@AutoValue
public abstract class FirstKey
        implements StateKey, Parcelable {
    public static FirstKey create() {
        return new AutoValue_FirstKey();
    }

    @Override
    public int layout() {
        return R.layout.path_first;
    }

    @Override
    public ViewChangeHandler viewChangeHandler() {
        return new SegueViewChangeHandler();
    }
}
```

# Configuring the default state changer

To provide additional custom behavior, the `DefaultStateChanger` allows "hooks" where you can execute your pre-defined strategies. An example would be the following:

``` java
public class MainActivity
        extends AppCompatActivity
        implements StateChanger, DefaultStateChanger.ViewChangeCompletionListener {
    ...
        Navigator.configure()
                 .setDeferredInitialization(true)
                 .setStateChanger(DefaultStateChanger.configure()
                        .setExternalStateChanger(this)
                        .setViewChangeCompletionListener(this)
                        .create(this, root))
                 .install(this, root, HistoryBuilder.single(TasksKey.create()));
    ...

    @Override
    public void handleStateChange(StateChange stateChange, StateChanger.Callback completionCallback) {
        if(stateChange.topNewState().equals(stateChange.topPreviousState())) {
            completionCallback.stateChangeComplete();
            return;
        }
        mainView.handleStateChange(stateChange);
        completionCallback.stateChangeComplete(); // <-- !
    }

    @Override
    public void handleViewChangeComplete(@NonNull StateChange stateChange, //
                                         @NonNull ViewGroup container, //
                                         @Nullable View previousView, //
                                         @NonNull View newView, //
                                         @NonNull DefaultStateChanger.ViewChangeCompletionListener.Callback completionCallback) {
        mainView.setupViewsForKey(Backstack.getKey(newView.getContext()), newView);
        completionCallback.viewChangeComplete(); // <-- !
    }
```

The `externalStateChanger` is executed before the view change, the `view change completion listener` is executed after the view change.

To not make assumptions about whether this behavior is synchronous or asynchronous, the callback needs to be called in both cases.

----

Another configurable element in the `DefaultStateChanger` is the `state persistence strategy`, which determines how you want to persist/restore the state of your views. This is generally needed only if the `DefaultStateChanger` is used with a `backstackDelegate`.

``` java
        defaultStateChanger = DefaultStateChanger.configure()
                .setStatePersistenceStrategy(new DefaultStateChanger.StatePersistenceStrategy() {
                    @Override
                    public void persistViewToState(@NonNull Object previousKey, @NonNull View previousView) {
                        backstackDelegate.persistViewToState(previousView);
                    }

                    @Override
                    public void restoreViewFromState(@NonNull Object newKey, @NonNull View newView) {
                        backstackDelegate.restoreViewFromState(newView);
                    }
                })
                .create(this, root);
```