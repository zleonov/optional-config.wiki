Overview
========
Typesafe Config is one of the more popular configuration libraries for JVM languages. The authors of Typesafe Config take an opinionated view on the handling of [default properties](https://github.com/lightbend/config#how-to-handle-defaults):

<pre><i>Many other configuration APIs allow you to provide a default to the getter methods, like this:

    boolean getBoolean(String path, boolean fallback)

Here, if the path has no setting, the fallback would be returned. An API could also return null for unset values, 
so you would check for null:

    // returns null on unset, check for null and fall back
    Boolean getBoolean(String path)

The methods on the Config interface do NOT do this, for two major reasons:

    1. If you use a config setting in two places, the default fallback value gets cut-and-pasted
       and typically out of sync. This can result in Very Evil Bugs.
    2. If the getter returns null (or None, in Scala) then every time you get a setting you have
       to write handling code for null/None and that code will almost always just throw an exception.
       Perhaps more commonly, people forget to check for null at all, so missing settings result
       in NullPointerException.
</i></pre>

While this is generally applicable to _default_ values, it does not address scenarios where properties have no defaults and are inherently _optional_.

For instance, consider a directory copy utility capable of filtering on file extensions. The utility would be expected to transfer all files indiscriminately if no file extensions are specified. Without native capability to handle optional properties, developers would have to resort to writing cumbersome boilerplate code or use special placeholder value to indicate _no filter_.

See issues [186](https://github.com/lightbend/config/issues/282), [282](https://github.com/lightbend/config/issues/282), [286](https://github.com/lightbend/config/issues/286), [110](https://github.com/lightbend/config/issues/110), [440](https://github.com/lightbend/config/issues/440) for historical discussion.

This project is a companion to Typesafe Config, allowing users a more convenient way to handle _optional_ properties and providing a number of additional enhancements.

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