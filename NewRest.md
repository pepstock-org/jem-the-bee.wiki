### getUser ###

Provides the current user if logged on JEM by this http session.

<table>
<tr><td colspan=2><b>Request</b></td></tr>
<tr><td>URL</td><td>/user/get</td></tr>
<tr><td>Method</td><td>GET</td></tr>
<tr><td>Path parameters</td><td>none</td></tr>
<tr><td>Query parameters</td><td>none</td></tr>
<tr><td>Content-Type</td><td>application/json</td></tr>
<tr><td>Accept-Type</td><td>application/json</td></tr>
<tr><td>Body</td><td>none</td></tr>
</table>

<table>
<tr><td colspan=2><b>Response</b></td></tr>
<tr><th nowrap>HTTP Status code</th><th>Description</th></tr>
<tr><td valign=top>200 - OK</td><td>Returns the logged user info.<br/>
<pre>
{
  "id" : StringValue,
  "name" : StringValue,
  "authorized" : {
    "key1" : BooleanValue,
    ....,
    "keyN" : BooleanValue
  },
  "preferences" : {
    "key1" : {
      "valueString" : StringValue
    },
	....
    "keyN" : {
      "valueList" : [ StringValue, StringValue, ... , StringValue ]
    }
  },
  "organizationalUnit" : {
    "id" : StringValue,
    "name" : StringValue
  }
}
</pre>
</td></tr>
<tr><td valign=top>404 - Not Found</td><td>The session doesn't have any logged user.<br/>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with key used to seach the object
<tr><td valign=top>500 - Internal Server Error</td><td>The service had an exception.<br/>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
<tr><td valign=top>503 - Service Unavailable</td><td>JEM cluster is not available.<br/>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
</table>