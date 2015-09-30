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
<b>Content of response:</b>
<pre>
{
  "id" : "StringValue",
  "name" : "StringValue",
  "authorized" : {
    "key1" : BooleanValue,
    ....,
    "keyN" : BooleanValue
  },
  "preferences" : {
    "key1" : {
      "valueString" : "StringValue"
    },
	....
    "keyN" : {
      "valueList" : [ "StringValue", "StringValue", ... , "StringValue" ]
    }
  },
  "organizationalUnit" : {
    "id" : "StringValue",
    "name" : "StringValue"
  }
}
</pre>
</td></tr>
<tr><td valign=top>404 - Not Found</td><td>The session doesn't have any logged user.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with key used to seach the object
<tr><td valign=top>500 - Internal Server Error</td><td>The service had an exception.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
<tr><td valign=top>503 - Service Unavailable</td><td>JEM cluster is not available.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
</table>

### Login ###

Allows to login (by userid and password) to the JEM and sets the authenticated user to the current HTTP session.

<table>
<tr><td colspan=2><b>Request</b></td></tr>
<tr><td>URL</td><td>/user/login</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
<tr><td>Path parameters</td><td>none</td></tr>
<tr><td>Query parameters</td><td>none</td></tr>
<tr><td>Content-Type</td><td>application/json</td></tr>
<tr><td>Accept-Type</td><td>application/json</td></tr>
<tr><td valign=top>Body</td><td>Account of user.<br/>
<b>Content of request:</b>
<pre>
{
  "userId" : StringValue,
  "password" : StringValue
}
</pre>
</td></tr>
</table>

<table>
<tr><td colspan=2><b>Response</b></td></tr>
<tr><th nowrap>HTTP Status code</th><th>Description</th></tr>
<tr><td valign=top>200 - OK</td><td>Returns the logged user info.<br/>
<b>Content of response:</b>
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
<tr><td valign=top>401 - Unauthorized</td><td>The account of user is incorrect.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with key used to seach the object
<tr><td valign=top>500 - Internal Server Error</td><td>The service had an exception.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
<tr><td valign=top>503 - Service Unavailable</td><td>JEM cluster is not available.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
</table>

### Logoff ###

Allows to logoff from JEM and removing the authenticated user from the current HTTP session.

<table>
<tr><td colspan=2><b>Request</b></td></tr>
<tr><td>URL</td><td>/user/logoff</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
<tr><td>Path parameters</td><td>none</td></tr>
<tr><td>Query parameters</td><td>none</td></tr>
<tr><td>Content-Type</td><td>application/json</td></tr>
<tr><td>Accept-Type</td><td>text/plain</td></tr>
<tr><td valign=top>Body</td><td>none</td></tr>
</table>

<table>
<tr><td colspan=2><b>Response</b></td></tr>
<tr><th nowrap>HTTP Status code</th><th>Description</th></tr>
<tr><td valign=top>200 - OK</td><td>Returns <b>true</b> or <b>false</b> if it was able to logoff the user.<br/>
<b>Content of response:</b>
<pre>
BooleanValue
</pre>
</td></tr>
<tr><td valign=top>401 - Unauthorized</td><td>The account of user is incorrect.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with key used to seach the object
<tr><td valign=top>500 - Internal Server Error</td><td>The service had an exception.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with exception message
</td></tr>
<tr><td valign=top>503 - Service Unavailable</td><td>JEM cluster is not available.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with exception message
</td></tr>
</table>

### Logoff saving user preferences###

Allows to logoff from JEM, removing the authenticated user from the current HTTP session, saving the user preferences inside JEM.

<table>
<tr><td colspan=2><b>Request</b></td></tr>
<tr><td>URL</td><td>/user/logoffSavingPreferences</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
<tr><td>Path parameters</td><td>none</td></tr>
<tr><td>Query parameters</td><td>none</td></tr>
<tr><td>Content-Type</td><td>application/json</td></tr>
<tr><td>Accept-Type</td><td>text/plain</td></tr>
<tr><td valign=top>Body</td><td>Maps with user preferences<br/>
<b>Content of request:</b>
<pre>
{
    "key1" : {
      "valueString" : StringValue
    },
	....
    "keyN" : {
      "valueList" : [ StringValue, StringValue, ... , StringValue ]
    }
}
</pre>
</td></tr>
</table>

<table>
<tr><td colspan=2><b>Response</b></td></tr>
<tr><th nowrap>HTTP Status code</th><th>Description</th></tr>
<tr><td valign=top>200 - OK</td><td>Returns <b>true</b> or <b>false</b> if it was able to logoff the user.<br/>
<b>Content of response:</b>
<pre>
BooleanValue
</pre>
</td></tr>
<tr><td valign=top>401 - Unauthorized</td><td>The account of user is incorrect.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with key used to seach the object
<tr><td valign=top>500 - Internal Server Error</td><td>The service had an exception.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with exception message
</td></tr>
<tr><td valign=top>503 - Service Unavailable</td><td>JEM cluster is not available.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with exception message
</td></tr>
</table>

### Store user preferences###

Allows to store the user preferences inside JEM.

<table>
<tr><td colspan=2><b>Request</b></td></tr>
<tr><td>URL</td><td>/user/savePreferences</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
<tr><td>Path parameters</td><td>none</td></tr>
<tr><td>Query parameters</td><td>none</td></tr>
<tr><td>Content-Type</td><td>application/json</td></tr>
<tr><td>Accept-Type</td><td>text/plain</td></tr>
<tr><td valign=top>Body</td><td>Maps with user preferences<br/>
<b>Content of request:</b>
<pre>
{
    "key1" : {
      "valueString" : StringValue
    },
	....
    "keyN" : {
      "valueList" : [ StringValue, StringValue, ... , StringValue ]
    }
}
</pre>
</td></tr>
</table>

<table>
<tr><td colspan=2><b>Response</b></td></tr>
<tr><th nowrap>HTTP Status code</th><th>Description</th></tr>
<tr><td valign=top>200 - OK</td><td>Returns <b>true</b> or <b>false</b> if it was able to store the user preferences.<br/>
<b>Content of response:</b>
<pre>
BooleanValue
</pre>
</td></tr>
<tr><td valign=top>401 - Unauthorized</td><td>The account of user is incorrect.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with key used to seach the object
<tr><td valign=top>500 - Internal Server Error</td><td>The service had an exception.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with exception message
</td></tr>
<tr><td valign=top>503 - Service Unavailable</td><td>JEM cluster is not available.<br/>
<b>Content of response:</b>
<pre>
StringValue
</pre>
the body contains the message with exception message
</td></tr>
</table>

## JOBS ##

### Get list on jobs ###

Provides a list of jobs, searched on a specific queue.

<table>
<tr><td colspan=2><b>Request</b></td></tr>
<tr><td>URL</td><td>/jobs/list/{queue}?filter=StringValue</td></tr>
<tr><td>Method</td><td>GET</td></tr>
<tr><td>Path parameters</td><td><b>queue</b>: it's the queue where you want to search jobs. Allowed values are: input, running, output, routing</td></tr>
<tr><td>Query parameters</td><td><b>filter</td>: it's a string value which contains the filter to apply on queue to get the jobs. Default: "*"</tr>
<tr><td>Content-Type</td><td>application/json</td></tr>
<tr><td>Accept-Type</td><td>application/json</td></tr>
<tr><td valign=top>Body</td><td>none</td></tr>
</table>

<table>
<tr><td colspan=2><b>Response</b></td></tr>
<tr><th nowrap>HTTP Status code</th><th>Description</th></tr>
<tr><td valign=top>200 - OK</td><td>Returns a collection of jobs<br/>
<b>Content of response:</b>
<pre>
[ {
  "id" : "StringValue",
  "name" : "StringValue",
  "user" : "StringValue",
  "orgUnit" : "StringValue",
  "submittedTime" : LongValue,
  "startedTime" : LongValue,
  "endedTime" : LongValue,
  "jcl" : {
    "environment" : "StringValue",
    "domain" : "StringValue",
    "jobName" : "StringValue",
    "affinity" : "StringValue",
    "memory" : IntegerValue,
    "priority" : IntegerValue,
    "hold" : BooleanValue,
    "mode" : "StringValue",
    "type" : "StringValue"
  },
  "memberId" : "StringValue",
  "memberLabel" : "StringValue",
  "processId" : "StringValue",
  "result" : {
    "returnCode" : IntegerValue
  },
  "runningStatus" : IntegerValue,
  "routingInfo" : {
    "outputCommitted" : BooleanValue
  },
  "nowait" : true,
  "currentStep" : {
    "name" : "StringValue",
    "returnCode" : IntegerValue
  },
  "userSurrogated" : BooleanValue
}, 
.......
]
</pre>
</td></tr>
<tr><td valign=top>400 - bad Request</td><td>The queue is not correct.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the value of incorrect queue
<tr><td valign=top>500 - Internal Server Error</td><td>The service had an exception.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
<tr><td valign=top>503 - Service Unavailable</td><td>JEM cluster is not available.<br/>
<b>Content of response:</b>
<pre>
{ "value" : "StringValue" }
</pre>
<b>value</b> attribute contains the message with exception message
</td></tr>
</table>
