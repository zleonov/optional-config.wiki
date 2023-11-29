# API Examples

### Instantiating `OptionalConfig`
An instance of `OptionalConfig` is immutable and thread-safe. It can be constructed by passing a `Config` object to the `OptionalConfig.from` method.

```Java
final Config config = ConfigFactory.load();
final OptionalConfig conf = OptionalConfig.from(config);
```

### Strict Mode
Strict mode determines how `null` values are handled. By default strict mode is set to `true` which means `null` values will throw exceptions (except for the explicit `getOptional` methods). When strict mode is set to `false`, `null` values are permissible in both property values and list elements. Since `OptionalConfig` instances are immutable, calling `setStrictMode` returns an immutable copy of the current `OptionalConfig`.

```Java
final OptionalConfig conf = OptionalConfig.from(config).setStrictMode(false);
```

### Path properties ###
Additionally Optional Config includes a handful of methods for properties referencing file system paths.
