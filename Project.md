Project Specs
=============
 * <table border="1" cellpadding="5" cellspacing="1">
 *  <tr>
 *      <th>Method</th><th>Property</th><th>{@link Config} result</th><th>Strict mode</th><th>OptionalConfig result</th>
 *  </tr>
 *  <tr>
 *      <td rowspan=
"6">getXXXX</td><td>Valid value</td><td>Returns the property value</td><td>On/Off</td><td>Returns the property value</td>
 *  </tr>
 *  <tr>
 *      <td rowspan="2">Null value</td><td rowspan="5">Exception</td><td>Off</td><td>Returns null</td>
 *  </tr>
 *  <tr>
 *      <td>On</td><td rowspan="4">Exception</td>
 *  </tr>
 *  <tr>
 *      <td>Invalid value</td><td rowspan="4">On/Off</td>
 *  </tr>
 *  <tr>
 *      <td>Missing property</td>
 *  </tr>
 *  <tr>
 *      <td>Missing value</td>
 *  </tr>
 *  <tr>
 *      <td rowspan=
"8">getXXXXList</td><td>Valid list (no null values)</td><td>Returns the list of values</td><td>Returns the list of values</td>
 *  </tr>
 *  <tr>
 *      <td>Valid list (contains null values)</td><td rowspan="7">Exception</td><td rowspan=
"2">Off</td><td>Returns the list of values (including nulls)</td>
 *  </tr>
 *  <tr>
 *      <td>Null list</td><td>Returns null</td>
 *  </tr>
 *  <tr>
 *      <td>Valid list (contains null values)</td><td rowspan="2">On</td><td rowspan="5">Exception</td>
 *  </tr>
 *  <tr>
 *      <td>Null list</td>
 *  </tr>
 *  <tr>
 *      <td>Invalid list</td><td rowspan="11">On/Off</td>
 *  </tr>
 *  <tr>
 *      <td>Missing property</td>
 *  </tr>
 *  <tr>
 *      <td>Missing value</td>
 *  </tr>
 *  <tr>
 *      <td rowspan="5">getOptionalXXXX</td><td>Valid value</td><td rowspan=
"12">N/A</td><td>Returns an {@code Optional} containing the value</td>
 *  </tr>
 *  <tr>
 *      <td>Null value</td><td rowspan="2">Returns {@link Optional#empty()}</td>
 *  </tr>
 *  <tr>
 *      <td>Missing property</td>
 *  </tr>
 *  <tr>
 *      <td>Invalid value</td><td rowspan="2">Exception</td>
 *  </tr>
 *  <tr>
 *      <td>Missing value</td>
 *  </tr>  
 *  <tr>
 *      <td rowspan=
"7">getOptionalXXXXList</td><td>Valid list (no null values)</td><td>Returns an Optional containing the list of values</td>
 *  </tr>
 *  <tr>
 *      <td>Null list</td><td rowspan="2">Returns {@link Optional#empty()}</td>
 *  </tr>
 *  <tr>
 *      <td>Missing property</td>
 *  </tr>
 *  <tr>
 *      <td rowspan=
"2">Valid list (contains null values)</td><td>Off</td><td>Returns an Optional containing the list of values (including nulls)</td>
 *  </tr>
 *  <tr>
 *      <td>On</td><td rowspan="3">Exception</td>
 *  </tr>
 *  <tr>
 *      <td>Invalid list</td><td rowspan="2">On/Off</td>
 *  </tr>
 *  <tr>
 *      <td>Missing value</td>
 *  </tr>
 * </table>