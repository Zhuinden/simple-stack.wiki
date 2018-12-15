# Rationale

Fragment backstack only contains operations, but does not expose what Fragments currently exist.

Also, the `BackstackChangeListener` only provides the fact that the backstack has changed, but it does not tell you either the previous state, nor the new state.

Using Simple-Stack, it is possible to keep track of what Fragments are currently active, and simplify navigation between them.

# End Result

Using `simple-stack`, Fragment navigation can be as simple as:

``` java
    private void replaceHistory(Object rootKey) {
        backstack.setHistory(History.single(rootKey), StateChange.REPLACE);
    }

    public void navigateTo(Object key) {
        backstack.goTo(key);
    }
```

and then

``` java
replaceHistory(HomeKey.create());
``` 

or

``` java
@OnClick(R.id.home_button)
public void goToOtherView(View view) {
    navigateTo(OtherKey.create());
}
```

# BackstackDelegate

As fragments are all created (in undefined order) by the Activity's `super.onCreate()` call, we must use the backstack delegate for this use-case.

In this case, we must call the appropriate lifecycle callback methods (`onCreate()`, `onRetainCustomNonConfigurationInstance()`, `onPostResume()`, `onPause()`, `onSaveInstanceState()`, `onDestroy()`).

We can simplify the last 4 using `registerForLifecycleCallbacks(this)`.

``` java
public class MainActivity
        extends AppCompatActivity
        implements StateChanger {
    private static final String TAG = "MainActivity";

    @BindView(R.id.root)
    ViewGroup root;

    BackstackDelegate backstackDelegate;
    FragmentStateChanger fragmentStateChanger;

    Backstack backstack;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        backstackDelegate = new BackstackDelegate();
        backstackDelegate.onCreate(savedInstanceState,
                getLastCustomNonConfigurationInstance(),
                History.single(HomeKey.create()));
        backstackDelegate.registerForLifecycleCallbacks(this);
        backstack = backstackDelegate.getBackstack();
        super.onCreate(savedInstanceState);

        setContentView(R.layout.activity_main);
        ButterKnife.bind(this);

        // ...
        fragmentStateChanger = new FragmentStateChanger(getSupportFragmentManager(), R.id.root);
        backstackDelegate.setStateChanger(this);
    }

    @Override
    public void onBackPressed() {
        if(!backstackDelegate.onBackPressed()) {
            super.onBackPressed();
        }
    }

    @Override
    public Object onRetainCustomNonConfigurationInstance() {
        return backstackDelegate.onRetainCustomNonConfigurationInstance();
    }

    @Override
    public void handleStateChange(@NonNull StateChange stateChange, @NonNull Callback completionCallback) {
        if(stateChange.topNewState().equals(stateChange.topPreviousState())) {
            completionCallback.stateChangeComplete();
            return;
        }
        fragmentStateChanger.handleStateChange(stateChange); // handle fragment nav.
        completionCallback.stateChangeComplete();
    }
}
```

# Keys

## Identifying the fragment, and providing input parameters

We can bind the parameters of the fragment to a key, which will also identify it as its tag.

``` java
public abstract class BaseKey implements Parcelable {
    public String getFragmentTag() {
        return toString();
    }

    public final BaseFragment newFragment() {
        BaseFragment fragment = createFragment();
        Bundle bundle = fragment.getArguments();
        if (bundle == null) {
            bundle = new Bundle();
        }
        bundle.putParcelable("KEY", this);
        fragment.setArguments(bundle);
        return fragment;
    }

    protected abstract BaseFragment createFragment();
}
```

And

``` java
@AutoValue
public abstract class HomeKey extends BaseKey {
    public static HomeKey create() {
        return new AutoValue_HomeKey();
    }

    @Override
    protected BaseFragment createFragment() {
        return new HomeFragment();
    }
}
```

Make sure you have a non-default `toString()` implementation (for example using `data class` in Kotlin), because the system hashCode included with the default `toString()` is NOT the same after process death, and could cause subtle bugs. (hence the use of AutoValue in the above example) 

## Obtaining input parameters

We can define a `BaseFragment` which allows us to retrieve the key from its arguments bundle.

``` java
public class BaseFragment extends Fragment {
    public final <T extends BaseKey> T getKey() {
        return getArguments() != null ? getArguments().<T>getParcelable("KEY") : null;
    }
}
```

and then

``` java
public class HomeFragment
        extends BaseFragment {
    // ...
    @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
        ButterKnife.bind(this, view);

        HomeKey homeKey = getKey();
    }
```

# Providing navigation

In the examples, the `FragmentStateChanger` allows us to:

- remove all fragments that no longer exist
- add the current fragment if it doesn't exist
- attach the current fragment if it already exists but is detached
- any fragments that still exist but are not shown are detached

Using the `FragmentTransaction`'s `add()`/`remove()`, `show()`/`hide()`, `attach()`/`detach()` methods, we can customize the behavior according to previous and new state.

``` java
public class FragmentStateChanger {
    private FragmentManager fragmentManager;
    private int containerId;

    public FragmentStateChanger(FragmentManager fragmentManager, int containerId) {
        this.fragmentManager = fragmentManager;
        this.containerId = containerId;
    }

    public void handleStateChange(StateChange stateChange) {
        FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction().disallowAddToBackStack();
        if(stateChange.getDirection() == StateChange.FORWARD) {
            fragmentTransaction.setCustomAnimations(R.anim.slide_in_from_right, R.anim.slide_out_to_left, R.anim.slide_in_from_right, R.anim.slide_out_to_left);
        } else if(stateChange.getDirection() == StateChange.BACKWARD) {
            fragmentTransaction.setCustomAnimations(R.anim.slide_in_from_left, R.anim.slide_out_to_right, R.anim.slide_in_from_left, R.anim.slide_out_to_right);
        }

        for(BaseKey oldKey : stateChange.<BaseKey>getPreviousState()) {
            Fragment fragment = fragmentManager.findFragmentByTag(oldKey.getFragmentTag());
            if(fragment != null) {
                if(!stateChange.getNewState().contains(oldKey)) {
                    fragmentTransaction.remove(fragment);
                } else if(!fragment.isDetached()) {
                    fragmentTransaction.detach(fragment);
                }
            }
        }
        for(BaseKey newKey : stateChange.<BaseKey>getNewState()) {
            Fragment fragment = fragmentManager.findFragmentByTag(newKey.getFragmentTag());
            if(newKey.equals(stateChange.topNewState())) {
                if(fragment != null) {
                    if(fragment.isHidden()) {
                        fragmentTransaction.show(fragment);
                    }
                } else {
                    fragment = newKey.newFragment();
                    fragmentTransaction.add(containerId, fragment, newKey.getFragmentTag());
                }
            } else {
                if(fragment != null && !fragment.isHidden()) {
                    fragmentTransaction.hide(fragment);
                }
            }
        }
        fragmentTransaction.commitAllowingStateLoss();
    }
}
```

For more information, you can refer to the article [Simplified Fragment Navigation using a Custom Backstack](https://medium.com/@Zhuinden/simplified-fragment-navigation-using-a-custom-backstack-552e06961257).


Relevant code is also available in [the basic Fragment example](https://github.com/Zhuinden/simple-stack/tree/379f78cca361696a7a5a7f113c407c7ccfc31afb/simple-stack-example-basic-java-fragment/src/main/java/com/zhuinden/navigationexamplefrag).