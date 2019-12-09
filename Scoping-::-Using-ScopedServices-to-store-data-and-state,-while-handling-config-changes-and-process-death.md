Since Simple-Stack 1.11.0, it is possible to define `ScopedServices`, that act as configuration for what services should exist in a given scope.

# Defining scopes with ScopeKey

The way scoping works in Simple-Stack is that if a given key exists within the navigation history, then if it implements `ScopeKey`, its associated scope will be automatically created. To determine the services that are to be bound to this scope, `bindServices(ServiceBinder)` is called (in ScopedServices).

# Setting the scoped services

Assuming the following class exists:

``` java
public class ServiceProvider implements ScopedServices {
    ...
}
```

You can set scoped services on BackstackManager, Navigator, or BackstackDelegate. It depends on which one you are using.

``` java
backstackDelegate.setScopedServices(this /* activity */, new ScopeConfiguration());
backstackDelegate.onCreate(...)
```

or

``` java
Navigator.configure() 
         .setScopedServices(new ScopeConfiguration())
         .install(...);
```

or

``` java
backstack.setScopedServices(new ScopeConfiguration());
backstack.setup(...)
```

# Service lifecycle

The binder is called only if the scope does not exist yet, so services for a given scope tag are only bound once.

The services are destroyed when there are no more keys with the associated scope tag found in the new history.

To be notified of when the service is created (and restored), and destroyed, it is possible to implement `ScopedServices.Registered`.

To be notified of when the service's scope becomes the topmost scope (or stops being the topmost scope), it is possible to implement `ScopedServices.Activated`.

To automatically persist/restore the state of a service to `StateBundle` to survive across process death, the service can implement `Bundleable`. (Yes, its state *will* be persisted/restored automatically.)

# Service lookup

To find a service, we must find it by the service tag that it was registered with.

``` java
MyService service = Navigator.lookupService(context, serviceTag);
```

or

``` java
MyService service = backstackDelegate.lookupService(context, serviceTag);
```

or

``` java
MyService service = backstack.lookupService(context, serviceTag);
```



When using the `lookupService` method, Simple-Stack assumes a parent-child hierarchy across all scopes that exist within the navigation history. This means that you can find the service on a given scope tag even if it was bound for a previous scope. This allows sharing data across screens without having to parcel them (however, it is recommended to use an observable holder, like BehaviorRelay or LiveData).

# What service lookup actually does


The test in

``` java
        /*
         *                    PARENT0
         *            PARENT1
         *     PARENT2       PARENT3         PARENT4
         *   CHILD1 CHILD2    CHILD3     CHILD4   CHILD5
         */
        backstackManager.setup(
                History.of(
                        new ChildKey("C1", History.of("P0", "P1", "P2")),
                        new ChildKey("C2", History.of("P0", "P1", "P2")),
                        new ChildKey("C3", History.of("P0", "P1", "P3")),
                        new ChildKey("C4", History.of("P0", "P4")),
                        new ChildKey("C5", History.of("P0", "P4"))
                )
        );
```

is testing the following setup:

![flow-test dot](https://user-images.githubusercontent.com/11718392/47214206-889b3780-d39d-11e8-84ec-8b8f371c33e7.png)

**Note:**

- `red` arrows show `implicit scopes`, created if the given key in the history is a `ScopeKey`

- `black` arrows represent `explicit scopes`, created if the given key in history is a `ScopeKey.Child`, and describes its parents with a `List<String>`

In which a traversal from the active-most scope (CHILD5) is the following order:

```
CHILD5 -> PARENT4 -> CHILD4 -> CHILD3 -> PARENT3 -> PARENT1 -> PARENT0 -> CHILD2 -> PARENT2 -> CHILD1
```

Because lookup prefers explicit parents, but it eventually goes to implicit parents, their explicit parents, then next implicit, and so on; but it doesn't check the same scope tag twice.