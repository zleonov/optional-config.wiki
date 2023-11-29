# API Examples
This document is a short introduction into the basic use cases of Optional Config. It assumes basic familiarity with [Typesafe Config](https://github.com/lightbend/config).

### Sample configuration
Consider the following simple configuration that defines properties related to an SQL database. Let's assume it is stored in `application.conf` on the classpath:
```
database {
    host = "jdbc:mysql://localhost" // required
    name = mysql                    // required
    port = 3306                     // optional
    username = admin                // required
    password = Password123          // required
    timeout = null                  // optional
}
```

### Getting started
An instance of `OptionalConfig` can be constructed by passing a `Config` object to the `OptionalConfig.from` method:
```Java
final Config config = ConfigFactory.load();
final OptionalConfig conf = OptionalConfig.from(config);
```

### Accessing properties
Assuming we have some constant fields for our optional properties:
```java
private static final long CONNECT_TIMEOUT = 60000;
private static final int  DEFAULT_PORT    = 3306;
```
We can now use the `OptionalConfig` class created in the last step to query the values for the stored configuration properties:
```java
// Required
final String host     = conf.getString("database.host");
final String database = conf.getString("database.name");
final String username = conf.getString("database.username");
final String password = conf.getString("database.password");

// Optional
final int    port           = conf.getOptionalInteger("database.port").orElse(DEFAULT_PORT);
final long   connectTimeout = conf.getOptionalLong("database.timeout").orElse(CONNECT_TIMEOUT);
```

### Strict mode
Strict mode determines how `null` values are handled. By default strict mode is set to `true` which means `null` values will result in exceptions (except for the explicit `getOptional` methods). When strict mode is set to `false`, `null` values are permissible in both property values and list elements. Since `OptionalConfig` instances are immutable, calling `setStrictMode` returns an immutable copy of the current `OptionalConfig` with the specified strict mode setting.

```Java
final OptionalConfig conf = OptionalConfig.from(config).setStrictMode(false);
System.out.println(conf.getString("database.timeout")); // prints null
```

Refer to the project [[specifications|Home#specifications]] for more details.
### Additional functionality
| Method                                                                                                                                                                                       | Functionality                                                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| getShort(String)<br />getOptionalShort(String)<br />getShortList(String)<br />getOptionalShortList(String)                                                                                   | Offering methods which operate on properties referencing Short values (for completeness). These methods behave similarly to their Integer and Long counterparts.                      |
| getPath(String)<br />getOptionalPath(String)<br />getPathList(String)<br />getOptionalPathList(String)                                                                                       | Offering methods which operate on properties referencing `Path` values. A valid `java.nio.file.Path` may refer to an existing file or a directory or may not exist on the filesystem. |
| getFile(String, LinkOption...)<br />getOptionalFile(String, LinkOption...)<br />getFileList(String, LinkOption...)<br />getOptionalFileList(String, LinkOption...)                           | Offering methods which operate on properties referencing existing file paths. These methods will throw exceptions if the referenced files do not exist on the filesystem.             |
| getDirectory(String, LinkOption...)<br />getOptionalDirectory(String, LinkOption...)<br />getDirectoryList(String, LinkOption...)<br /><br />getOptionalDirectoryList(String, LinkOption...) | Offering methods which operate on properties referencing existing directories. These methods will throw exceptions if the referenced directories do not exist on the filesystem.      |