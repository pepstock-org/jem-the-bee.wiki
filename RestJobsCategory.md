## Jobs services category ##

The jobs services give you the capability to have all information about jobs and their status and act on them.

###Getting jobs###

Provides a collection of jobs by a filter, currently located a specific queue.

######Request######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/jobs/list/{queue}`|
|Method|GET|
|Path|**queue** parameter is mandatory and defined on which queue you are seaching the jobs.<br> The valid values could be **input**, **running**, **output**, **routing**,|
|Query|**filter** parameter is optional and conatins the filter string toaplly to get what you are searching. Default is ** * **|
|Content-Type|application/json|
|Accept-Type|application/json|
|Body|none|

######Response######

|Status code|Description|
|:----------|:----------| 
|[200](#jobs)|OK - Returns a list of jobs|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

###Getting a job status###

Provides the information where jobs (searched by job id or job name) is located, in which queue.

######Request######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/jobs/status`|
|Method|GET|
|Path|none|
|Query|**filter** parameter is optional and conatins the filter string toaplly to get what you are searching. Default is ** * **|
|Content-Type|application/json|
|Accept-Type|application/json|
|Body|none|

######Response######

|Status code|Description|
|:----------|:----------| 
|[200](#status)|OK - Returns a list of jobs|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

