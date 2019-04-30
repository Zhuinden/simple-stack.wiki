# Understanding the defaults

In **Simple-Stack**, the behavior of `DefaultStateChanger` is the following:

- it persists the state of the previous view (both hierarchy state, and by `Bundleable` interface if implemented)

- it inflates the specified layout, then restores the state of the new view (both hierarchy state, and by `Bundleable` interface if implemented)
 
- and executes a "view change" in-between to animate this transition using the specified "view change handler".

Of course, for this to work, and **in order to use `DefaultStateChanger`, your state keys must implement `DefaultViewKey`**, which specifies the layout resource id, and the view change handler.

The default state changer uses a `KeyContextWrapper` as the base context of your view, thus allowing you to obtain the key associated with your view directly via `Backstack.getKey(getContext())`.

# DefaultViewKey

By default, `DefaultViewKey`s provide the layout to inflate, and the view change handler used during forward and backward animation.

In the following example, this is an auto-value generated immutable class that is parcelable, and also properly implements `equals()` and `hashCode()`.

``` java
@AutoValue
public abstract class FirstKey
        implements DefaultViewKey, Parcelable {
    public static FirstKey create() {
        return new AutoValue_FirstKey();
    }

    @Override
    public int layout() {
        return R.layout.first_view;
    }

    @Override
    public ViewChangeHandler viewChangeHandler() {
        return new SegueViewChangeHandler();
    }
}
```