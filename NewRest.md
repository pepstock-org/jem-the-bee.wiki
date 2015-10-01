### getUser ###

Provides the current user if logged on JEM by this http session.

###### Request ######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/user/get`|
|Method|GET|
|Path|none|
|Query|none|
|Content-Type|application/json|
|Accept-Type|application/json|
|[Overview](Body)|none|

###### Response ######

|Status code|Description|
|:----------|:----------| 
|200|OK -Returns the logged user info|
|404|Not Found - The session doesn't have any logged user.|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

### Login ###

Allows to login (by userid and password) to the JEM and sets the authenticated user to the current HTTP session.

###### Request ######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/user/login`|
|Method|PUT|
|Path|none|
|Query|none|
|Content-Type|application/json|
|Accept-Type|application/json|
|Body|The account information. See here the format|

###### Response ######
|Status code|Description|
|:----------|:----------| 
|200|OK -Returns the logged user info|
|401|Unauthorized - The account of user is incorrect|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available|

### Logoff ###

Allows to logoff from JEM and removing the authenticated user from the current HTTP session.

###### Request ######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/user/logoff`|
|Method|DELETE|
|Path|none|
|Query|none|
|Content-Type|application/json|
|Accept-Type|text/plain|
|Body|none|

###### Response ######
|Status code|Description|
|:----------|:----------| 
|200|OK -Returns the logged user info|
|401|Unauthorized - The account of user is incorrect|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available|