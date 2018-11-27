Since Simple-Stack 1.11.0, it is possible to define `ScopedServices`, that act as configuration for what services should exist in a given scope.

# Defining scopes with ScopeKey

The way scoping works in Simple-Stack is that if a given key exists within the navigation history, then if it implements `ScopeKey`, its associated scope will be automatically created. To determine the services that are to be bound to this scope, `bindServices(ServiceBinder)` is called (in ScopedServices).

# Setting the scoped services

Assuming the following class exists:

    public class ServiceProvider implements ScopedServices {
        ...
    }

You can set scoped services on BackstackManager, Navigator, or BackstackDelegate. It depends on which one you are using.

    backstackDelegate.setScopedServices(this /* activity */, new ServiceProvider());
    backstackDelegate.onCreate(...)

or

    Navigator.configure() 
             .setScopedServices(new ServiceProvider())
             .install(...);

or

    backstackManager.setScopedServices(new ServiceProvider());
    backstackManager.setup(...)

# Service lifecycle

The binder is called only if the scope does not exist yet, so services for a given scope tag are only bound once.

The services are destroyed when there are no more keys with the associated scope tag found in the new history.

To be notified of when the service is created (and restored), and destroyed, it is possible to implement `ScopedServices.Scoped`.

To be notified of when the service's scope becomes the topmost scope (or stops being the topmost scope), it is possible to implement `ScopedServices.Activated`.

To automatically persist/restore the state of a service to `StateBundle` to survive across process death, the service can implement `Bundleable`. (Yes, its state *will* be persisted/restored automatically.)

# Service lookup

To find a service, we must find it by the service tag that it was registered with.

    MyService service = Navigator.lookupService(context, serviceTag);

or

    MyService service = backstackDelegate.lookupService(context, serviceTag);

When using the `lookupService` method, Simple-Stack assumes a parent-child hierarchy across all scopes that exist within the navigation history. This means that you can find the service on a given scope tag even if it was bound for a previous scope. This allows sharing data across screens without having to parcel them (however, it is recommended to use an observable holder, like BehaviorRelay or LiveData).

# More info

For a more detailed explanation on how implicit scope parents and explicit scope parents work (and the order of scopes that are accessed during a service lookup), check out my answer [**here**](https://github.com/Zhuinden/simple-stack/issues/116#issuecomment-431322225).