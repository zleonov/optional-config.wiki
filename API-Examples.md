# API Examples

### Instantiating `OptionalConfig`
An instance of `OptionalConfig` is immutable and thread-safe. It can be constructed by passing a `Config` object to the `OptionalConfig.from` method.

```Java
final Config config = ConfigFactory.load();
final OptionalConfig conf = OptionalConfig.from(config);
```

### Strict Mode
Strict mode determines how `null` values are handled. By default strict mode is set to `true` which means `null` values will result in exceptions (except for the explicit `getOptional` methods). When strict mode is set to `false`, `null` values are permissible in both property values and list elements. Since `OptionalConfig` instances are immutable, calling `setStrictMode` returns an immutable copy of the current `OptionalConfig`.

```Java
final OptionalConfig conf = OptionalConfig.from(config).setStrictMode(false);
```

Refer to the [[specifications|Home#specifications]] for more details.

### Additional functionality
 <table>
  <tr>
      <th>Method</th><th>Functionality</th>
  </tr>
  <tr>
      <td>getShort(String)</td>
      <td rowspan="4">Offering methods which operate on properties referencing Short values (for completeness). These methods behave similarly to their Integer and Long counterparts.</td>
  </tr>
  <tr>
      <td>getOptionalShort(String)</td>
  </tr>
  <tr>
      <td>getShortList(String)</td>
  </tr>
  <tr>
      <td>getOptionalShortList(String)</td>
  </tr>
  <tr>
      <td>getPath(String)</td><td rowspan="4">Offering methods which operate on properties referencing `Path` values. A valid `java.nio.file.Path` may refer to an existing file or a directory or may not exist on the filesystem.</td>
  </tr>
  <tr>
      <td>getOptionalPath(String)</td>
  </tr>
  <tr>
      <td>getPathList(String)</td>
  </tr>
  <tr>
      <td>getOptionalPathList(String)</td>
  </tr>
  <tr>
      <td>getFile(String, LinkOption...)</td><td rowspan="4">Offering methods which operate on properties referencing existing file paths. These methods will throw exceptions if the referenced files do not exist on the filesystem.</td>
  </tr>
  <tr>
      <td>getOptionalFile(String, LinkOption...)</td>
  </tr>
  <tr>
      <td>getFileList(String, LinkOption...)</td>
  </tr>
  <tr>
      <td>getOptionalFileList(String, LinkOption...)</td>
  </tr>
  <tr>
      <td>getDirectory(String, LinkOption...)</td><td rowspan="4">Offering methods which operate on properties referencing existing directories. These methods will throw exceptions if the referenced directories do not exist on the filesystem.</td>
  </tr>
  <tr>
      <td>getOptionalDirectory(String, LinkOption...)</td>
  </tr>
  <tr>
      <td>getDirectoryList(String, LinkOption...)</td>
  </tr>
  <tr>
      <td>getOptionalDirectoryList(String, LinkOption...)</td>
  </tr>  
 </table>
