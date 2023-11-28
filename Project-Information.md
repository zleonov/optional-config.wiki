Requirements
============
- Create `getOptionalXXXX` and `getOptionalXXXXList` methods analogous to their `getXXXX` and `getXXXXList` counterparts
- Handle missing properties
- Handle `null` values (including in lists)
- Raise identical exceptions as Typesafe Config
- No dependencies (other than Typesafe Config)
- Java 8 compatible

Specifications
==============

The table below compares and contrasts this class to the Config class from Typesafe Config:

<table>
<tr>
    <th>Method</th><th>Property value</th><th>Config result</th><th>Strict mode</th><th>OptionalConfig result</th>
</tr>
<tr>
    <td>getXXXX</td><td>Valid value</td><td>Returns the property value</td><td>On/Off</td><td>Returns the property value</td>
</tr>
<tr>
    <td>getXXXX</td><td>Null value</td><td>Exception</td><td>Off</td><td>Returns null</td>
</tr>
<tr>
    <td>getXXXX</td><td>Null value</td><td>Exception</td><td>On</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXX</td><td>Invalid value</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXX</td><td>Missing property</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXX</td><td>Missing value</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Valid list (no null values)</td><td>Returns the list of values</td><td>On/Off</td><td>Returns the list of values</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Valid list (contains null values)</td><td>Exception</td><td>Off</td><td>Returns the list of values (including nulls)</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Valid list (contains null values)</td><td>Exception</td><td>On</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Null list</td><td>Exception</td><td>Off</td><td>Returns null</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Null list</td><td>Exception</td><td>On</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Invalid list</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Missing property</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getXXXXList</td><td>Missing value</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getOptionalXXXX</td><td>Valid value</td><td>N/A</td><td>On/Off</td><td>Returns an {@code Optional containing the value</td>
</tr>
<tr>
    <td>getOptionalXXXX</td><td>Null value</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
    <td>getOptionalXXXX</td><td>Missing property</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
    <td>getOptionalXXXX</td><td>Invalid value</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getOptionalXXXX</td><td>Missing value</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>getOptionalXXXXList</td><td>Valid list (no null values)</td><td>N/A</td><td>On/Off</td><td>Returns an Optional containing the list of values</td>
</tr>
<tr>
     <td>getOptionalXXXXList</td><td>Valid list (contains null values)</td><td>N/A</td><td>Off</td><td>Returns an Optional containing the list of values (including nulls)</td>
</tr>
<tr>
     <td>getOptionalXXXXList</td><td>Valid list (contains null values)</td><td>N/A</td><td>On</td><td>Exception</td>
</tr>
<tr>
     <td>getOptionalXXXXList</td><td>Null list</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
     <td>getOptionalXXXXList</td><td>Missing property</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
     <td>getOptionalXXXXList</td><td>Invalid list</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
     <td>getOptionalXXXXList</td><td>Missing value</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>
</table>

Additional functionality
========================
 <table>
  <tr>
      <th>Method</th><th>Functionality</th>
  </tr>
  <tr>
      <td>getShort(String)</td><td rowspan="4">Offering methods which operate on properties referencing Short values (for completeness).</td>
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
      <td>getPath(String)</td><td rowspan="4">Offering methods which operate on properties referencing Path values.</td>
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
      <td>getFile(String, LinkOption...)</td><td rowspan="4">Offering methods which operate on properties referencing existing file paths.</td>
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
      <td>getDirectory(String, LinkOption...)</td><td rowspan="4">Offering methods which operate on properties referencing existing directories.</td>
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
