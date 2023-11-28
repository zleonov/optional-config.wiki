Project Specs
=============

 * The table below compares and contrasts this class to the Config class from Typesafe Config:
 * <p>
 * <pre>
 * <table border="1" cellpadding="5" cellspacing="1">
<tr>
    <th>Method</th><th>Property value</th><th>Config result</th><th>Strict mode</th><th>OptionalConfig result</th>
</tr>
<tr>
    <td rowspan="6">getXXXX</td><td>Valid value</td><td>Returns the property value</td><td>On/Off</td><td>Returns the property value</td>
</tr>
<tr>
    <td>Null value</td><td>Exception</td><td>Off</td><td>Returns null</td>
</tr>
<tr>
    <td>Null value</td><td>Exception</td><td>On</td><td>Exception</td>
</tr>
<tr>
    <td>Invalid value</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>Missing property</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>Missing value</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td rowspan="8">getXXXXList</td><td>Valid list (no null values)</td><td>Returns the list of values</td><td>On/Off</td><td>Returns the list of values</td>
</tr>
<tr>
    <td>Valid list (contains null values)</td><td>Exception</td><td>Off</td><td>Returns the list of values (including nulls)</td>
</tr>
<tr>
    <td>Valid list (contains null values)</td><td>Exception</td><td>On</td><td>Exception</td>
</tr>
<tr>
    <td>Null list</td><td>Exception</td><td>Off</td><td>Returns null</td>
</tr>
<tr>
    <td>Null list</td><td>Exception</td><td>On</td><td>Exception</td>
</tr>
<tr>
    <td>Invalid list</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>Missing property</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>Missing value</td><td>Exception</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td rowspan="5">getOptionalXXXX</td><td>Valid value</td><td>N/A</td><td>On/Off</td><td>Returns an {@code Optional containing the value</td>
</tr>
<tr>
    <td>Null value</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
    <td>Missing property</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
    <td>Invalid value</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>Missing value</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>  
<tr>
    <td rowspan="7">getOptionalXXXXList</td><td>Valid list (no null values)</td><td>N/A</td><td>On/Off</td><td>Returns an Optional containing the list of values</td>
</tr>
<tr>
    <td>Valid list (contains null values)</td><td>N/A</td><td>Off</td><td>Returns an Optional containing the list of values (including nulls)</td>
</tr>
<tr>
    <td>Valid list (contains null values)</td><td>N/A</td><td>On</td><td>Exception</td>
</tr>
<tr>
    <td>Null list</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
    <td>Missing property</td><td>N/A</td><td>On/Off</td><td>Returns Optional.empty()</td>
</tr>
<tr>
    <td>Invalid list</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>
<tr>
    <td>Missing value</td><td>N/A</td><td>On/Off</td><td>Exception</td>
</tr>
 * </table>