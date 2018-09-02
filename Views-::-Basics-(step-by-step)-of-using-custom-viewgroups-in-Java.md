If you're just starting out, and you **aren't** trying to use the library as a simplified backstack for Fragments, then in order to create a view-based setup, using the `DefaultStateChanger` and `Navigator` is the easiest way to start out with.

Here is a step-by-step guide to using views.

# Steps

## Creating a custom viewgroup 

To create a custom viewgroup, you need to create a layout file as you generally do, for example `layout/hello_world_view.xml`.

``` xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <TextView
        android:id="@+id/hello_world_text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/hello_world"
        android:layout_centerInParent="true" />
</RelativeLayout>
```

But you also create a corresponding class for it that extends your root viewgroup:

``` java
public class HelloWorldView extends RelativeLayout {
    public HelloWorldView(@NonNull Context context) {
        super(context);
        init(context);
    }

    public HelloWorldView(@NonNull Context context, @Nullable AttributeSet attrs) {
        super(context, attrs);
        init(context);
    }

    public HelloWorldView(@NonNull Context context, @Nullable AttributeSet attrs, @AttrRes int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        init(context);
    }

    @TargetApi(21)
    public HelloWorldView(@NonNull Context context, @Nullable AttributeSet attrs, @AttrRes int defStyleAttr, @StyleRes int defStyleRes) {
        super(context, attrs, defStyleAttr, defStyleRes);
        init(context);
    }

    private void init(Context context) {
        if(!isInEditMode()) {
            // ... get key, inject from dagger component, etc.
        }
    }

    @BindView(R.id.hello_world_text)
    TextView helloWorld;

    @Override
    protected void onFinishInflate() {
        super.onFinishInflate();
        ButterKnife.bind(this);
    }

    @Override
    protected void onAttachedToWindow() {
        super.onAttachedToWindow();
        // ... attach to presenter, etc.
    }

    @Override
    protected void onDetachedFromWindow() {
        // ... detach from presenter, etc.
        super.onDetachedFromWindow();
    }
}
```

And most importantly, once you've created this custom viewgroup, you want to replace the root in your layout XML file.

``` xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
```

to

``` xml
<your.packages.HelloWorldView xmlns:android="http://schemas.android.com/apk/res/android"
   ...>
</your.packages.HelloWorldView>
```

This means when your layout XML is inflated, it'll create *your* custom viewgroup, where you can handle its views' events.

## Creating a key, and associating it with a custom viewgroup

### Creating a key

Keys are immutable value objects that represent your state in your application (where you are and where you've been).

Generally this should be Parcelable (or a `KeyParceler` must be specified to make it be Parcelable).

If you use `simple-stack` in Java, then your keys will typically look somewhat like this:

``` java
@AutoValue
public abstract class HelloWorldKey extends BaseKey {
    public static HelloWorldKey create() {
        return new AutoValue_HelloWorldKey();
    }

    @Override
    public int title() {
        return R.string.hello_world_title;
    }

    @Override
    public int layout() {
        return R.layout.hello_world_view;
    }
}
```

Where `BaseKey` is

``` java
public abstract class BaseKey implements StateKey, Parcelable {
    @Override
    public ViewChangeHandler viewChangeHandler() {
        return new SegueViewChangeHandler();
    }

    @StringRes
    public abstract int title();
}
```

### Setting up auto-value and PaperParcel

For `AutoValue` to work, you need to add it as a `compileOnly` and `annotationProcessor` dependency. We'll also add `PaperParcel` to automatically generate create immutable value objects that are Parcelable. 

(Note, in Kotlin, you can use `@Parcelize data class` instead of PaperParcel/AutoValue).

``` groovy
dependencies {
    ....
    compileOnly "com.google.auto.value:auto-value:1.4.1"
    annotationProcessor "com.google.auto.value:auto-value:1.4.1"
    implementation 'nz.bradcampbell:paperparcel:2.0.4'
    annotationProcessor 'nz.bradcampbell:paperparcel-compiler:2.0.4'
}
```

Then it'll just work!

For additional parameters in the key, you just for example want to add a `public abstract String param();` method, as you normally would with auto-value.

### Accessing a key inside a custom viewgroup

Considering you generally add additional parameters needed by your view to the key (think of it like a typed Intent), the `DefaultStateChanger` inflates the view using `stateChange.createContext()` (which creates a `KeyContextWrapper`) as its context, which allows you to use `Backstack.getKey(context)` to obtain the key.

For example,

``` java
public class HelloWorldView extends RelativeLayout {
    // ...
   
    HelloWorldKey helloWorldKey;

    private void init(Context context) {
        if(!isInEditMode()) {
            helloWorldKey = Backstack.getKey(context);
        }
    }
```

# Installing the navigator for handling backstack

In your Activity, you generally want to do the following, or something similar:

``` java
public class MainActivity
        extends AppCompatActivity
        implements StateChanger {
    @BindView(R.id.root)
    RelativeLayout root;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ButterKnife.bind(this);

        Navigator.configure()
                .setStateChanger(DefaultStateChanger.configure()
                        .setExternalStateChanger(this)
                        .create(this, root))
                .install(this, root, History.single(HelloWorldKey.create()));
    }
    
    @Override
    public void handleStateChange(StateChange stateChange, StateChanger.Callback completionCallback) {
        if(stateChange.topNewState().equals(stateChange.topPreviousState())) {
            completionCallback.stateChangeComplete();
            return;
        }
        BaseKey key = stateChange.topNewState();
        setTitle(key.title());
        completionCallback.stateChangeComplete();
    }
}
```

# Navigation

## Navigating between screens with Navigator

If you're using Navigator, then you can easily access the backstack with `Navigator.getBackstack(context)`.

``` java
    @OnClick(R.id.hello_button)
    public void onButtonClicked(View view) {
        Navigator.getBackstack(view.getContext()).goTo(OtherKey.create());
    }
```

## Navigating if you're NOT using Navigator

If you're **NOT** using Navigator, then you'd need to pass the `Backstack` instance, for which I generally use the `getSystemService()` trick, but in single-Activity setups a singleton `BackstackHolder` you inject is also reasonable.

In fact, in a real app, we're passing the Activity itself via the `getSystemService()` trick:

``` java
    // mainActivity
    public static final String TAG = "MainActivity";

    public static MainActivity get(Context context) {
        // noinspection ResourceType
        return (MainActivity) context.getSystemService(TAG);
    }

    public void goToChild(Key key) {
        backstackDelegate.getBackstack().goTo(key); // <-- for example, for fragments
    }
```

and

``` java
    @OnClick(R.id.some_button)
    void onSomeButtonClicked(View view) {
        MainActivity.get(getContext()).goToChild(SomeKey.create());
    }
```

# Persisting the state of a custom viewgroup

By default you can only use `Parcelable onSaveInstanceState()` in a custom viewgroup. [That's tricky to do](https://stackoverflow.com/a/3542895/2413303), so `DefaultStateChanger` also calls `toBundle()` and `fromBundle()` methods if your custom viewgroup implements `Bundleable`.

``` java
public class HelloWorldView extends RelativeLayout implements Bundleable {
    // ...

    @Override
    public StateBundle toBundle() {
        StateBundle stateBundle = new StateBundle(); 
        // persist
        return stateBundle;
    }

    @Override
    public void fromBundle(StateBundle stateBundle) {
        if(stateBundle != null) {
            // restore
        }
    }
```

Another option is to store the View's state inside ScopedServices, and have the registered service handle the state persistence by implementing `Bundleable`.