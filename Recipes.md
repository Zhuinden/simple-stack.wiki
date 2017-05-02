# What can you do with Simple-Stack?

While Simple-Stack provides the `DefaultStateChanger`, that doesn't mean you can't customize your very own lifecycle as you see fit.

Generally you just need to be able to restore the view for the given top key, at the state where it initially was.

There are some tricky things however, which were always tricky either with fragments, or with any other solution. For these use-cases, sample project is provided.

- "Target views", as in communicating between custom viewgroups: MVP example's `MessageQueue`

- Hierarchical navigation and nested backstacks (relies on scoped services): `nested-stack` example

- Master-detail layouts (with views or with fragments): `master-detail` example

- Setting up scoped services that survive configuration change, but are torn down on back navigation (or asymmetric navigation where the key is removed!): `services` example and `nested-stack` example