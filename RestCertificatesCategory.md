## Certificates services category ##

The certificates services give you capabilities to manage the certificates of single user who can access to JEM cluster when is configured by Socket Interceptor.

### Getting certificates ###

Provides a collection of certificates, already published.

###### Request ######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/certificates/get?filter=`|
|Method|GET|
|Path|none|
|Query|**filter** parameter is optional and contains a wildcard string to filter the resource name to search. Default is *|
|Content-Type|application/json|
|Accept-Type|application/json|
|Body|none|

###### Response ######

|Status code|Description|
|:----------|:----------| 
|[200](#certificates)|OK - Returns a list of certificate entries in JEM|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

### Adding a new certificate and user ###

You can upload a certificate and relate it to a user by its alias.

###### Request ######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/certificates/add/{alias}`|
|Method|POST|
|Path|**alias** parameter is mandatory and contains the userid of user to relate to the ceertificate.|
|Query|none|
|Content-Type|application/octet-stream|
|Accept-Type|text/plain|
|Body|a bytes array which is the content of certificate|

###### Response ######

|Status code|Description|
|:----------|:----------| 
|200|OK - Returns true if it was able to add the certificate, otherwise false.<br>The TEXT format is:<br>`"true"` or `"false"`|
|204|No Content - the request doesn't contain any content|
|400|Bad Request - the alias is not correct or missing|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

### Removing a certificate ###

You can remove a certificate by its alias.

###### Request ######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/certificates/remove/{alias}`|
|Method|POST|
|Path|**alias** parameter is mandatory and contains the userid of user to relate to the ceertificate.|
|Query|none|
|Content-Type|application/json|
|Accept-Type|text/plain|
|Body|none|

###### Response ######

|Status code|Description|
|:----------|:----------| 
|200|OK - Returns true if it was able to remove the certificate, otherwise false.<br>The TEXT format is:<br>`"true"` or `"false"`|
|400|Bad Request - the alias is not correct or missing|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|


### Body format

This section described the JSON format of the BODY parameters to use in the requests and the BODY responses.

###### Certificates

It's a collection of [certificates](#certificate) information:

```json
[ cert1,..., certN]
``` 

###### Certificate

A certificate is described by the following JSON format:

```json
{
  "alias" : "alias name",
  "issuer" : "C=http, ST=jem, L=pepstock, O=org, CN=cn",
  "subject" : "C=http, ST=jem, L=pepstock, O=org, CN=cn",
  "notBefore" : timestamp in UTC format (Long),
  "notAfter" : timestamp in UTC format (Long)
}
``` 
