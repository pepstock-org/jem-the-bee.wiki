## Global file system services category ##

The GFS services give you the capability to manage files and folders on global file system.

###Getting list of files###

Provides a collection of files by a filter, currently located a specific folder.

######Request######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/gfs/list/{type}?item=&pathName=`|
|Method|GET|
|Path|**type** parameter is mandatory and defined on which file system you are seaching the files.<br> The valid values could be _data_, _library_, _source_, _class_, _binary_|
|Query|**item** parameter is mandatory and contains the relative path of the folder.<br>**pathName** parameter is optional and the path name when you have more than 1 file systems for DATA.|
|Content-Type|application/json|
|Accept-Type|application/json|
|Body|none|

######Response######

|Status code|Description|
|:----------|:----------| 
|[200](#gfs-file)|OK - Returns a list of GFS files|
|400|Bad Request - The type passed as path parameter is not correct or the item is not valid|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

###Getting the content of a file###

Provides the content of a specific file.

######Request######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/gfs/get/{type}?item=&pathName=`|
|Method|GET|
|Path|**type** parameter is mandatory and defined on which file system you are seaching the files.<br> The valid values could be _data_, _library_, _source_, _class_, _binary_|
|Query|**item** parameter is mandatory and contains the relative path of the folder.<br>**pathName** parameter is optional and the path name when you have more than 1 file systems for DATA.|
|Content-Type|application/json|
|Accept-Type|application/octet-stream|
|Body|none|

######Response######

|Status code|Description|
|:----------|:----------| 
|200|OK - Returns the content of file|
|400|Bad Request - The type passed as path parameter is not correct or the item is not valid|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

###Putting a file###

You can upload a file into GFS.

######Request######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/gfs/put/{type}/{fileCode}?item=&lastUpdate=&lastUpdate=completed=`|
|Method|POST|
|Path|**type** parameter is mandatory and defined on which file system you are seaching the files.<br> The valid values could be _library_, _source_, _class_, _binary_<br>**fileCode** parameter is mandatory and a single ID to use to save the chunks when several calls must be done.|
|Query|**item** parameter is mandatory and contains the relative path of the folder.<br>**lastUpdate** parameter is optional and it is used to set the modified time on destination file.<br>**completed** parameter is mandatory and it must be a boolean: true means this is last call, otherwise false.|
|Content-Type|application/octet-stream|
|Accept-Type|text/plain|
|Body|the content of the file to upload (a bytes array)|

######Response######

|Status code|Description|
|:----------|:----------| 
|200|OK - Returns true if it was able to updalod the file, otherwise false.<br>The TEXT format is:<br>`"true"` or `"false"`|
|204| No Content - the request doesn't contain any content to upload|
|400|Bad Request - The type passed as path parameter is not correct or the item is not valid|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

###Delete a file###

You can delete a file on GFS.

######Request######
|**Parameter**|**Value**|
|:------------|:--------| 
|URL|`/gfs/get/{type}?item=&pathName=`|
|Method|DELETE|
|Path|**type** parameter is mandatory and defined on which file system you are seaching the files.<br> The valid values could be _data_, _library_, _source_, _class_, _binary_|
|Query|**item** parameter is mandatory and contains the relative path of the folder.<br>**pathName** parameter is optional and the path name when you have more than 1 file systems for DATA.|
|Content-Type|application/json|
|Accept-Type|text/plain|
|Body|none|

######Response######

|Status code|Description|
|:----------|:----------| 
|200|OK - Returns true if it was able to delete the file, otherwise false.<br>The TEXT format is:<br>`"true"` or `"false"`|
|400|Bad Request - The type passed as path parameter is not correct or the item is not valid|
|500|Internal Server Error - The service had an exception|
|503|Service Unavailable - JEM cluster is not available.|

###Body format

This section described teh JSON format of the BODY parameters to use in the requests and the BODY responses.

######Collection of file

It's a collection of [GFS files](#gfs-file) information:

```
[ file1,..., fileN]
``` 

######GFS file

A job is described by the following JSON format:

```
{
  "id" : "job id",
  "name" : "job name",
  "user" : "user who submit the job",
  "orgUnit" : "group of user",
  "submittedTime" : submitted time in UTC (Long),
  "startedTime" : started time in UTC (Long),
  "endedTime" : ended time in UTC (Long),
  "jcl" : {
    "environment" : "environment of JEM",
    "domain" : "domain",
    "jobName" : "job name, read  by JCL",
    "affinity" : "affinity",
    "memory" : memory needed (Integer),
    "priority" : input priority (Integer),
    "hold" : if it's in hold (Boolean),
    "emailNotificationAddresses" : "mail addresses to notify the end of job",
    "user" : "user to use to executed the job",
    "mode" : "JCL format",
    "type" : "JCL type",
    "classPath" : "classpath to use to execute the job",
    "priorClassPath" : "classpath to use to execute the job to put before of standard classpath set by JEM",
    "java" : "which java runtime to use to execute the job",
    "properties" : "JCL properties",
    "content" : ALWAYS NULL,
    "contentToBeExecuted" : ALWAYS NULL
  },
  "memberId" : "Unique ID of JEM node where the job has been executed",
  "memberLabel" : "IP address and port of JEM node where the job has been executed",
  "processId" : "process ID of job execution",
  "result" : {
    "returnCode" : JOB exit code (Integer),
    "exceptionMessage" : "exception if ended not correctly"
  },
  "runningStatus" : if job in execution is waiting for resources or not (Integer),
  "routingInfo" : {
    "id" : "job id of routed job",
    "routedTime" : when job has been routed in UTC (Long),
    "submittedTime" : submitted time in UTC (Long),
    "environment" : "enviroment where the job has been routed for execution",
    "routingCommitted" : "if routing is committed",
    "outputCommitted" : if output has been committed (Boolean)
  },
  "nowait" : if has been submitted waitning the end or not (Boolean),
  "inputArguments" : [ "properties -D set during submitting job"],
  "currentStep" : {
    "name" : "name of step",
    "description" : "descritpion of step",
    "returnCode" : exit code of step (Integer),
    "exception" : "exception if ended not correctly"
  },
  "userSurrogated" : if the jobs muste be executed with surrogated user (Boolean)
}
``` 
