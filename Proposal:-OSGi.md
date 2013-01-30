https://hibernate.onjira.com/browse/HHH-7527
HHH-7527 (and sub-tasks) will address Hibernate ORM in OSGi environments.

# Use Cases

1. Enterprise OSGi.  The OSGi container/runtime is in charge of aggregating all of the Bundles' persistence units into a single unit.  That persistence unit is give to hibernate-entitymanager's BundleActivator.  The container/runtime is also in charge of creating and managing the EntityManagerFactory.
2. Users' Bundles create and manage their own JPA EntityManagerFactory, using packages exported by the hibernate-entitymanager Bundle.
3. Users' Bundles create and manage their own SessionFactory, using packages exported by the hibernate-core Bundle.  hibernate-entitymanager can be uninstalled entirely.

HHH-7527 will initially address #1.  