# What can you do with Simple-Stack? How?

While Simple-Stack provides the `DefaultStateChanger`, that doesn't mean you can't customize your very own lifecycle as you see fit. In fact, you **should** tailor your navigation to your needs!

Though generally, you just need to be able to restore the view for the given top key, at the state where it initially was.

In an ideal world, for that, the following would be enough:

``` java
Navigator.install(this, root, HistoryBuilder.single(FirstKey.create()));
```

There are some tricky things however, which were always tricky either with fragments, or with any other solution. For these use-cases, sample project is provided.

- "Target views", as in communicating between custom viewgroups: [MVP example's `MessageQueue`](https://github.com/Zhuinden/simple-stack/tree/master/simple-stack-example-mvp)

- Hierarchical navigation and nested backstacks (relies on scoped services): [`nested-stack` example](https://github.com/Zhuinden/simple-stack/tree/master/simple-stack-example-nestedstack)

- Master-detail layouts (with views or with fragments): [`master-detail` example](https://github.com/Zhuinden/simple-stack/tree/master/simple-stack-flow-masterdetail)

- Setting up scoped services that survive configuration change, but are torn down on back navigation (or asymmetric navigation where the key is removed!): [`services` example](https://github.com/Zhuinden/simple-stack/tree/master/simple-stack-example-services) and [`nested-stack` example](https://github.com/Zhuinden/simple-stack/tree/master/simple-stack-example-nestedstack)