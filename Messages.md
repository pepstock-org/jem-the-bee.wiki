
# Messages #

All log messages, produced by JEM, are the following:

## CORE component messages ##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMC0001|INFO|Node is starting|Informs that JEM node is starting|
|JEMC0002|INFO|Hazelcast node is starting|Informs that Hazelcast cluster is starting.|
|JEMC0003|INFO|Hazelcast node [{0}] started|Display the UUID of Hazelcast member|
|JEMC0004|ERROR|Unable to start HTTPS submitter|HTTPS submitter is not able to start. Check the ports allocation.|
|JEMC0005|ERROR|System property {0} not found|Display the system property not set but mandatory. Check command line.|
|JEMC0006|ERROR|Configuration error|Some mistakes are present on configuration files. Check configuration files.|
|JEMC0007|ERROR|Unable to start RMI registry|RMI registry is not able to start. Check the ports allocation.|
|JEMC0008|INFO|Configuration file {0} loaded|Display the config file which has been loaded|
|JEMC0009|ERROR|Configuration xml node {0} not found|Display the element of xml that is missing nonetheless is mandatory. Check configuration file.|
|JEMC0010|ERROR|Environment mismatch configuration: "{0}" against in Hazelcast "{1}"|Display the 2 different values found inside of JEM configuration node and Hazelcast configuration file. The environment value and group one must be the same. Check the configuration files changing the group name or environment value.|
|JEMC0011|INFO|{0}|Display all messages produced by Hazelcast, errors as well.|
|JEMC0012|INFO|Initiator [{0}] started|Display the process ID and hostname of JEM node started.|
|JEMC0013|INFO|RMI registry is starting on port {0}|Display the listening RMI port.|
|JEMC0014|INFO|RMI registry started|Informs that RMI registry listener is started.|
|JEMC0015|INFO|Remote-object "{0}" is added|Display the name of RMI object, binded on registry|
|JEMC0016|ERROR|Unable to add remote-object "{0}"|Display the name of RMI object which wasn't able to be binded on registry. See the exception|
|JEMC0017|ERROR|Interrupt waiting|Some interrupt unblock the wait state. Internal error.|
|JEMC0018|INFO|Job {0} is taken for processing|Display the job name and id of job taken from input queue to be executed.|
|JEMC0019|INFO|Job {0} is routed to "{1}" for processing|Display the job name and id of job which was routed to another cluster.|
|JEMC0020|INFO|Job {0} is submitted for processing|Display the job name and id of job which is now in submission phase, not executed yet.|
|JEMC0021|INFO|Job {0} is ended in return-code {1}|Display the job name and id of job which is ended in the displayed return code.|
|JEMC0022|INFO|Job {0} is running on process {1}|Display the job name and id of job which is now running in new process with displayed process id.|
|JEMC0023|ERROR|HTTPS connection error: {0}|HTTPS worker has got a connection error. <br>Please che the root cause exception.<br>
|JEMC0024|ERROR|Member removed "{0}" is not in {1} queue|Display the member which is not present on queue as expected. Internal error.|
|JEMC0025|WARNING|Process ID is null and "cancel" command is ignored|Cancel command aborted because the job is ended.|
|JEMC0026|INFO|Path "{0}" has been created|Display the path that is necessary but it doesn't exist so JEM created.|
|JEMC0027|ERROR|Unable to write job log record|Internal error.|
|JEMC0028|WARNING|Ask canceling job {0} which is not equal to job {1}, currently running|Cancel command aborted because the job is ended.|
|JEMC0029|INFO|Cancel command for job {0} by {1} (force mode:{2})|Display the job name, id of job and user who canceled it.|
|JEMC0030|INFO|Initiator is {0}|Display the status of JEM node.|
|JEMC0031|ERROR|Unable to load factory "{0}"|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node|
|JEMC0032|INFO|Factory "{0}" [type="{1}"] loaded|Display the JEM factory loaded and its type.|
|JEMC0033|ERROR|Unable to submit job|It occurs when the submitter is not able to submit a job.<br>Please have a look to the root cause exception|
|JEMC0034|INFO|Job lifecycle listeners are ready|Informs that the job lifecycle listeners are loaded and ready to work.|
|JEMC0035|ERROR|Unable to load job listener "{0}"|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node.|
|JEMC0036|ERROR|Configured job listener "{0}" is not an instance of JobLifecycleListener|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node because is not a JobLifecycleListener.|
|JEMC0037|INFO|JobLifecycle listener "{0}" loaded|Display the JobLifecycle listener loaded.|
|JEMC0038|WARNING|{0} "{1}" is not well-defined|Display the element of xml that is not well defined.<br>Check configuration file.|
|JEMC0039|ERROR|Value of path "{0}" is not defined|Display the path name not defined even if is mandatory.<br>Check configuration file.|
|JEMC0040|ERROR|Configured factory "{0}" is not an instance of JemFactory|Display the JEM factory that is not a JEM Factory.<br>Check configuration file and source code of factory.|
|JEMC0041|ERROR|Job lifecycle listener system is not able to process the queue|Internal error of event manager.|
|JEMC0042|ERROR|Job lifecycle listener system is not able to add a event in queue|Internal error of event manager.|
|JEMC0043|ERROR|Unable to persist objects due to an exception on database|Occurs when the persistent MapManager is not able to store data on database.|
|JEMC0044|ERROR|Database manager instance is null.|Occurs when the persistent MapManager is not able to store data on database.|
|JEMC0045|INFO|{0} keys loaded for "{1}" queue|Display the map name and keys loaded (and then the objects) for Hazelcast.|
|JEMC0046|INFO|HTTPS submitter is starting on port {0}|Display the listening HTTPS submitter port.|
|JEMC0047|ERROR|Job {0} is ended in exception:<br> {1}|  |
|JEMC0048|INFO|{0} jobs loaded for "{1}" queue|Display how many jobs are loaded from database.|
|JEMC0049|INFO|AffinityFactory "{0}" loaded|Display the affinity factory loaded.|
|JEMC0050|INFO|{0}|Display all information of configured and calculated execution environment.|
|JEMC0051|INFO|Policy file "{0}" executed|Display script file used for policy by affinity factory.|
|JEMC0052|INFO|Resource {0} is added|Display the common resource added.|
|JEMC0053|INFO|Resource {0} is replaced|Display the common resource removed.|
|JEMC0054|ERROR|Unable to add or replace a resource|Internal error.|
|JEMC0055|INFO|{0} resources loaded for "{1}" queue|Display how many resources are loaded from database.|
|JEMC0056|INFO|Missing required options:<br>{0}|Display all necessary options and how command usage, because the command has been launched without all mandatory options.<br>Check command line|
|JEMC0057|INFO|Environment variable "{0}" is loaded. Value: "{1}"|  |
|JEMC0058|ERROR|Environment variable "{0}" is missing but mandatory|  |
|JEMC0059|INFO|"{0}" successfully created see path: "{1}"|  |
|JEMC0060|ERROR|The path "{0}" already exist cannot create node|  |
|JEMC0061|INFO|Resource {0} is removed|  |
|JEMC0062|WARNING|Resource {0} does not exist|  |
|JEMC0063|INFO|Resource {0} properties:<br>{1}|  |
|JEMC0064|INFO|Resources list:<br>{0}|  |
|JEMC0065|ERROR|Error while substituting variable on string {0}|  |
|JEMC0066|ERROR|Missing required property {0}|  |
|JEMC0067|ERROR|Folder {0} does not exist, you need to create it|  |
|JEMC0068|WARNING|Component {0} is shutting down|  |
|JEMC0069|INFO|{0} shutdown is completed|  |
|JEMC0070|ERROR|{0} shutdown is completed with exception|  |
|JEMC0071|INFO|{0} starts shutdown procedure|  |
|JEMC0072|INFO|Job {0} is still running. Wait for 20 seconds to check again|  |
|JEMC0073|ERROR|Error during creation of database for environment {0}.|  |
|JEMC0074|ERROR|Job lifecycle listener error.|It occurs when there is a general problem inside the Job lifecycle listener execution.<br>Main Job lifecycle listener methods cannot throw exceptions, so errors are cached and this log is written.<br>No exception is thrown, but this error is logged.<br>Check the log because the real problem cause is surely written before this log, so it is possible to correct the error.|
|JEMC0075|INFO|Created the folder "{0}" to store statistics logs files|It occurs when the statistics folder is missing but necessary to store the statistics log record so it creates it.|
|JEMC0076|INFO|The folder "{0}" is used to store statistics logs files|It occurs when the statistics manager is starting and informs the folder used to store the statistics log record so it creates it.|
|JEMC0077|INFO|The statistics manager is stopped|It occurs when shutdown hook is started to close the JEM node.|
|JEMC0078|INFO|The current statistics manager is managing statistics for whole JEM environment|It occurs when the node is the coordinator and works to extract from all nodes and store all statistics.|
|JEMC0079|ERROR|Unable to execute statistics remote command on all nodes|It occurs when receives an exception during the execution of future task on all node to extract statistics.<br>Check the showed exception.|
|JEMC0080|ERROR|Unable to write statistics log record in "{0}" file|It occurs when receives an exception during the writing of statistics log records in the file.<br>Check the showed exception and if there's any file system error.|
|JEMC0081|WARNING|Statistics management lasted {0} ms|It occurs when the statistics manager ends its activities to extract and store the stat log records and it lasted more than 2 seconds.<br>It shows the elapsed time in milliseconds spent to complete the activities.|
|JEMC0082|INFO|The statistics log file used to store records is "{0}" file|It occurs to inform what file is used to store statistics log records.|
|JEMC0083|INFO|Database for environment {0} already present.|It occurs during the creation of a new environment in case the database is alreadty present, for example because you have installed the same environment in different machines.|
|JEMC0084|INFO|File  {0} is been modified. {1} |It occurs when a configuration file is been modified.|
|JEMC0085|INFO|Map {0} has size {1} KB|It occurs when the cluster check if there are enough member to start up|
|JEMC0086|WARNING|Cluster free memory= {0} KB is less than the needed memory= {1} KB. Wait for other nodes to join the claster.|It occurs at cluster start up when the are not enough nodes to bring the persisted queue in meory|
|JEMC0087|ERROR|The path {0} set for property {1} must not contain spaces.|It occurs when configuring a node if the path for the some folders of the gfs contains white spaces.|
|JEMC0088|ERROR|The path {0} set for property {1} does not exist.|It occurs when configuring a node if the path for the some folders of the gfs does not exist.|
|JEMC0089|ERROR|Configured factory "{0}" is not an instance of AffinityLoader|Display the affintity loader that is not a loader.<br>Check configuration file and source code of affinity loader.|
|JEMC0090|INFO|Node "{0}" loaded|Display the node implementation which is loaded.|
|JEMC0091|ERROR|Configured node "{0}" is not an instance of NodeInfo|Display the node class that is not a NodeInfo.<br>Check configuration file and source code of Node.|
|JEMC0092|ERROR|Unable to read {0} object after javascript execution|Errors during retreving the object result after javascript execution.<br>Check the javascript policy file.|
|JEMC0093|INFO|Job "{0}" is in input queue|Simple information from default job listener that job is inut queue.|
|JEMC0094|INFO|Job "{0}" is running|Simple information from default job listener that job is running.|
|JEMC0095|INFO|Job "{0}" is ended. Return-code={1}|Simple information from default job listener that job is ended.|
|JEMC0096|ERROR|Hazelcast configuration file "{0}" for the environment is null.|It occurs when it's not possible to locate Hazelcast configuration file.<br>Check the location and path for JEM node installation.|
|JEMC0097|ERROR|JCL url is null.|It occurs when url, which represents JCL, is null.<br> Check where JCL is and its URL.|
|JEMC0098|ERROR|{0} is not a directory.|  |
|JEMC0099|ERROR|{0} does not exist.|  |
|JEMC0100|ERROR|{0} not found.|  |
|JEMC0101|ERROR|{0} does not name a context.|  |
|JEMC0102|ERROR|Use rebind to override.|  |
|JEMC0103|ERROR|Error while retrieving roles for user {0}|  |
|JEMC0104|ERROR|{0} not allowed!|  |
|JEMC0105|ERROR|User not allowed for permission {0}|  |
|JEMC0106|WARNING|Login denied.|  |
|JEMC0107|WARNING|Login denied for {0}|  |
|JEMC0108|ERROR|Password in Hazelcast configuration must not be null or empty|Password in Hazelcast configuration must not be null or empty|
|JEMC0109|WARNING|Invalid request/response {0}|  |
|JEMC0110|INFO|Changed database encryption for environment {0}.|It occurs during during the execution of the command ChangeDbEncryption if the database is already encrypted.|
|JEMC0111|INFO|Encrypted database for environment {0}.|It occurs during during the execution of the command ChangeDbEncryption if the database is not encrypted.|
|JEMC0112|ERROR|Executor call back exception.|Internal error during a command. It may be called from user interface.|
|JEMC0113|INFO|Executor call back result {0}.|Internal error during a command. It may be called from user interface.|
|JEMC0114|ERROR|Property "{0}" is not defined.|The JS affinity file is null.|
|JEMC0115|ERROR|{0} is shutting down.|  |
|JEMC0116|ERROR|Key is null.|  |
|JEMC0117|ERROR|Connection object instance is null.|  |
|JEMC0118|ERROR|Hashed valued is not equals to orginal cryted value.|  |
|JEMC0119|ERROR|Unable to lock "{0}" map in 10 seconds.|  |
|JEMC0120|ERROR|User "{0}" have not got the {1}.|  |
|JEMC0121|ERROR|User "{0}" is not authorized for "{1}".|  |
|JEMC0122|ERROR|{0} is not defined!|  |
|JEMC0123|ERROR|Role "{0}" could not be changed.|  |
|JEMC0124|ERROR|Role "{0}" does not exist.|  |
|JEMC0125|ERROR|Role "{0}" is not removable.|  |
|JEMC0126|ERROR|Role "{0}" already exists.|  |
|JEMC0127|ERROR|Any override to a "jem" property is not allowed!|  |
|JEMC0128|ERROR|Access to RMI listener is not allowed.|  |
|JEMC0129|ERROR|Wildcard string cannot be null or empty. Make sure permission strings are properly formatted.|  |
|JEMC0130|ERROR|Wildcard string cannot contain parts with only dividers. Make sure permission strings are properly formatted.|  |
|JEMC0131|ERROR|Wildcard string cannot contain only dividers. Make sure permission strings are properly formatted.|  |
|JEMC0132|ERROR|Resource "{0}" is not a InputStream.|  |
|JEMC0133|ERROR|Object is not a reference {0}.|  |
|JEMC0134|ERROR|Resource "{0}" is not a OutputStream.|  |
|JEMC0135|ERROR|DataSet INLINE is not allowed to open in output mode.|  |
|JEMC0136|ERROR|Mandatory property "{0}" is missing.|  |
|JEMC0137|ERROR|The protocol must be "ftp" or "ftps" instead of "{0}".|  |
|JEMC0138|ERROR|Reply code "{0}", during connection, is not positive.|  |
|JEMC0139|ERROR|Cannot bind empty name.|  |
|JEMC0140|ERROR|getObjectInstance failed.|  |
|JEMC0141|ERROR|System property "{0}" is not set.|  |
|JEMC0142|ERROR|Object "{0}" is missing.|  |
|JEMC0143|ERROR|Factory for {0} is missing.|  |
|JEMC0144|ERROR|User "{0}" does not have the "{1}" permission.|  |
|JEMC0145|ERROR|Resource name is null.|  |
|JEMC0146|ERROR|Mode must be READ_MODE or WRITE_MODE value.|  |
|JEMC0147|ERROR|Error while loading node.|  |
|JEMC0148|INFO|File "{0}" is opened for reading|It occurs when a statistic file is opened for processing.|
|JEMC0149|INFO|File "{0}" is removed|It occurs when a statistic file is removed after processing.|
|JEMC0150|WARNING|File "{0}" is not removed|It occurs when a statistic file is not removed after processing because it is not able to delete the file from file system.|
|JEMC0151|WARNING|File "{0}" is not removed due to previuos error on samples|It occurs when a statistic file is not removed after processing because it is not able to read all samples.|
|JEMC0152|ERROR|The sample at line "{0}" is not correct. Exception: "{1}"|It occurs when a sample in the statistic file is not correct, usually not XML well-formed<br> Please check content of file and correct it.|
|JEMC0153|ERROR|Unable to create {0} directory. Disable statistics persistence|It occurs when the path (indicated in JEM node configuration) doesn't exists.<br> Please check 'statistics-manager' element in JEM node configuration file.|
|JEMC0154|ERROR|Unable to rename the node folder|  |
|JEMC0155|WARNING|Unable to write JCL and message log for {0} job, after job validation|  |
|JEMC0156|ERROR|Error creating the HttpClient for HttpResource. Exception: "{0}"|It occurs when an error occurs creating the HttpClient for HttpResource.<br> Please check the configuration file of the HttpResource.|
|JEMC0157|ERROR|Error executing Http Request Method. Exception: "{0}"|It occurs when an error occurs executing Http Request Method.<br> Please check the log file for details.|
|JEMC0158|WARNING|Property "{0}" not found in the Context Environment executing Http Request Method.|It occurs executing Http Request Method when a property for is not found in the context Environment.|
|JEMC0159|ERROR|Error executing login for HttpResource: {0} or {1} is mandatory|  |
|JEMC0160|ERROR|Error executing login for HttpResource: {0} or is mandatory|  |
|JEMC0161|WARNING|Statistic executor is still running from previous scheduling|It occurs executing statistic manager try to execute the collector task but it's still running.<br> Please check the log file for details and contact your JEM administrators.|
|JEMC0162|ERROR|Error during shutdown of {0} component|It occurs during shutdown phase and it wasn't able to shutdown a component.<br> Please check the log file for details and contact your JEM administrators.|
|JEMC0163|ERROR|Time occurs during polling on JCL queue|It occurs during JCL check. It means that node wasn't able to get the object from queue due to a lock on queue itself.<br> Please check the log file for details and contact your JEM administrators.|
|JEMC0164|WARNING|Unable to remove output job {0} on directory {1}|It occurs when after purge command, output folder for job is not deleted.<br>Please check file system where otuput folder is stored.|
|JEMC0165|ERROR|Unable to create the database connection for {0}|It occurs during start up of node when opens the connection with database to persist Hazelcast structures.<br>Please check configuration file on database element and contact your JEM administrators.|
|JEMC0166|ERROR|Unable to parse URL string parameter for the database connection: {0}|It occurs during start up of node when it try to understand what is type of database.<br>Please check configuration file on database element and contact your JEM administrators.|
|JEMC0167|ERROR|Unable to create the tables for the persistency|It occurs during start up of node when tries to create the necessary tables to persist jobs.<br>Please check configuration file on database element and contact your JEM administrators.|
|JEMC0168|ERROR|Unable to write job object in xml format|It occurs when the node tries to write the job in XML on output path.<br>Please check global file system availability and contact your JEM administrators.|
|JEMC0169|WARNING|Unable to create statistic record|It occurs when the node is trying to create statistics but it gets an exception.<br>Please contact your JEM administrators.|
|JEMC0170|ERROR|Unable to move job {0} from checking map to input one|It occurs when the node is not able to put a job in input map.<br>Please contact your JEM administrators.|
|JEMC0171|ERROR|Unable to move job {0} from checking map to output one|It occurs when the node is not able to put a job in output map, after a validation of JCL.<br>Please contact your JEM administrators.|
|JEMC0172|INFO|Node is operational|It occurs when the node, after applying all REDO statements, is again ready to work.|
|JEMC0173|ERROR|Node is not operational|It occurs when the node is not able to persist the job in queues on data base.<br>Please check database availability and contact your JEM administrators.|
|JEMC0174|ERROR|Unable to store node information in memory data map|It occurs when the node is not able to store its data in Hazelcast.<br>Please contact your JEM administrators.|
|JEMC0175|ERROR|Unable to move job {0} from running map to output one|It occurs when the node is not able to put a job in output map, job execution.<br>Please contact your JEM administrators.|
|JEMC0176|INFO|Redo {0} applied|It occurs when the node is able to redo all cached actions, after that database is available again.|
|JEMC0177|INFO|All Redo statemente ({0}) has been applied|It occurs when the node applied all redo statements.|
|JEMC0178|ERROR|Unable to apply redo statements|It occurs when the node is not able to apply redo statement on data base.<br>Please check database availability and contact your JEM administrators.|
|JEMC0179|INFO|Store a redo statement: {0}|It occurs when the node is not able to persist data and save a redo statement in Hazelcast map.|
|JEMC0180|ERROR|Unable to store a redo statement|It occurs when the node is not able to store redo statement in a Hazelcast map.<br>Please contact your JEM administrators.|
|JEMC0181|ERROR|Unable to check the free space of global file system|It occurs when the node is not able to read the freespace of OUTPUT folder.<br>Please check file system availability and contact your JEM administrators.|
|JEMC0182|ERROR|Not enough free space in global file system: {0}|It occurs when the node is aware that there is less than 10 MB free on global file system.<br>Please check file system usage and contact your JEM administrators.|
|JEMC0183|WARNING|Statistics persistence is disabled|It occurs when in JEM node configuration file the statistics manager doesn't have 'path' attribute.<br /> No statistics record is saved on filesystem.|
|JEMC0184|WARNING|Unable to extract jem version from jem.jar|It occurs when JEM node is unable to extract jem version from jem.jar|
|JEMC0185|WARNING|Installed nodes has different release version, the behavior of the cluster may become unpredictable|It occurs when JEM nodes inside the cluster have different release version|
|JEMC0186|ERROR|Path "{0}" does not exist|It occurs when you're going thru global file system but you asked a path that doesn't exist! Please check inserted path.|
|JEMC0187|ERROR|Path "{0}" is not a folder|It occurs when you're going thru global file system but you asked a path that is not a path but a file! Please check inserted path.|
|JEMC0188|ERROR|Path "{0}" is not a file|It occurs when you're going thru global file system but you asked a file that is not a file but a path! Please check inserted file name.|
|JEMC0189|INFO|JEM is started in maintainance mode|It occurs when the node is started in access maint, by the JEM property set to true.|
|JEMC0190|WARNING|Job {0} was executing. ID: {1}|Display the job name and id of job which was executing and it was in ruuning queue due to a cluster failover. It moved on output queue. Please check the job if any action is needed to recover any inconsistent situation.|
|JEMC0191|ERROR|Installed nodes has different release version|It occurs when JEM nodes inside the cluster have different release version|
|JEMC0192|INFO|JVM version: {0}, home: {1}, vendor: {2}|Print jvm information|
|JEMC0193|INFO|Database url: {0}|Print databe url on node startup|
|JEMC0194|ERROR|Platform not supported!|JEM is running in a platform not supported yet, to execute any job. Please contact your JEM administrator.|
|JEMC0195|INFO|External Remote-object "{0}" is added|Display the name of RMI EXTERNAL object, binded on registry. It's used for ANT utilities|
|JEMC0196|WARNING|Unable to add external remote-object by "{0}"|Display the name of RMI object which wasn't able to be binded on registry. See the exception. It's used for ANT utilities|
|JEMC0197|WARNING|{0} is been routed to environment {1}, cannot provide output.|Inform user that the job was routed so it is not possible to get the log back.|
|JEMC0198|WARNING|Arguments "{0}" and "{1}" are not compatible|Using the command line, you're using 2 arguments that are non comaptible. That means JEM is not able to apply both. Please check better command line. |
|JEMC0199|WARNING|User private key is not protected by password|Inform user that the RSA private key supplied is not protected by password|
|JEMC0200|ERROR|The certificate with alias {0} is not a X.509 certificate or is not present in the keystore|Inform user that the provided certificate is not a valid X.509 certificate or is not present in the keystore.|
|JEMC0201|ERROR|Certificate for user {0} has expired on {1}, you need to substitute it.|Inform user that the user certificate has expired.|
|JEMC0202|INFO|Using socket interceptor for autentication|Inform that nodes are connecting via socket interceptor.|
|JEMC0203|INFO|request/response on login phase<br> {0}|print the protocol during login phase.|
|JEMC0204|ERROR|Error while decrypting password|Error while decrypting password|
|JEMC0205|ERROR|User private key need password that has not been provided|Error while decrypting password|
|JEMC0206|ERROR|Unable to get FTP stream for file "{0}" with reply code "{1}"|It occurs when it's not able to have FTP stream. Please check if file exists.|
|JEMC0207|ERROR|Unable to load licenses information|It occurs when is not able to read the licenses, required by user interface. Please check licenses files.|
|JEMC0208|ERROR|Inconsistent entity: current: {0}, modified {1}|It occurs when you are trying to modify an entity that someone else has already chanegd and saved.<br>reapply own updates to new instance.|
|JEMC0209|WARNING|Used default value for parallel jobs due to inconsistent value: {0} |It occurs when a prallel jobs value has been set in configuration file but it's not a number. Default value is used.|
|JEMC0210|WARNING|Used default value for parallel jobs due to the value {0} is too high. Maximum is {1}|It occurs when a prallel jobs value has been set in configuration file but it's too high. Default value is used.|
|JEMC0211|WARNING|Used default value for parallel jobs due to the value {0} is too low. Minimum is {1}|It occurs when a prallel jobs value has been set in configuration file but it's too high. Default value is used.|
|JEMC0212|INFO|Parallel jobs is set to {0} |It shows maximum number of jobs executed in parallel inside the node.|
|JEMC0213|WARNING|Used default value for memory due to inconsistent value: {0} |It occurs when a prallel jobs value has been set in configuration file but it's not a number. Default value is used.|
|JEMC0214|WARNING|Used default value for memory due to the value {0} is too high. Maximum is {1}|It occurs when a prallel jobs value has been set in configuration file but it's too high. Default value is used.|
|JEMC0215|WARNING|Used default value for memory due to the value {0} is too low. Minimum is {1}|It occurs when a parallel jobs value has been set in configuration file but it's too high. Default value is used.|
|JEMC0216|INFO|Memory is set to {0} |It shows maximum number of jobs executed in parallel inside the node.|
|JEMC0217|ERROR|Invalid submitter class:  {0} |It occurs when a invalid submitter is running on pool. Please contact your JEM administrator.|
|JEMC0218|INFO|{0} jobs are still running|It occurs when node is shutting down, informing about how many jobs are still running on node.|
|JEMC0219|INFO|Recovery from database is started|It occurs when Hazelcast has got some data loss and JEM recovers the data from database.|
|JEMC0220|INFO|Recovery of map {0} is started|It occurs when a recovery of a map is started.|
|JEMC0221|INFO|Recovery from database is ended in {0} ms|It occurs when a recovery from database is ended an shows how long it took.|
|JEMC0222|ERROR|Unable to recovery map {0} from database|It occurs when a recovery from database thows an exception. Please contact your JEM administrator.|
|JEMC0223|WARNING|{0} has been removed but is not in queue|It occurs when a member has been removed but it's not in queue where events are stored. Please contact your JEM administrator.|
|JEMC0224|ERROR|Error in multicast service|It occurs when there is an exception in the multicast service.|
|JEMC0225|INFO|Received multicast request from web client with address:{0}|It occurs when a correct multicast request is received form a web client.|
|JEMC0226|WARNING|Received from host {0} unknown message on JEM multicast group {0}:{1}. Unknown message: {2}|It occurs when we received an unknown message on JEM multicast group and port.|
|JEMC0227|INFO|Multicast service {0}|It occurs when the multicast service change status.|
|JEMC0228|WARNING|Unable to stop Multicast service gracefullt.|It occurs when the Multicast service can't be stopped gracefully.|
|JEMC0229|ERROR|Unable to clean up information in modes memory data map|It occurs when the node is not able to clean its nodes data in Hazelcast.<br>Please contact your JEM administrators.|
|JEMC0230|ERROR|Error executing Http Login Method. Exception: "{0}"|It occurs when an error occurs executing Http login Method.<br> Please check the log file for details.|
|JEMC0231|ERROR|Error executing Http Logoff Method. Exception: "{0}"|It occurs when an error occurs executing Http login Method.<br> Please check the log file for details.|
|JEMC0232|ERROR|Object is a file reference what does not exist: {0}.|It occurs when JNDI dataset factory is looking for a file what doesn't exist.<br> Please check JCL definition.|
|JEMC0233|ERROR|FTP URL "{0}" is malformed.|It occurs when JNDI FTP factory is trying to create a URL but the property set is not well-formed.<br> Please check FTP resource definition.|
|JEMC0234|ERROR|Unable to create FTP client or to get file stream.|It occurs when JNDI FTP factory is not able to create a FTP client.<br> Please check FTP exception.|
|JEMC0235|ERROR|Unable to add references by name.|It occurs when JNDI JMS factory is not able to add environemnt property to context.<br> Please check JMS exception.|
|JEMC0236|ERROR|Invalid internal key value.|It occurs when absolute map, cross classloaders, received a wrong key to decrypt values.<br> Please contact your JEM administrator.|
|JEMC0237|ERROR|Unable to invoke the proxy method.|It occurs when absolute map, cross classloaders, is not able to call a mthod by a proxy.<br> Please contact your JEM administrator.|
|JEMC0238|ERROR|Unable to read or save file {0}.|It occurs when you are trying to read or save a file by a executor.<br>Please check the generated exception.|
|JEMC0239|ERROR|Unable to manage certificates.|It occurs when you are trying to add, remove or get certificates.<br>Please contact your JEM administrator.|
|JEMC0240|ERROR|Unable to encrypt a secret.|It occurs when you are trying to encrypt a secret.<br>Please contact your JEM administrator.|
|JEMC0241|ERROR|Unable to check XML configuration content: {0}|It occurs when you are trying to check XML file but is not well formed.<br>Please check XML syntax.|
|JEMC0242|ERROR|Unable to read file {0}|It occurs when you're trying to read a file but an IO error occurs.<br>Please contact your JEM administrator.|
|JEMC0243|ERROR|Unable to get system activity for job {0}|It occurs when you're trying to get job system activity but error occurs.<br>Please contact your JEM administrator.|
|JEMC0244|ERROR|Unable to get system activity.|It occurs when you're trying to get system activity but error occurs.<br>Please contact your JEM administrator.|
|JEMC0245|ERROR|{0} is not supported.|It occurs when node is starting on operating system not supported.<br>Please check JEM requirements.|
|JEMC0246|ERROR|Content of job {0}<br>{1}|It occurs when a submit command has been executed and -printOutput parm has been set.|
|JEMC0247|ERROR|Unable to delete war/lib folder|It occurs when you are creating a node but the process is not able to remove WAR lib folder.|
|JEMC0248|INFO|Selected interface {0} for multicast service|It occurs when in hazelcast configuration interfaces is enabled and JEM uses those to set the right onr for multicast service.|
|JEMC0249|WARNING|No interfaces of the nodes matches those configured in hazelcast configuration or network inetrfaces are not properly defined|It occurs when the inetrfaces set in hazelcast configuration does not match the node interfaces|
|JEMC0250|ERROR|Unable to extract the interfaces by network service|It occurs when JEM tries to extract the right netwoirk interface to use but network service return an excpetion.|
|JEMC0251|ERROR|File {0} does not match with any dataset rule|It occurs when the filename, put in JCL, does not match with any dataset rule. Please have a look and correct file name.|
|JEMC0252|INFO|{0} datasets rules loaded|It shows the amount of datasets rules loaded.|
|JEMC0253|WARNING|Rules file is not defined but the default file {0} exists|It occurs when a data path is defined and rules file name not. JEM tries to create a rule file on the file but the default file already exists. Please have a look to JEM environment configuration.|
|JEMC0254|ERROR|No rule has been loaded|It occurs when rules definition file contains wrong defintions and no rule has been loaded. Please have a look at rules file configuration.|
|JEMC0255|WARNING|Path "{0}" is undefined|It occurs when a rule definition contains a link to undefined path. Please have a look at rules file configuration.|
|JEMC0256|WARNING|"pathName" is a mandatory attribute|It occurs when a rule definition doesn't contain any path name. Please have a look at rules file configuration.|
|JEMC0257|ERROR|Unable to load rules : {0}|It occurs when JEM node is not able to load rule definition. Please have a look at JEM environment configuration folder.|
|JEMC0258|ERROR|Invalid data paths defintions: cluster has got {0} definitions, node {1}|It occurs when JEM node at startup checks is own data paths are coherent with data paths of cluster. The data paths must be logically  the same. Please have a look at JEM node configuration fils.|
|JEMC0259|ERROR|Invalid data paths defintion: path {0} does not exist|It occurs when JEM node at startup checks is own data paths are coherent with data paths of cluster. The data paths must be logically  the same. Please have a look at JEM node configuration file.|
|JEMC0260|ERROR|Unable to acquire lock for {0}|It occurs when JEM node is not able to use lock by semaphore a specific file. Please check what Hazelcast structure is not locked and contatc you JEM adminitrator.|
|JEMC0261|ERROR|Unable to release lock for {0}|It occurs when JEM node is not able to use lock by semaphore a specific file. Please check what Hazelcast structure is not locked and contatc you JEM adminitrator.|
|JEMC0262|ERROR|No rule has been defined|It occurs when JEM node is not able to load rule definition. Please have a look at JEM environment configuration folder.|
|JEMC0263|ERROR|No datasets pattern has been defined for rule with pathName {0}|It occurs when JEM node is not able to load rule definition. Please have a look at JEM environment configuration folder.|
|JEMC0264|ERROR|Upload are allowed only on the following GFS folder: LIBRARY, SOURCE, CLASS, BINARY|It occurs when user try to upload a file in the GFS in a folder different from LIBRARY, SOURCE, CLASS or BINARY.|
|JEMC0265|ERROR|Error while trying to upload file {0}. Exception {1}|It occurs there is an exception during the upload of a file.|
|JEMC0266|ERROR|Error while trying to create complete path of uploaded file {0}|It occurs there is an exception during the creation of upload of a file.|
|JEMC0267|ERROR|Error while trying to rename  temp file {0} to uploaded file {1}|It occurs there is an exception renaming temporary file to final one during uploading.|
|JEMC0268|ERROR|Error while trying to delete uploaded file {0}|It occurs there is an exception deleting to final file after upload.|
|JEMC0269|ERROR|Unable to login to JEM by REST call.|It occurs when JNDI JEM factory is not able to login to JEM.<br> Please check JEM login exception.|
|JEMC0270|ERROR|System.exit call is not allowed|It occurs when a java class call a System.exit inside the job execution.<br> Please check java code.|
|JEMC0271|ERROR|Property "{0}" is unknown.|It occurs when inside of a resource you used a property not known.<br> Please check definition.|
|JEMC0272|ERROR|Property "{0}" contains a wrong value.|It occurs when the value assigns to a property has got  awrong value.<br> Please check definition.|
|JEMC0273|INFO|Network interface {0} is used|It occurs when Jem choose which network interface to use.|
|JEMC0274|ERROR|To change the security manager is not allowed!|It occurs when you try to set a new Security manager but it's not allowed.<br>Please change your code to be compliant with JEM security rules.|
|JEMC0275|INFO|Job migration of map "{0}" is started|It occurs when the migration of jobs starts. Shows which map is affected.|
|JEMC0276|INFO|Job "{0}" has been migrated|It occurs when a job has been migrated. Shows the job id.|
|JEMC0277|ERROR|Job "{0}" hasn't been migrated due to an exception: {1}|It occurs when a job has been migrated. Shows the job id.|
|JEMC0278|INFO|Job migration of map "{0}" is ended|It occurs when the migration of jobs ends. Shows which map was affected.|
|JEMC0279|INFO|Resource migration is started|It occurs when the migration of resource starts.|
|JEMC0280|INFO|Resource "{0}" has been migrated|It occurs when a resource has been migrated.|
|JEMC0281|ERROR|Resource "{0}" hasn't been migrated due to an exception: {1}|It occurs when a resouce has been migrated. Shows the resource name.|
|JEMC0282|INFO|Resource migration is ended|It occurs when the migration of jobs ends. Shows which map was affected.|
|JEMC0283|INFO|XML: {0}|It occurs when the migration ends with exception and shows the XML.|
|JEMC0284|WARNING|{0} method is not supported from {1}|It occurs when the client access to HTTPS submitter without using POST.<br> Please checks the client implementation.|
|JEMC0285|WARNING|URI {0} action is not supported from {1}|It occurs when the client access to HTTPS submitter using a wrong URI.<br> Please checks the client implementation.|
|JEMC0286|WARNING|Wrong signature for user {0} from {1}|It occurs when the client access to HTTPS submitter using a wrong signature.<br> Please checks the client execution.|
|JEMC0287|WARNING|Signature for user {0} is missing from {1}|It occurs when the client access to HTTPS submitter without passing any signature.<br> Please checks the client execution.|
|JEMC0288|WARNING|Environment or password of JEM environment is not valid from {0}|It occurs when the client access to HTTPS submitter with worng environment or password.<br> Please checks the client execution.|
|JEMC0289|ERROR|Unable to callback {0} after the end of the job {1}|It occurs when the job lifecycle listener is not able to connect the clinet in HTTP listening mode.<br>Please have a look to the root exception.|</tbody></table>

##Swarm component messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMO0001|INFO|Swarm node is starting|It occurs when the Swarm Node is starting. A Swarm node is a node that belong to different environments|
|JEMO0002|INFO|The configuration of Swarm Environment is not enable.|It occurs when active configuration for the Swarm Environment is not enable.|
|JEMO0003|INFO|Swarm node is shutting down|It occurs when the Swarm Node is shutting down. A Swarm node is a node that belong to different environments|
|JEMO0004|INFO|Swarm node shutdown is completed|It occurs when the Swarm Node is shut down. A Swarm node is a node that belong to different environments|
|JEMO0005|ERROR|Error while trying to notify the end of the routed job: {0}|It occurs when there is an exception during the notification of the end of a job that was routed|
|JEMO0006|INFO|Notifying the of the execution for routed job {0}|It occurs when the notification for the end of a routed job start.|
|JEMO0007|INFO|End of execution of routed job {0} is been notified|It occurs when the end of a routed job is been notified to the environment that route it|
|JEMO0008|ERROR|Hazelcast instance is null cannot process job {0}|It occurs when a ditributed task find a member down|
|JEMO0009|INFO|Routing job {0}|It occurs when the routing process start.|
|JEMO0010|INFO|Job {0} is been routed|It occurs when the routing process end.|
|JEMO0011|ERROR|Error while routing job: {0}|It occurs when there is an exception during the routing process of a job|
|JEMO0012|INFO|Removed job {0} from ROUTING QUEUE|It occurs when the system remove a job from ROUTING QUEUE|
|JEMO0013|INFO|Inserted job {0} in ROUTED QUEUE|It occurs when the system insert the job in the ROUTED QUEUE|
|JEMO0014|ERROR|Unable to execute the service for swarm nodes|It occurs when there is an exception inside of swarm nodes service.<br>Contact JEM administrator.|
|JEMO0015|ERROR|Unexpeted Exception|It occurs when an unespected exception occurs|
|JEMO0016|ERROR|Unable to store swarm node information in memory data map|It occurs when the swarm node is not able to store its data in Hazelcast.<br>Please contact your JEM administrators.|
|JEMO0017|ERROR|Member removed "{0}" is not in {1} queue|Display the member which is not present on queue as expected. Internal error.|
|JEMO0018|ERROR|Unable to store node information in swarm memory data map|It occurs when the web node is not able to store its data in Swarm Hazelcast.<br>Please contact your JEM administrators.|
|JEMO0019|ERROR|Unable to start swarm because it's disable by configuration|It occurs you try to start a node but the configuration is enable to false.<br>Please change the configuration and start again.|
|JEMO0020|ERROR|Unable to start swarm because members of swarm configuration is empty|It occurs you try to start a node but the configuration has no members defined.<br>Please change the configuration and start again.|
|JEMO0021|ERROR|Unable to get swarm configuration|It occurs when web app is not able to get sarm configuration to manage.<br>Please contact your JEM administrators.|</tbody></table>

##Web component messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMG0001|ERROR|Executor call back exception.|Internal error during a command from user interface.|
|JEMG0002|INFO|Executor call back result {0}.|Internal error during a command from user interface.|
|JEMG0003|ERROR|Group "{0}" is not available, no member is running. Please try again|  |
|JEMG0004|INFO|JEM Group {0} is available|  |
|JEMG0005|ERROR|JEM Group {0} is unavailable|  |
|JEMG0006|INFO|Hazelcast node is starting|  |
|JEMG0007|INFO|Hazelcast node [{0}] started|Display the UUID of Hazelcast member|
|JEMG0008|ERROR|Current user {0} does not have permission for {1}|  |
|JEMG0009|ERROR|Current user {0} is not authenticated|  |
|JEMG0010|ERROR|Login for {0} is failed: Installation is needed|It occurs when you are still in config phase. Installation is needed. Use default grantor id and at least add an administrator|
|JEMG0011|ERROR|There is no user with username of {0}|  |
|JEMG0012|ERROR|Login failed|It occurs when user is not authorized or authenticated to access to JEM.|
|JEMG0013|ERROR|Password for account {0} was incorrect|It occurs when user typed a wrong password.|
|JEMG0014|ERROR|The account for username {0} is locked|It occurs when user is locked. Please contact your administrator to unlock it.|
|JEMG0015|ERROR|Login for {0} is failed: {1}|It occurs when user wans't able to login JEM|
|JEMG0016|INFO|User {0} logged in successfully|  |
|JEMG0017|INFO|User {0} logged off successfully|  |
|JEMG0018|ERROR|Unable to execute statistics remote command on all nodes|It occurs when receives an exception during the execution of future task on all node to extract statistics.<br>Check the showed exception.|
|JEMG0019|WARNING|This is the new installation|It occurs when there is new installation and there's not any administrator.<br>Connet with default grantor and define an administrator, and then logoff.|
|JEMG0020|INFO|Security framework is using {0} cache manager|It informs about which kind of cache Apache Shiro is using. When is MEMORY, means that JEM cluster is down, otherwise uses Halzecast layer to retrievs permissions.|
|JEMG0021|ERROR|Init context parameter 'hazelcast.config' is missing|It occurs when in web.xml the hazelcast configuration parameter is missing.<br>Check the web.xml configuration file, adding the right value for Hazelcast configuration.|
|JEMG0022|ERROR|Unable to lock "{0}" map in 10 seconds|It occurs when webappl wasn't able to lock Hazelcast map.<br>Check who is locking map or contact JEM administrator.|
|JEMG0023|ERROR|Unable to have a JEM member to perfom task: {0}|It occurs when webappl wasn't able to have a JEM node to schedule a remote executotion.<br>Contact JEM administrator.|
|JEMG0024|ERROR|Hazelcast instance is null|It occurs when Hazelcast instance inside of webapp is null.<br>No action but contact JEM administrator.|
|JEMG0025|ERROR|Invalid queue name: {0}|It occurs when the service is called by web client with a wrong parameter, wrong queue name.<br>Contact JEM administrator.|
|JEMG0026|ERROR|Role "{0}" already exists|It occurs when role is already defined.<br>Check the name of role and change name.|
|JEMG0027|ERROR|Role "{0}" doen't exist|It occurs when role is not defined.<br>Check the name of role and change name.|
|JEMG0028|ERROR|Unable to {0} resource: invalid resource instance "{1}"|It occurs when the resource passed to be managed is wrong.<br>Check resource defintion file or command.|
|JEMG0029|ERROR|Unable to submit job: {0} is null|It occurs during job submit when the user or password parameter is null.<br>Check command arguments.|
|JEMG0030|ERROR|Unable to submit job: invalid prejob instance "{0}" |It occurs during job submit when the object passed by http is not a prejob instance.<br>Check command arguments.|
|JEMG0031|ERROR|Unable to load user {0} attributes|It occurs during authorization is not able to load attributes for the user.<br>Check security framework configuration.|
|JEMG0032|ERROR|Unable to add permissions and roles out-of-the-box|It occurs during webapp start up, when JEM tried to load the permissions and roles defined for JEM itself.<br>Contact JEM administrator.|
|JEMG0033|ERROR|Unable to retrieve job because "{0}" parameter is missing|It occurs during calling a servlet to retrieve job by id, the ID or queue name are missing.<br>Contact JEM administrator.|
|JEMG0034|INFO|Job "{0}" has been correctly submitted. The job ID is "{1}" |Returns the successful submit of job, reporting the job id.|
|JEMG0035|ERROR|No job JCL has been submitted. Please check JCL file you choosed|It occurs when the submit service is not able to create a job because same arguments are missing.<br>Contact JEM administrator.|
|JEMG0036|INFO|User id "{0}" configured for first installation|It shows user id configured to be used druing the first installation to define an administrator at least.|
|JEMG0037|ERROR|Unable to execute the service for common resource|It occurs when there is an exception inside of common resource service.<br>Contact JEM administrator.|
|JEMG0038|ERROR|Unable to execute the service for jobs|It occurs when there is an exception inside of jobs service.<br>Contact JEM administrator.|
|JEMG0039|ERROR|Unable to execute the service for login|It occurs when there is an exception inside of login service.<br>Contact JEM administrator.|
|JEMG0040|ERROR|Unable to execute the service for nodes|It occurs when there is an exception inside of nodes service.<br>Contact JEM administrator.|
|JEMG0041|ERROR|Unable to execute the service for roles|It occurs when there is an exception inside of roles service.<br>Contact JEM administrator.|
|JEMG0042|ERROR|Unable to execute the service for statistics|It occurs when there is an exception inside of statistics service.<br>Contact JEM administrator.|
|JEMG0043|ERROR|Unable to execute the service for info|It occurs when there is an exception inside of info service.<br>Contact JEM administrator.|
|JEMG0044|ERROR|Routing Config "{0}" doen't exist|It occurs when routing config is not defined.<br>Contact JEM administrator.|
|JEMG0045|ERROR|Unable to execute the service for GFS|It occurs when there is an exception inside of gfs service.<br>Contact JEM administrator.|
|JEMG0046|ERROR|Unable to execute the service for RoutingConfig|It occurs when there is an exception inside of routing config service.<br>Contact JEM administrator.|
|JEMG0047|ERROR|Inconsistent entity: current: {0}, modified {1}|It occurs when you are trying to modify an entity that someone else has already chanegd and saved.<br>reapply own updates to new instance.|
|JEMG0048|ERROR|Unable to submit job. Exception: "{0}" |It occurs when it wasn't able to put the job in checking JCL queue. Please check persistent engine (database down) and contact your JEM administrator.|
|JEMG0049|ERROR|Unable to upload file. Exception: "{0}" |It occurs when it wasn't able to upload a file. Please contact your JEM administrator.|
|JEMG0050|ERROR|Unable to create certificate. Parameter "{0}" is missing|It occurs when it wasn't able to upload a certificate or userid. Please contact your JEM administrator.|
|JEMG0051|ERROR|Unable to add certificate. Exception: "{0}" |It occurs when it wasn't able to add a certificate and userid. Please contact your JEM administrator.|
|JEMG0052|INFO|Alias "{0}" has been correctly created|Returns the successful creation of alias.|
|JEMG0053|INFO|Job has been correctly submitted. The job ID is "{0}" |Returns the successful submit of job, reporting the job id.|
|JEMG0054|ERROR|Unable to call purge task for job {0} |It occurs when you try to pruge jobs by UI but the distributed executor failed. Please contact your JEM administrator.|
|JEMG0055|ERROR|Unable to execute the service for custom resource definition|It occurs when there is an exception inside of common resource service.<br>Contact JEM administrator.|
|JEMG0056|ERROR|Error in multicast service|It occurs when there is an exception in the multicast service.|
|JEMG0057|WARNING|Received from host {0} unknown message on JEM multicast group {0}:{1}. Unknown message: {2}|It occurs when we received an unknown message on JEM multicast group and port.|
|JEMG0058|INFO|Received from host {0} JEM cluster nodes addresses: {1}|It occurs when we received the list of nodes of JEM cluster from the JEM multicast service.|
|JEMG0060|INFO|{0} service {1}.|It occurs when a service change status.|
|JEMG0061|WARNING|Unable to stop {0} service gracefully.|It occurs when a service can't be stopped gracefully.|
|JEMG0062|WARNING|No JEM Cluster detected try again in {0} seconds.|It occurs when the web application cannot connect to the JEM cluster probably because is down.|
|JEMG0063|ERROR|Unable to call executor {0}.|It occurs when the web application is not able to call an executor.<br> Please have a look to generated exception.|
|JEMG0064|ERROR|Unable to indent document {0}.|It occurs when the web application try to indent a document but it receives an error.<br> Please have a look to generated exception.|
|JEMG0065|ERROR|Unable to execute the service for certificates management|It occurs when there is an exception inside of certificate manager.<br>Contact JEM administrator.|
|JEMG0066|INFO|The sleeping thread {0} was unexpectedly interrupted|It occours when a thread that was sleeping is interrupted for some reasons|
|JEMG0067|ERROR|Unable to call executor. Cause: {0}.|It occurs when the web application is not able to call an executor.<br> Please have a look to generated exception.|
|JEMG0068|INFO|Keystore file "{0}" has been read from system property "{1}"|It occurs when the web application is started and the key store to connect to JEM cluster is mandatory. Informs that the file path is read by system property.|
|JEMG0069|INFO|Keystore file "{0}" has been read from Halzelcast config, absolute path|It occurs when the web application is started and the key store to connect to JEM cluster is mandatory. Informs that the file absolute path is read by Hazelcast configuration file.|
|JEMG0070|INFO|Keystore file "{0}" has been read from Halzelcast config, relative path|It occurs when the web application is started and the key store to connect to JEM cluster is mandatory. Informs that the file relative path is read by Hazelcast configuration file and uses the ServletContext to read the file.|</tbody></table>

##Ant messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMA0001|ERROR|Data path is null|It occurs when the system property <pre><code>jem.data</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMA0002|ERROR|Data description "{0}" not found|It occurs when a data description is not defined in JCL but the program needs for it.<br> Please check JCL data description definition.|
|JEMA0003|ERROR|Unable to create a data description implementation|It occurs when a data description implementation method throw an exception.<br> Please check JCL data description definition.|
|JEMA0004|ERROR|RMI port is null|It occurs when the system property <pre><code>jem.rmi.port</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMA0005|ERROR|Data description doesn't have 'name' attribute|It occurs when a data description in JCL does't have <pre><code>name</code></pre> attribute.<br>Check data description definition.|
|JEMA0006|ERROR|Data description "{0}", disposition "{1}" : MultiDataset is not allowed in STEP-EXEC|It occurs when you try to define a data description with many datasets and this is possibile because the datasets are cahnged in environment variables and not in a list.<br>Check data description definition.|
|JEMA0007|ERROR|Output path is null|It occurs when the system property <pre><code>jem.output</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMA0008|ERROR|Data description "{0}", disposition "{1}" : Disposition wrong with a multi: only SHR is allowed|It occurs when you try to access to data description with many datasets without using SHR disposition.<br>Check data description definition.|
|JEMA0009|ERROR|Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a reference: only SHR is allowed|It occurs when you try to access to data description reference without using SHR disposition which is mandatory.<br>Check data description definition.|
|JEMA0010|ERROR|Data description "{0}", "{1}" : Dataset doesn't exist|It occurs when you try to access to a dataset which doesn't exist.<br>Check data description definition or file system.|
|JEMA0011|ERROR|Data description "{0}", disposition "{1}", "{2}" : File not found|It occurs when you try to access to file which is not found.<br>Check data description definition or file system.|
|JEMA0012|ERROR|Data description "{0}", disposition "{1}", "{2}" : Dataset is not a reference|It occurs when you try to access to a reference but dataset is not a reference.<br>Check data description definition.|
|JEMA0013|ERROR|Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a temporary file: only NEW is allowed|It occurs when you try to access to temporary dataset without using NEW disposition which is mandatory.<br>Check data description definition.|
|JEMA0014|ERROR|Data description "{0}", disposition "{1}" : Dataset doesn't have 'name' attribute|It occurs when you try to define a data set without <pre><code>name</code></pre> attribute.<br>Check data description definition.|
|JEMA0015|ERROR|Data description "{0}", disposition "{1}", "{2}" : Dataset already exists|It occurs when you try to access to dataset using NEW disposition but the data set already exists.<br>Check data description definition and file system.|
|JEMA0016|ERROR|Data description name "{0}" is not a OutputStream instance but "{1}"|It occurs when data description is not a output stream, as expect<br>Check JCL definition.|
|JEMA0017|ERROR|Data description name "{0}" is not a InputStream instance but "{1}"|It occurs when data description is not a input stream, as expect<br>Check JCL definition.|
|JEMA0018|ERROR|Data description "{0}" is missing|It occurs when a mandatory data description is not defined in JCL.<br>Check data description definition.|
|JEMA0019|ERROR|Shell is not defined|It occurs when a shell script task is defined but the shell to use is missing.<br>Check JCL task definition.|
|JEMA0020|ERROR|Data source value is empty|It occurs when you try to define a data set using data source attribute which is empty even if defined.<br>Check data description definition.|
|JEMA0021|ERROR|Data source name attribute is empty|It occurs when you try to define a data source but the name attribute is empty even if defined.<br>Check data source definition.|
|JEMA0022|ERROR|Data source resource attribute is empty|It occurs when you try to define a data source but the resource attribute is empty even if defined.<br>Check data source definition.|
|JEMA0023|ERROR|Lock name attribute is empty|It occurs when you try to define a lock but the name attribute is empty even if defined.<br>Check lock definition.|
|JEMA0024|ERROR|Task "{0}" is not present in the procedure "{0}": overriding is not allowed|It occurs when you try to override a task inside a procedure but the task is not defined in procedure definition.<br>Check procedure definition.|
|JEMA0025|ERROR|Only one nested element allowed|It occurs when you try to define more than one task inside of procedure definition.<br>use <pre><code>SEQUENTIAL</code></pre> tasks of ANT if more than one task is needed.|
|JEMA0026|ERROR|'addTask' method is called with a task that is not an unknown element but is a "{0}" |It occurs when you try to define a task inside a procedure but the task is not a UnknownElement.<br>Check ANT log because this is ANT internal error.|
|JEMA0027|ERROR|Data source is not well defined: 'resource' is null|It occurs when data source element doesn't contain <pre><code>resource</code></pre>.<br>Check JCL data source definition.|
|JEMA0028|ERROR|Access to "{0}" is not allowed|It occurs when you try to access to a resource but you're not authorized.<br>Check permissions on resources that job user has got.|
|JEMA0029|ERROR|Key  "{0}" for resource  "{1}" can not be overrided|It occurs when you try to override a property which is defined as not overridable.<br>Check resource definition.|
|JEMA0030|ERROR|Resorce "{0}" with type "{1}" is not supported|It occurs when you try to use a resource which has go a type not supported.<br>Check with JEM administrator which types of resources are available.|
|JEMA0031|ERROR|Job name is null|It occurs when the job name is missing.<br>Check JCL and fill name attribute project element or use <pre><code>jem.job.name</code></pre> property.|
|JEMA0032|ERROR|Property "{0}" must be job, step or task, instead of "{1}"|It occurs when the <pre><code>jem.job.lockingScope</code></pre> property is wrong.<br>Check JCL using the right locking scope.|
|JEMA0033|INFO|Job is using "{0}" locking scope.|It informs what kind of locking scope the job is using.|
|JEMA0034|INFO|Data description instance: "{0}"|It informs what data description is currently used.|
|JEMA0035|INFO|Data source instance: "{0}"|It informs what data source is currently used.|
|JEMA0036|ERROR|Unable to complete storing GDG : {0}|It occurs when an exception is thrown during the commit phase on GDG.<br>Check with JEM adnimistrator.|
|JEMA0037|ERROR|Unable to unbind resources from JNDI: {0}|It occurs when an exception is thrown during the unbind phase of JNDI resources.<br>Check with JEM adnimistrator.|
|JEMA0038|ERROR|RMI object {0} is not binded|It occurs when it tries to get object by RMI but is not binded.<br>Check with JEM adnimistrator.|
|JEMA0039|ERROR|Security Manager already instantiated.|It occurs when it tries to get a new batch security manager but is already instantiated.<br>Check with JEM adnimistrator.|
|JEMA0040|ERROR|Error while starting job {0}|It occurs when for any exception, ANT is stopped during the initialization phase.<br>Check with JEM adnimistrator.|
|JEMA0041|ERROR|Dataset name attribute is empty|It occurs when you try to define a dataset but the name attribute is empty even if defined.<br>Check lock definition.|
|JEMA0042|INFO|Sort is using the following comparator class: {0}|It occurs when you are using SORT utility. It show which comparator class is used.|
|JEMA0043|INFO|Sort is using default comparator class|It occurs when you are using SORT utility without any comparator. It uses the default comparator.|
|JEMA0044|WARNING|Unable to load sort statements from COMMAND data description: {0}|It occurs when you are using SORT utility but you don't put any command. It uses the default comparator.|
|JEMA0045|INFO|Sort statements from COMMAND data description: {0}|It occurs when you are using SORT utility. It shows the commands to use to sort.|
|JEMA0046|WARNING|Syntax error parsing sort statement "{0}": {1}|It occurs when you are using SORT utility and commands contain some mistakes.<br> Please check the syntax of your command.|
|JEMA0047|ERROR|JCL Validation error, look:"{0}"|It occurs when JCL validation fails. <br>Check JCL definition.|
|JEMA0048|ERROR|JCL validator file not found, look:"{0}"|It occurs when the file is not found<br>Check definition.|
|JEMA0049|ERROR|JCL validator file has an invalid value, look:"{0}"|It occurs when the file name has an invalid value<br>Check definition.|
|JEMA0050|ERROR|JCL validator did not find a SAX-compatible TransformerFactory|It occurs when there isn't a SAX-compatible TransformerFactory<br>Check xalan library.|
|JEMA0051|INFO|JCL validator successfully loaded with "{0}"|Annunce to have successfully loaded the xslt validator.|
|JEMA0052|ERROR|WrapperTask accepts ONLY a ANT task|It occurs when you added more than a ANT task to a wrapper task.<br>Please check JCL defintion.|
|JEMA0053|ERROR|Binary path is null|It occurs when the system property <pre><code>jem.bianry</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMA0054|ERROR|COMMAND attribute is not allowed|It occurs when the ExecBinaryTask is used but COMMAND is not allowed.<br> Please use EXECUTABLE.|
|JEMA0055|ERROR|EXECUTABLE attribute is missing|It occurs when the ExecBinaryTask is used but EXECUTABKE is missing.<br> Please use EXECUTABLE.|
|JEMA0056|ERROR|{0} is not supported|It occurs when the ExecBinaryTask is used but operating system is not supported.|
|JEMA0057|ERROR|Unable to load JCL validator from "{0}"|It occurs when the validator engine is not able to load validator file.<br>Please check validator file defintion.|
|JEMA0058|WARNING|Unable to parse sort statements from COMMAND data description.|It occurs when you are using SORT utility but you had got an error parsng or reading statement. It uses the default comparator.|
|JEMA0059|ERROR|Unable to create internal lock manager.|It occurs when you are not able to create a locker which should lock resourcess.<br>Please contact your JEM administrators.|
|JEMA0060|ERROR|Unable to get lock for resources.|It occurs when you are not able to get lock for requested resources.<br>Please contact your JEM administrators.|
|JEMA0061|ERROR|Unable to unlock resources.|It occurs when you are not able to unlock resources.<br>Please contact your JEM administrators.|
|JEMA0062|INFO|"{0}" bytes have been written|It occurs when the copy task is ended, showing how many bytes have been written.|
|JEMA0063|ERROR|{0} parameter missing|It occurs when an attribute is missing but mandatory.<br>Please check your ANT task.|
|JEMA0064|ERROR|GfsManager instance is null|It occurs when GFS manager is null. If happems, there is an internal error.<br>Please contact your JEM administrators.|
|JEMA0065|INFO|{0} files have been uploaded|It occurs when the upload task is ended, showing how many files have been uploaded.|
|JEMA0066|WARNING|{0} files haven't been uploaded due to an error|It occurs when the upload task is ended, showing how many files haven't been uploaded.<br>Please see ANT task log.|
|JEMA0067|INFO|Destination GFS type:  "{0}" |It occurs when the upload task is started, showing the GFS type where the files will be uploaded.|
|JEMA0068|INFO|Local source folder:  "{0}" with {1} files to upload|It occurs when the upload task is started, showing the folder where the files are.|
|JEMA0069|INFO|Copying file "{0}" to JEM|It occurs when the upload task starts uploading a file to JEM.|
|JEMA0070|ERROR|Invalid meta data area: duplicated tag "{0}"|It occurs when the comments on the script to submit have got the begin element twice.<br />Please have a look to the script and metadata part.|
|JEMA0071|ERROR|Invalid meta data area: missing tag "{0}"|It occurs when the comments on the script to submit doesn't have some elements.<br />Please have a look to the script and metadata part.|
|JEMA0072|ERROR|Disposition is missing for data description "{0}"|It occurs when the dispostion of data description is missing.<br>Please have a look to JCL.|
|JEMA0073|ERROR|SYSOUT has been specified with a dataset for data description "{0}". Not allowed|It occurs when you put both SYSOUT and a DSN parameters for a data description.<br>Please have a look to JCL.|
|JEMA0074|ERROR|More than 1 dataset has been specified with DATASOURCE key word for data description "{0}". Not allowed|It occurs when you put both DATASOURE and more than 1 dataset for a data description.<br>Please have a look to JCL.|
|JEMA0075|ERROR|Dataset name and content are null for data description "{0}"|It occurs when you put nothing for a data description.<br>Please have a look to JCL.|
|JEMA0076|ERROR|PROPERTIES syntax error for data source "{0}"|It occurs when you put a wrong syntax for properteis for a data source.<br>Please have a look to JCL.|
|JEMA0076|WARNING|Java Task "{0}" has been changed setting attribute fork=false. |It occurs when you have a JAVA ANT task in your JCL defined with attribute fork=true. This is not allowed for security reason.<br>JEM overrides your configuration, setting the fork attribute to false.|</tbody></table>

##SpringBatch messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMS0001|ERROR|Data path is null|It occurs when the system property <pre><code>jem.data</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMS0002|ERROR|RMI port is null|It occurs when the system property <pre><code>jem.rmi.port</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMS0003|ERROR|Data description doesn't have 'name' attribute|It occurs when a data description in JCL does't have <pre><code>name</code></pre> attribute.<br>Check data description definition.|
|JEMS0004|ERROR|Data description "{0}", disposition "{1}" : MultiDataset is not allowed with ItemWriter|It occurs when you try to define a data description with many datasets to write and this is not allowed.<br>Check data description definition.|
|JEMS0005|ERROR|Output path is null|It occurs when the system property <pre><code>jem.output</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMS0006|ERROR|Data description "{0}", disposition "{1}" : Disposition wrong with a ItemReader: only SHR is allowed|It occurs when you try to access to data description with ItemReader without using SHR disposition.<br>Check data description definition.|
|JEMS0007|ERROR|Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a temporary file: only NEW is allowed|It occurs when you try to access to temporary dataset without using NEW disposition which is mandatory.<br>Check data description definition.|
|JEMS0008|ERROR|Data description "{0}", disposition "{1}" : Dataset doesn't have 'name' attribute|It occurs when you try to define a data set without <pre><code>name</code></pre> attribute.<br>Check data description definition.|
|JEMS0009|ERROR|Data description "{0}", disposition "{1}", "{2}" : Dataset already exists|It occurs when you try to access to dataset using NEW disposition but the data set already exists.<br>Check data description definition and file system.|
|JEMS0010|ERROR|Data description name "{0}" is not a OutputStream instance but "{1}"|It occurs when data description is not a output stream, as expect<br>Check JCL definition.|
|JEMS0011|ERROR|Data description name "{0}" is not a InputStream instance but "{1}"|It occurs when data description is not a input stream, as expect<br>Check JCL definition.|
|JEMS0012|ERROR|Data source value is empty|It occurs when you try to define a data set using data source attribute which is empty even if defined.<br>Check data description definition.|
|JEMS0013|ERROR|Data source name attribute is empty|It occurs when you try to define a data source but the name attribute is empty even if defined.<br>Check data source definition.|
|JEMS0014|ERROR|Data source resource attribute is empty|It occurs when you try to define a data source but the resource attribute is empty even if defined.<br>Check data source definition.|
|JEMS0015|ERROR|Lock name attribute is empty|It occurs when you try to define a lock but the name attribute is empty even if defined.<br>Check lock definition.|
|JEMS0016|ERROR|Data source is not well defined: 'resource' is null|It occurs when data source element doesn't contain <pre><code>resource</code></pre>.<br>Check JCL data source definition.|
|JEMS0017|ERROR|Access to "{0}" is not allowed|It occurs when you try to access to a resource but you're not authorized.<br>Check permissions on resources that job user has got.|
|JEMS0018|ERROR|Key  "{0}" for resource  "{1}" can not be overrided|It occurs when you try to override a property which is defined as not overridable.<br>Check resource definition.|
|JEMS0019|ERROR|Resorce "{0}" with type "{1}" is not supported|It occurs when you try to use a resource which has go a type not supported.<br>Check with JEM administrator which types of resources are available.|
|JEMS0020|ERROR|Job name is null|It occurs when the job name is missing.<br>Check JCL and fill name attribute project element or use <pre><code>jem.job.name</code></pre> property.|
|JEMS0021|ERROR|Property 'lockingScope' must be job' or 'step, instead of "{0}"|It occurs when the <pre><code>lockingScope</code></pre> property is wrong.<br>Check JCL using the right locking scope.|
|JEMS0022|INFO|Job "{0}" is using "{1}" locking scope.|It informs what kind of locking scope the job is using.|
|JEMS0023|INFO|Data description instance: "{0}"|It informs what data description is currently used.|
|JEMS0024|INFO|Data source instance: "{0}"|It informs what data source is currently used.|
|JEMS0025|ERROR|Unable to complete storing GDG : {0}|It occurs when an exception is thrown during the commit phase on GDG.<br>Check with JEM adnimistrator.|
|JEMS0026|ERROR|RMI object {0} is not binded|  |
|JEMS0027|ERROR|Security Manager already instantiated.|  |
|JEMS0028|ERROR|Error while starting job {0}|  |
|JEMS0029|ERROR|Dataset name attribute is empty|It occurs when you try to define a dataset but the name attribute is empty even if defined.<br>Check lock definition.|
|JEMS0030|ERROR|Data description "{0}", disposition "{1}" : Disposition wrong with a ItemWriter: SHR is not allowed|It occurs when you try to access to data description with ItemWriter using SHR disposition.<br>Check data description definition.|
|JEMS0031|ERROR|Resources instance is invalid. Must 1 but is {0}|It occurs when a item sets resources which are read by JCL but the container has more than 1 resource or null<br>Check data description definition.|
|JEMS0032|ERROR|Delegate is mandatory property to set. Instance is null|It occurs when a item doesn't have any delegate.<br>Check data description definition.|
|JEMS0033|ERROR|Input resource must not be null, must exists, must be readable and must be a Dataset.|It occurs when a item is not able to read the resource for one of described cases.<br>Check data description definition.|
|JEMS0034|ERROR|Reader must be open before it can be read|It occurs when a reader engine is null during the read phase.<br>Check how the item reader is called.|
|JEMS0035|ERROR|"{0}" bean is not defined|It occurs when JEM bean is not present in JCL.<br>Check JCL and add JEM bean defining all necessary attributes.|
|JEMS0036|ERROR|"{0}" bean is not a "{1}" bean instance but "{2}"|It occurs when for JEM bean it's defined a different class in JCL.<br>Check JCL and correct the JEM bean defintion using JemBean class.|
|JEMS0037|WARNING|Unable to create dataset implementation: {0}|It occurs when the reader is not able to create a dataset implementation.<br>Check JCL and correct the JCL or contact your JM administrator.|
|JEMS0038|ERROR|Unable to load data description "{0}", cause: "{1}"|It occurs when you are not able to create a data description implementation.<br>Check data description definition and generated exception.|
|JEMS0039|ERROR|Unable to get lock for resources.|It occurs when you are not able to get lock for requested resources.<br>Please contact your JEM administrators.|
|JEMS0040|ERROR|Unable to unlock resources.|It occurs when you are not able to unlock resources.<br>Please contact your JEM administrators.|
|JEMS0041|ERROR|Unable to create internal lock manager.|It occurs when you are not able to create a locker which should lock resourcess.<br>Please contact your JEM administrators.|
|JEMS0042|ERROR|Unable to notify change step status to JEM node.|It occurs when you are not able to send by RMI the change step status.<br>Please contact your JEM administrators.|
|JEMS0043|ERROR|Unable to consume necessary information by JNDI context|It occurs when it is not able to access to JNDI.<br> Please check generated exception.|
|JEMS0044|ERROR|Unable to load GDG : {0}|It occurs when an exception is thrown during GDG information loading.<br>Check with JEM adnimistrator.|
|JEMS0045|ERROR|{0} ended with exception: {1}|It occurs when an exception is thrown during tasklet execution.|
|JEMS0046|INFO|Echo: {0}|It occurs when Echotasklet is running.|
|JEMS0047|ERROR|Unable to unbind resources from JNDI: {0}|It occurs when an exception is thrown during the unbind phase of JNDI resources.<br>Check with JEM adnimistrator.|
|JEMS0048|ERROR|Unable to create JNDI context: {0}|It occurs when an exception is thrown during the JNDI context creation.<br>Check with JEM adnimistrator.|
|JEMS0049|ERROR|Data description "{0}", disposition "{1}" dataset does not exist|It occurs when you try to access to dataset using a disposition different from NEWbut the data does not exists.<br>Check data description definition and file system.|
|JEMS0050|ERROR|Class "{0}" is not an instance of Runnable or without ToBeExecuted annotation|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job because is not a Runnable or without ToBeExecuted annotation.|
|JEMS0051|ERROR|Mandatory variable "className" is missing|It occurs when the JEM work item doesn't have all necessary parameter.<br>Check JCL.|
|JEMS0052|ERROR|Unable to load class "{0}"|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job|
|JEMS0053|INFO|"{0}" bytes have been written|It occurs when the copy task is ended, showing how many bytes have been written.|
|JEMS0054|ERROR|Class "{0}" does not have any public static void main method|It occurs whene the launcher can try to execute a java main class but the class does not have any main method.<br>Check the class  and the signature of main method.|</tbody></table>

##GDG component messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMD0001|ERROR|dd={0}, dsn={1} doesn't exist|  |
|JEMD0002|ERROR|dd={0}, dsn={1} Offset greater than 0 and not allowed in {2}|  |
|JEMD0003|ERROR|dd={0}, dsn={1} Offset equals or less than 0 and not allowed in NEW|  |
|JEMD0004|ERROR|dd={0}, dsn={1} exists|  |
|JEMD0005|ERROR|Relative position {0} is too high|  |
|JEMD0006|ERROR|File is null|  |
|JEMD0007|ERROR|{0} already exists|  |
|JEMD0008|ERROR|{0} unable to create generation 0|  |
|JEMD0009|ERROR|{0} unable to create directories|  |
|JEMD0010|ERROR|File {0} not found|  |
|JEMD0011|ERROR|{0} is not a directory|  |
|JEMD0012|ERROR|Last Generation is not an Integer: {0}|  |
|JEMD0013|ERROR|Last Generation is not setted|  |</tbody></table>

##License component messages (Enterprise Edition Only)##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEML0001|ERROR|File {0} is not a valid license {1}.|  |
|JEML0002|ERROR|File {0} contains the following license {1} that is for module {2} while you need a license for module {3}|  |
|JEML0003|ERROR|File {0} contains the following license {1} that has expired.|  |
|JEML0004|INFO|File {0} contains a valid license: {1}.|  |
|JEML0005|ERROR|Error while trying to read public key:{0} for license decryption.|  |
|JEML0006|ERROR|Public key {0} is not a valid key.|  |
|JEML0007|ERROR|License max number of nodes reached. Actual number of nodes in the cluster: {0}, max nodes in license: {1}.|  |
|JEML0008|INFO|Checking license...|  |
|JEML0009|ERROR|Unable to unmarshall XML license.|  |</tbody></table>

##ANT utilities messages (Enterprise Edition Only)##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMZ0001|INFO|{0} on "{1}" is ended. Complete file: {2}|It occurs when the indicated phase on gdg is completed.|
|JEMZ0002|WARNING|File "{0}" is not deleted|It occurs when during the cleanup phase it is not able to delete the indicated file.|
|JEMZ0003|INFO|File "{0}" is deleted|It occurs when during the cleanup phase the indicated file is deleted.|
|JEMZ0004|ERROR|"{0}" command syntax error in command "{1}" |It occurs when syntax of command is not correct.<br>Check command in JCL and correct it.|
|JEMZ0005|INFO|Generation "{0}" is created|It occurs when after the GDG defintion, an empty generation is created.|
|JEMZ0006|INFO|Generation key "{0}" is removed|It occurs when during the rebuild phase, the key is not longer valid and it must be removed from root.|
|JEMZ0007|INFO|File "{0}" with key "{1}" is added|It occurs when during the rebuild phase a new file with a specific key is added to root.|
|JEMZ0008|INFO|GDG "{0}" has got generation zero to "{1}"|It occurs when after rebuild phase a new generation 0 is set and saved to root.|
|JEMZ0009|INFO|Resource "{0}" XML definition is created|It occurs when a new resource is created and added to JEM.|
|JEMZ0010|ERROR|Data description name "{0}" is not a OutputStream instance but "{1}"|It occurs when data description is not a output stream, as expect.<br>Check JCL definition.|
|JEMZ0011|ERROR|Data description name "{0}" is not a InputStream instance but "{1}"|It occurs when data description is not a input stream, as expect.<br>Check JCL definition.|
|JEMZ0012|INFO|"{0}" resources XML definitions are created|It informs about how many resources defintions are created.|
|JEMZ0013|ERROR|Resource "{0}" is not removed|It informs that resource is not removed.|
|JEMZ0014|INFO|Resource "{0}" is removed|It informs that resource is removed.|
|JEMZ0015|INFO|Resource "{0}" is added|It informs that resource is added.|
|JEMZ0016|INFO|Resource "{0}" is replaced|It informs that resource is replaced.|
|JEMZ0017|ERROR|Source file doesn't contain any resource or resources object but "{0}" |It occurs when inside of file with all resources dfinitions doesn't contain all resources defintion.<br>Check the content of file.|
|JEMZ0018|INFO|User "{0}" added to role "{1}"|It informs that user is added to a role.|
|JEMZ0019|INFO|Role "{0}" is created|It informs that new role is created.|
|JEMZ0020|INFO|User "{0}" deleted from role "{1}"|It informs that user is deleted from a role.|
|JEMZ0021|ERROR|Manage <b>permission is not allowed</b>|It occurs when you try to add or remove '<b>' permission to anyone. This is not possible because ONLY administrators can have this permission.</b>|
|JEMZ0022|INFO|Permission "{0}" granted to role "{1}"|It informs that a new permission is assinged to a role.|
|JEMZ0023|INFO|Role "{0}" is removed|It informs that role is removed.|
|JEMZ0024|INFO|Permission "{0}" revoked from role "{1}"|It informs that a permission is revoked from a role.|
|JEMZ0025|INFO|Parsing command "{0}" |It informs that is parsing the indicated command line.|
|JEMZ0026|ERROR|"{0}" command is unknown: "{1}" |It occurs when syntax of command is unknown.<br>Check command in JCL and correct it.|
|JEMZ0027|ERROR|DATE and DAYS arguments are missing either|It occurs when both DATE and DAYS arguments are missing in stats collect task.<br>Check arguments in JCL and correct them.|
|JEMZ0028|ERROR|Class "{0}" is not an instance of "{1}", but "{2}"|It occurs when the class of transformer and loader is not of the right class.<br>Check transformer and loader implemented class.|
|JEMZ0029|INFO|Date is set to "{0}" and TransformAndLoader is set to "{1}" |It informs about the date what will use to load stats files and the transformer and loader class to use to compute the data.|
|JEMZ0030|WARNING|TransformAndLoader "{0}" throws an excpetion parsing record {1} : {2} |It occurs when the transformer and loader throws a exception during computing the sample at line indicated in MessageLevel.<br>Check if the sample is correct.|
|JEMZ0031|WARNING|The sample at record "{0}" is not XML well-formed : {1} |It occurs when the task is not able to read the sample at indicated record.<br>Check if the sample is XML well-formed.|
|JEMZ0032|WARNING|TransformAndLoader "{0}" skips file "{1}" |It occurs when the transformer and loader skips to compute the file.<br>Check if the transformer and loader has a correct business logic.|
|JEMZ0033|ERROR|Statistics folder "{0}" doesn't exist|It occurs when the folder used by JEM to save stats files doesn't exists.<br>Check in global file system the folder 'stats' or the log of JEM node if any exceptions occurred.|
|JEMZ0034|INFO|Collected and managed "{0}" files|It shows how many files have been managed by task.|
|JEMZ0035|ERROR|Property "{0}" hasn't got any 'hash' attribute|It occurs when a property is set as crypted but the hash, used to check it, is missing.<br>Check the resource property definition.|
|JEMZ0036|ERROR|Property "{0}" hasn't got any value|It occurs when a property is set but its value is null.<br>Check the resource property definition.|
|JEMZ0037|ERROR|Permission "{0}" is not defined|It occurs when you try to add/revoke a permission that doesn't exist.<br>Check command.|
|JEMZ0038|ERROR|Attribute  "license" is missing|It occurs when you did not put any license file. Please check the file name of license and put it in persistence path, adding licence attribute.|
|JEMZ0039|ERROR|License file  "{0}" does not exist|It occurs when you did not put a valid license file which does not exist. Please check the file name of license and put it in persistence path.|
|JEMZ0040|ERROR|Unable to create "{0}" generation druing rebuild by root phase|It occurs when it's unable to create the generation file (empty) during the rebuild of GDG. Please check the GDG path on GFS and its consistency.|
|JEMZ0041|INFO|Current GDG root content: {0}|It occurs after GDG clean up.|
|JEMZ0042|ERROR|Class "{0}" is not an instance of "{1}", but "{2}"|It occurs when the class of job output archive is not of the right class.<br>Check job output archive implemented class.|
|JEMZ0043|INFO|Job Output Archive is set to "{0}" |It informs about job output archive class to use to compute the job data.|
|JEMZ0044|ERROR|Unable to remove job "{0}" from output queue|It occurs when the job output archive task wasn't able to remove the job from queue.<br>Check node log and contact JEM administrators.|
|JEMZ0045|WARNING|Job "{0}" is not removed by JobOutputArchive decision|It occurs when the job output archive plugin return 'false' because it decided to maintain the job.|
|JEMZ0046|ERROR|JobOutputArchive invocation error with job "{0}" |It occurs when the job output archive plugin return an exception.<br>Please check the job output archive plugin.|
|JEMZ0047|INFO|Job "{0}" has been archived|It informs about job has been correctly archived.|
|JEMZ0048|INFO|{0} jobs has been archived on {1}|It informs about how many jobs have been correctly archived on all candidated ones.|
|JEMZ0049|ERROR|Invalid parameter {0}: is not a valid generation|During a delete or rename of GDG command, an invalid generation is past. Please check jcl GDG command.|
|JEMZ0050|ERROR|Invalid parameter {0}: does not exist|During a delete or rename of GDG command, a generation which does not exist is past. Please check jcl GDG command.|
|JEMZ0051|INFO|File "{0}" is renamed in "{0}"|It occurs when a rename of GDG generation ends correctly.|
|JEMZ0052|ERROR|File "{0}" is not renamed|GDG command hasn't been able to rename a GDG generation. Please check jcl GDG command and file system.|
|JEMZ0053|INFO|{0} node(s) drained|It shows a number of nodes which has been drained after a command.|
|JEMZ0054|INFO|{0} node(s) started|It shows a number of nodes which has been started after a command.|
|JEMZ0055|INFO|Certificate with alias "{0}" is added|It informs that certificate with given alias is added.|
|JEMZ0056|INFO|Certificate with alias "{0}" is removed|It informs that certificate with given alias is removed.|
|JEMZ0057|WARNING|Statistics manager is disabled|It occurs when JEM has not activated the statistics storing on file system.<br>Check JEM environment configuration file.|</tbody></table>

##GRS component messages (Enterprise Edition Only)##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMV0001|INFO|You can't override GrsRequestLock instance.|It occurs when programmatically you call <pre><code>setRequest</code></pre> method.|</tbody></table>

##JPPF component messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMJ0001|ERROR|Runnable class name attribute is null and is not allowed|It occurs when runnable class name attribute is missing.<br>Please check JCL definition.|
|JEMJ0002|ERROR|Runnable class {0} must be {1} or {2} instance|It occurs when runnable class is neither a Runnable nor a JPPFTask.<br>Please check JCL definition and runnable class implementation.|
|JEMJ0003|INFO|Job {0} is submitted on JPPF grid|Informs that the job has been submitted on JPPF grid.|
|JEMJ0004|INFO|{0} is executed on node {1} |Informs that the task has been excuted on JPPF grid.|
|JEMJ0005|ERROR|{0} ended with exception: {1}|It occurs when runnable is ended with some errors.<br>Please check output to find the error.|
|JEMJ0006|INFO|{0} ended providing the following result: {1}|Informs that task is ended and shows the result provided from task.|
|JEMJ0007|INFO|{0} ended without any result|Informs that task is ended, without any result.|
|JEMJ0008|ERROR|Host or port definition is missing: {0}|It occurs when you defined port vwithout host or viceversa.<br>Please check JCL and add the missing attribute.|
|JEMJ0009|ERROR|String reference addr {0} is missing|It occurs when JEM is trying to create a JPPF resource but there is any property.<br>Please check JPPF resource definition.|
|JEMJ0010|ERROR|Resource "{0}" is a "{1}" instance instead of "{2}"|It occurs when JNDI factory for JPPF create an object of a wrong type.<br>Please check JPPF resource definition.|
|JEMJ0011|ERROR|Bean with JPPF configuration is missing|It occurs when SpringBatch bean to configure JPPF is missing.<br>Please check SpringBtach JCL.|
|JEMJ0012|ERROR|{0} ended without any result|It occurs before merging when result is null.<br> Please check with JEM administrator.|
|JEMJ0013|ERROR|Delimiter is defined but chunkableDataDescription is missing|It occurs when you defined the delimiter to read chunks but no input datadescription is passed.<br> Please check your JCL JPPF task.|
|JEMJ0014|ERROR|DataDescription "{0}" is in disposition SHR and is not allowed|It occurs when you defined the mergedDataDescription parameter but is defined in SHR. It couldn't be due to you must write the file.<br> Please check your JCL JPPF task.|
|JEMJ0015|ERROR|DataDescription "{0}"  is not in disposition SHR and is not allowed|It occurs when you defined the chunkableDataDescription parameter but is not defined in SHR. It couldn't be due to you must read the file.<br> Please check your JCL JPPF task.|
|JEMJ0016|ERROR|DataDescription "{0}"  is multidataset but only singledataset is allowed|It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is more than a dataset. It couldn't be due to you must read a single file.<br> Please check your JCL JPPF task.|
|JEMJ0017|ERROR|DataDescription "{0}"  is a datasource link and is not allowed|It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is linked to a datasource. It couldn't be due to you must read a single file.<br> Please check your JCL JPPF task.|
|JEMJ0018|ERROR|DataDescription "{0}"  is inline and is not allowed|It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is a inline dataset. It couldn't be due to you must read a single file.<br> Please check your JCL JPPF task.|
|JEMJ0019|ERROR|DataDescription "{0}"  is missing|It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is not defined.<br> Please check your JCL JPPF task.|
|JEMJ0020|INFO|Delimiter "{0}" used for chunking|It informs about the delimiter used to creates the chunks.|
|JEMJ0021|INFO|Chunks {0} |It informs about the list of chunks.|
|JEMJ0022|INFO|Temporary file "{0}" used for task {1} for merging |It informs about the temporary file created and passed to task, necessary for emrging after computing.|
|JEMJ0023|INFO|{0} tasks has been created to be executed in grid|It informs about how many tasks has been created.|
|JEMJ0024|INFO|Merge phase is starting|It informs that merging is starting.|
|JEMJ0025|INFO|{0} has been merged, {1} bytes written|It informs that merging is starting.|
|JEMJ0026|INFO|Merge phase is ended|It informs that merging is ended.|
|JEMJ0027|ERROR|Both delimiter and delimiterString attribute are defined and is not allowed|It occurs when both 'delimiter' and 'delimiterString' are defined. Please check JCL.|
|JEMJ0028|ERROR|Unable to submit JPFF job|It occurs when JPPF client is not able to submit the job.<br> Please check generated exception.|
|JEMJ0029|ERROR|Merge phase is ended with exception: {0}|It occurs when it is not able to merge the results of all tasks.<br> Please check generated exception.|
|JEMJ0030|ERROR|Unable to create the JPPF job|It occurs when it is not able to create JPPF job, accessing to JNDI or JPPF internal exception.<br> Please check generated exception.|
|JEMJ0031|ERROR|Unable to create JPPF job, accessing to chunks utility|It occurs when it is not able to chunk the files.<br> Please check generated exception.|
|JEMJ0032|ERROR|Unable to consume necessary information by JNDI context|It occurs when it is not able to create JPPF job, accessing to JNDI or JPPF internal exception.<br> Please check generated exception.|
|JEMJ0033|ERROR|Unable to get files stream|It occurs when it is not able to create input or output stream for files.<br> Please check generated exception.|</tbody></table>

##Resource component messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMR0001|ERROR|The resource template location is missing.|It occurs if the resource template location is missing or value is null inside of XmlConfigurationResourceDefinition.<br>In particular it means that the annotation @ResourceTemplate has'nt been used inside the resource definition class.<br>An exception is thrown.<br>Check the resource definition class.|
|JEMR0002|ERROR|Configuration resource template location "{0}" does not exist.|It occurs if the resource template location for the resource User interface (specified in the log) does not exist.<br>An exception is thrown.<br>Check the resource definition class.|
|JEMR0003|ERROR|Error loading ResourceTemplate.|It occurs if there is a problem loading the resource template for the resources User interface.<br>No exception is thrown, but this error is logged.<br>Check if the resource template location and correct it. Automatically it will be reloaded, so no node restart is needed.|
|JEMR0004|ERROR|Type of resource is null|It occurs if the type of resource is missing.<br>Please check your resource definition class, adding @ResourceMetaData annotation.|
|JEMR0005|ERROR|Error reading resource template "{0}".|It occurs if there is a problem reading the resource template for the resources User interface.<br>An exception is thrown.<br>Check if the resource template is an XML well formed and correct it.|
|JEMR0007|ERROR|Error building: {0}. {1} is null. It is mandatory.|It occurs when building the descriptor {0} the following thing is null.<br>An exception is thrown.<br>Check the log and the resource template. In the log the cause is written, so it is possible to correct the error.|
|JEMR0008|ERROR|Type of field not found: {0}.|It occurs when building a field descriptor the type of the field template is unknown.<br>An exception is thrown.|
|JEMR0009|ERROR|List field must have at least one value!|It occurs when building a list field descriptor the list field template has no values.<br>An exception is thrown.<br>Check the resource template xml and add at least one value.|
|JEMR0010|ERROR|In a SingleSelectableListFieldTemplate the default value "{0}" must be contained inside the list of values.|It occurs when building a SingleSelectableListFieldTemplateDescriptor the default value is not contained inside the list of values.<br>An exception is thrown.<br>Check the resource template xml and change the default value or add it in the list of values.|
|JEMR0011|ERROR|Configured resource definition "{0}" is not an instance of ResourceDefinition|Display the class name which wasn't able to be loaded.<br> Check the class name and classpath of JEM node because is not a ResourceDefinition.|
|JEMR0012|ERROR|Impossible to add Configured resource definition: "{0}" is null.|It occurs adding a Configured resource definition because the value is null. <br>Check the JEM node configuration and the classes added.|
|JEMR0013|ERROR|Impossible to get Configured resource definition: "{0}" is null.|It occurs getting a Configured resource definition because the value is null.|
|JEMR0014|ERROR|Resource type "{0}" not found inside the Configured resource definitions.|It occurs getting a Configured resource definition because the resource type is not configured.<br>Check the JEM node configuration and the classes added.|
|JEMR0015|ERROR|Unable to load class "{0}"|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node.|
|JEMR0016|INFO|ResourceDefinition "{0}" of type "{1}" loaded|Display the ResourceDefinition loaded.|
|JEMR0017|ERROR|No resource template is configured for Resource"{0}". Add template in configuration.|It occurs getting the ResourceDescriptor associated to a resource when no resource template xml is configured. Add template file in configuration|
|JEMR0018|ERROR|Impossible to find Configured resource definition: "{0}" is null.|It occurs finding a Configured resource definition because the value is null.|
|JEMR0019|WARNING|Removed resource "{0}" of type "{1}": type no longer exists!|It occurs when the sturtup phase of jem is found a resource of type no longer existing: it is removed.|
|JEMR0020|INFO|Loaded ResourceDescriptor from "{0}".|It occurs when a resource template has been loaded.|
|JEMR0021|INFO|Loading ResourceDescriptor for resource type "{0}" from "{1}".|It occurs when the ResourceDescriptor is loaded from a source.|
|JEMR0022|ERROR|List Field must be the only one field in a section!|It occurs when someone defines in the template xml file a section containing a List Field and other fields. List Field must be the only one field in a section.|
|JEMR0023|ERROR|Found duplicate resource with type "{0}". Check the configuration.|It occurs when you try to load more than one resource with the same type|
|JEMR0024|WARNING|Changing a resource definition type from "{0}" to "{1}", it was not possible to clean the resources of the old type!|It occurs when changing the type of a resource definition it was not possible to remove the resource of the old type|
|JEMR0025|INFO|Changed the resource definition type from "{0}" to "{1}".|It occurs when changing the type of a resource definition.|
|JEMR0026|INFO|Deleted all resources of type: "{0}".|It occurs when a resource type is deleted: all corresponding resources must be removed.|
|JEMR0027|WARNING|Mode "{0}" is not valid. A classpath mode is used|It occurs when a resource template is defined to be loaded from a wrong source. The valid sources are classpath, filesystem and url.<br>Check the resource definition class.|
|JEMR0028|ERROR|Unable to get registry from {0}:{1}|It occurs creating a RMI object accessing to the registry. Please check the inner exception.|</tbody></table>

##Notification engine messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMN0001|ERROR|Wrong email address "{0}".|Email address defined in JCL for notification is not well-formed|
|JEMN0002|ERROR|No email address found: all mail addresses are wrong.|It occurs if in the JCL all the email addresses (the recipients of the notification email of the end of the job) are not well formed. <br>An exception is thrown.<br> Check all the email addresses in the JCL and correct them.|
|JEMN0003|ERROR|No email address found as destination of the email.|It occurs if the email to send has no email address as destination recipients. <br>It is used inside the email Factory and inside the EmailNotifier. <br>An exception is thrown.<br>Now this log will not occur, because for now only the EmailEndJobListener extends EmailNotifier.<br>EmailEndJobListener immediately checks if in the JCL there is at least one email addresses, if there is none it only<br>logs there is no email address and does nothing.|
|JEMN0004|ERROR|Error creating email text with text template: [{0}].|It occurs if there is a problem substituting the values of the fields of the Job and of the NodeInfo inside the text of the notification email of the end of the job.<br>An exception is thrown.<br>Check the email template file. Check if the email text template is well formed. The variables inside the template are so done: ${variable name}, for example ${jem.job.startedTime}.|
|JEMN0005|ERROR|Error creating email subject with subject template: [{0}].|<br>It occurs if there is a problem substituting the values of the fields of the Job and of the NodeInfo inside the subject of the notification email of the end of the job.<br>An exception is thrown.<br>Check the email template file. Check if the email subject template is well formed. The variables inside the template are so done: ${variable name}, for example ${jem.job.startedTime}.|
|JEMN0006|ERROR|Wrong email template file directory: "{0}".|It occurs if the email template file for the Job end notification is configured not properly inside EmailEndJobListener configuration.<br>In particular it means that the directory of the template file (specified in the log: {0}) does not exist or is the root directory, for example '/emailTempateFile.xml' or 'emailTempateFile.xml' or '/dir/emailTempateFile.xml' if 'dir' doesn't exist.<br>An exception is thrown.<br>Check the EmailEndJobListener configuration, in particular the property: 'jem.emailTemplateFile'. Correct it.|
|JEMN0007|WARNING|Configuration email template file "{0}" does not exist. Create new email template file "{0}" inside directory: "{1}".|It occurs if the email template file for the Job end notification (specified in the log: {0}) inside EmailEndJobListener configuration does not exist.<br>No exception is thrown, but this warning is logged.<br>Check the EmailEndJobListener configuration, in particular the property: 'jem.emailTemplateFile'. Write an existing email template file, and automatically it will be loaded, so no node restart is needed.|
|JEMN0008|ERROR|Error loading EmailTemplate.|It occurs if there is a problem loading the email template file for the Job end notification.<br>No exception is thrown, but this error is logged.<br>Check if the email template file is an XML well formed and correct it. Automatically it will be reloaded, so no node restart is needed.|
|JEMN0009|ERROR|Error starting automatic control for email template file changes. The template file is: "{0}".|It occurs if there is an error trying to start the automatic control for email template file changes.<br>It may occurs if the automatic control is already started, or if there is a problem initializing the directory Observer that checks directory changes. It is a system error.|
|JEMN0010|ERROR|Error reading email template file "{0}".|It occurs if there is a problem reading the email template file for the Job end notification (specified in the log: {0}).<br>An exception is thrown.<br>Check if the email template file is an XML well formed and correct it. Automatically it will be reloaded, so no node restart is needed.|
|JEMN0011|WARNING|The email template xml file "{0}" has been deleated, using previous EmailTemplate. Create new email template file "{0}" inside directory: {1}.|<br>It occurs if someone delete the email template file for the Job end notification (specified in the log: {0}).<br>No exception is thrown, but this warning is logged.<br>Create a new email template xml file in the correct directory, and automatically it will be reloaded, so no node restart is needed.|
|JEMN0012|ERROR|{0} not configured. It must have a value.|It occurs when the following things (specified in the log: {0}) are not configured:<br>- the email template file for the Job end notification: property 'jem.emailTemplateFile' inside EmailEndJobListener configuration<br>- the from user address of the email of the Job end notification: the tag 'from-user-email-address' inside the email template file<br>- the Email Server: property 'jem.emailServer' inside EmailEndJobListener configuration<br>In case of 'email template file' missing no exception is thrown, but this error is logged. In the other cases<br>an exception is thrown.<br>To correct the problem, respectively:<br>- add or fill the property 'jem.emailTemplateFile' inside EmailEndJobListener configuration and restart the node<br>- add or fill the the tag 'from-user-email-address' inside the email template file no node restart is needed<br>- add or fill the property 'jem.emailServer' inside EmailEndJobListener configuration and restart the node|
|JEMN0013|ERROR|{0} is null.|It occurs when the following thing (specified in the log: {0}) is null:<br>- the email to send: some problem occurred before the process of email sending, it depends on other errors.<br>An exception is thrown.<br>Check the log and the configuration. In the log the cause is written, so it is possible to correct the error.|
|JEMN0014|WARNING|The email has no {0}.|It occurs when the following things (specified in the log: {0}) are not configured:<br>- the subject of the email of the Job end notification: the tag 'subject' inside the email template file<br>- the text of the email of the Job end notification: the tag 'text' inside the email template file<br>No exception is thrown, but this warning is logged.<br>To correct the problem, respectively:<br>- add or fill the the tag 'subject' inside the email template file<br>- add or fill the the tag 'text' inside the email template file|
|JEMN0015|INFO|Email {0} <br>sent properly.|This log informs you that the email of the Job end notification was successfully sent.<br>It writes in the log all the properties of the email sent.<br>No exception is thrown, but this information is logged.|
|JEMN0016|ERROR|Problems sending email: {0} <br>.|It occurs when there is a problem sending the email of the Job end notification, with the cause of the error specified in the log: {0}.<br>For example it may occurs if the email server is down or wrong, or if SMTP port is not configured properly or if the configuration is not correct:<br>email server need SSL or TLS protocol, but they are not configured or there is no user configured(properties 'jem.isSSLProtocol', 'jem.isTLSProtocol', 'jem.authorization.userid' and 'jem.authorization.password' inside EmailEndJobListener configuration)<br>An exception is thrown.<br>The cause of the error specified in the log may suggest how to solve the problem.<br>If it is a configuration problem check the EmailEndJobListener configuration properties:<br>- jem.emailServer<br>- jem.smtpPort<br>- jem.isSSLProtocol<br>- jem.isTLSProtocol<br>- jem.authorization.userid<br>- jem.authorization.password|
|JEMN0017|INFO|{0}|This logs is used to write all the properties of the EmailNotifier:<br>- Email Server<br>- SMTP Port<br>- Is SSL<br>- Is TLS<br>- Bounce Address<br>No exception is thrown, but this information is logged.<br>It is general because it may be used for different purposes.|
|JEMN0018|WARNING|The Jcl of the Job has no notification email addresses|It occurs if in the JCL there is no email address as destination of the Job end notification.<br>No exception is thrown, but this warning is logged.<br>Add at least one email address in the JCL if job end notification is needed.|</tbody></table>

##IO messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMI0001|ERROR|Negative initial size: {0}.|  |
|JEMI0002|ERROR|Invalid parameters for write: start offset = {0}, number of bytes to write={1}, data length = {2}.|  |
|JEMI0003|ERROR|Encoding must not be null.|  |
|JEMI0004|ERROR|Stream Closed.|  |</tbody></table>

##Utility component messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMB0001|ERROR|Registry Container is not instantiated.|  |
|JEMB0002|ERROR|Instance CLIENT is null! Call 'createInstance' method before to get an instance.|  |
|JEMB0003|ERROR|RMI {0} error: {1}|  |
|JEMB0004|ERROR|Error building MapVariableDereferencer for: [{0}].|It occurs if there are problems building the MapVariableDereferencer with the properties of the Job end of the NodeInfo. It is a system error.<br>An exception is thrown.<br>Check in the log if other errors are displayed, they could be the real cause.|
|JEMB0005|INFO|Added variabile: key [{0}] - value [{1}].|It occurs building the MapVariableDereferencer with the properties of the Job end of the NodeInfo.<br>In particular it is displayed when a new variable name (a Job or NodeInfo property name, specified in the log: {0}) and value(the respective Job or NodeInfo property value, specified in the log: {1}) is added in the MapVariableDereferencer.<br>No exception is thrown, but this information is logged.|
|JEMB0006|INFO|Unable to unbind {0} object|  |
|JEMB0007|ERROR|Access to RMI listener from other machine is not allowed: {0}|It occurs when someone is trying to access to RMI listener.<br>RMI listener can be used ONLY by job in execution on the same machine.|
|JEMB0008|ERROR|Unable to activate SSL protocol for REST client|It occurs when the client receives an execption during the SSL initialization.<br>Please contact your JEM administrators.|
|JEMB0009|ERROR|No URLS have been loaded! |It occurs when the URLs list necessary for custom classloader is empty.<br>Please hve a look to JEM configuration.|</tbody></table>

##Submit jobs messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMW0001|ERROR|Unable to get the members of JEM cluter|  |
|JEMW0002|ERROR|Unable to get the name of JEM cluter|  |
|JEMW0003|ERROR|Unable to submit into JEM|  |
|JEMW0004|ERROR|Unable to get job from output queue|  |
|JEMW0005|ERROR|Unable to create a Hazelcast client|  |
|JEMW0006|ERROR|Unable to read JCL because URL {0} is malformed|  |
|JEMW0007|ERROR|Unable to create a JOB from JCL {0}|  |
|JEMW0008|ERROR|Unable to get the necessary password by console|  |
|JEMW0009|ERROR|Unable to get output of job {0}|  |
|JEMW0010|INFO|Memory used by submit: {0}|Display the amout of memory used by submit|
|JEMW0011|INFO|Duration: {0}|Display the amout of milliseconds to submit the job and to end.|
|JEMW0012|ERROR|Argument {0} is unknown|It occurs when submitting a job with NodeJS, there is an unplanned argument. <br> PLease check the command line used to submit the job.|
|JEMW0013|INFO|Connecting to JEM node {0}:{1}|It occurs when submitting a job with NodeJS, it shows which JEM nod eis used to submit.|</tbody></table>

##JBPM messages##
| **Message ID** | **Level** | **Description** | **Explanation** |
|:---------------|:----------|:----------------|:----------------|
|JEMM0001|ERROR|Mandatory variable "{0}" is missing|It occurs when the JEM work item doesn't have all necessary parameter.<br>Check JBPM JCL.|
|JEMM0002|ERROR|Current Task with ID "{0}" not found|It occurs when the JEM work item is not able to get the task related to itself.<br> Please check JBPM JCL.|
|JEMM0003|ERROR|Unable to create a data description implementation|It occurs when a data description implementation method throw an exception.<br> Please check JCL data description definition.|
|JEMM0004|ERROR|WorkiItem class "{0}" is not an instance of JemWorkItem|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job because is not a JemWorkItem.|
|JEMM0005|ERROR|Data description doesn't have 'name' attribute|It occurs when a data description in JCL does't have <pre><code>name</code></pre> attribute.<br>Check data description definition.|
|JEMM0006|ERROR|Unable to load work item class "{0}"|Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job|
|JEMM0007|ERROR|Output path is null|It occurs when the system property <pre><code>jem.output</code></pre> is null.<br>Check node log because some exception should be occurred.|
|JEMM0008|ERROR|Data description "{0}", disposition "{1}" : Disposition wrong with a multi: only SHR is allowed|It occurs when you try to access to data description with many datasets without using SHR disposition.<br>Check data description definition.|
|JEMM0009|ERROR|Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a reference: only SHR is allowed|It occurs when you try to access to data description reference without using SHR disposition which is mandatory.<br>Check data description definition.|
|JEMM0010|ERROR|Data description "{0}", "{1}" : Dataset doesn't exist|It occurs when you try to access to a dataset which doesn't exist.<br>Check data description definition or file system.|
|JEMM0011|ERROR|Data description "{0}", disposition "{1}", "{2}" : File not found|It occurs when you try to access to file which is not found.<br>Check data description definition or file system.|
|JEMM0012|ERROR|Data description "{0}", disposition "{1}", "{2}" : Dataset is not a reference|It occurs when you try to access to a reference but dataset is not a reference.<br>Check data description definition.|
|JEMM0013|ERROR|Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a temporary file: only NEW is allowed|It occurs when you try to access to temporary dataset without using NEW disposition which is mandatory.<br>Check data description definition.|
|JEMM0014|ERROR|Data description "{0}", disposition "{1}" : Dataset doesn't have 'name' attribute|It occurs when you try to define a data set without <pre><code>name</code></pre> attribute.<br>Check data description definition.|
|JEMM0015|ERROR|Data description "{0}", disposition "{1}", "{2}" : Dataset already exists|It occurs when you try to access to dataset using NEW disposition but the data set already exists.<br>Check data description definition and file system.|
|JEMM0016|ERROR|Data description name "{0}" is not a OutputStream instance but "{1}"|It occurs when data description is not a output stream, as expect<br>Check JCL definition.|
|JEMM0017|ERROR|Data description name "{0}" is not a InputStream instance but "{1}"|It occurs when data description is not a input stream, as expect<br>Check JCL definition.|
|JEMM0018|INFO|Task name:"{0}", id:"{1}"  started|It occurs when a task of JBPM flow has started.|
|JEMM0019|INFO|Task name:"{0}", id:"{1}"  ended|It occurs when a task of JBPM flow has ended.|
|JEMM0020|ERROR|Data source value is empty|It occurs when you try to define a data set using data source attribute which is empty even if defined.<br>Check data description definition.|
|JEMM0021|ERROR|Data source name attribute is empty|It occurs when you try to define a data source but the name attribute is empty even if defined.<br>Check data source definition.|
|JEMM0022|ERROR|Data source resource attribute is empty|It occurs when you try to define a data source but the resource attribute is empty even if defined.<br>Check data source definition.|
|JEMM0023|ERROR|Lock name attribute is empty|It occurs when you try to define a lock but the name attribute is empty even if defined.<br>Check lock definition.|
|JEMM0024|INFO|Process "{0}" started|It occurs when a process of JBPM flow has started.|
|JEMM0025|INFO|Process "{0}" ended|It occurs when a process of JBPM flow has ended.|
|JEMM0026|ERROR|List of current tasks is null|It occurs when the engine is not able to extract all tasks necessary to be tracked.<br> Please contact your JEM administrator .|
|JEMM0027|ERROR|Data source is not well defined: 'resource' is null|It occurs when data source element doesn't contain <pre><code>resource</code></pre>.<br>Check JCL data source definition.|
|JEMM0028|ERROR|Access to "{0}" is not allowed|It occurs when you try to access to a resource but you're not authorized.<br>Check permissions on resources that job user has got.|
|JEMM0029|ERROR|An exception ["{0}"] happened in process instance ["{1}"] of process ["{2}"] in node [id: "{3}", name: "{4}"]|It occurs when JBPM work flow went in error and the launcher manages the exception.<br>Check the exception occurred.|
|JEMM0030|ERROR|Resorce "{0}" with type "{1}" is not supported|It occurs when you try to use a resource which has go a type not supported.<br>Check with JEM administrator which types of resources are available.|
|JEMM0031|ERROR|Job name is null|It occurs when the job name is missing.<br>Check JCL and fill name attribute project element or use <pre><code>jem.job.name</code></pre> property.|
|JEMM0032|ERROR|Property "{0}" must be job, step or jem.job.environment, instead of "{1}"|It occurs when the <pre><code>jem.job.lockingScope</code></pre> property is wrong.<br>Check JCL using the right locking scope.|
|JEMM0033|INFO|Job is using "{0}" locking scope.|It informs what kind of locking scope the job is using.|
|JEMM0034|INFO|Data description instance: "{0}"|It informs what data description is currently used.|
|JEMM0035|INFO|Data source instance: "{0}"|It informs what data source is currently used.|
|JEMM0036|ERROR|Unable to complete storing GDG : {0}|It occurs when an exception is thrown during the commit phase on GDG.<br>Check with JEM adnimistrator.|
|JEMM0037|ERROR|Unable to unbind resources from JNDI: {0}|It occurs when an exception is thrown during the unbind phase of JNDI resources.<br>Check with JEM adnimistrator.|
|JEMM0038|ERROR|RMI object {0} is not binded|It occurs when it tries to get object by RMI but is not binded.<br>Check with JEM adnimistrator.|
|JEMM0039|ERROR|Security Manager already instantiated.|It occurs when it tries to get a new batch security manager but is already instantiated.<br>Check with JEM adnimistrator.|
|JEMM0040|ERROR|Error while starting job {0}|It occurs when for any exception, JBPM is stopped during the initialization phase.<br>Check with JEM adnimistrator.|
|JEMM0041|ERROR|Dataset name attribute is empty|It occurs when you try to define a dataset but the name attribute is empty even if defined.<br>Check lock definition.|
|JEMM0042|INFO|Sort is using the following comparator class: {0}|It occurs when you are using SORT utility. It show which comparator class is used.|
|JEMM0043|INFO|Sort is using default comparator class|It occurs when you are using SORT utility without any comparator. It uses the default comparator.|
|JEMM0044|WARNING|Unable to load sort statements from COMMAND data description: {0}|It occurs when you are using SORT utility but you don't put any command. It uses the default comparator.|
|JEMM0045|INFO|Sort statements from COMMAND data description: {0}|It occurs when you are using SORT utility. It shows the commands to use to sort.|
|JEMM0046|WARNING|Syntax error parsing sort statement "{0}": {1}|It occurs when you are using SORT utility and commands contain some mistakes.<br> Please check the syntax of your command.|
|JEMM0047|ERROR|JCL Validation error, look:"{0}"|It occurs when JCL validation fails. <br>Check JCL definition.|
|JEMM0048|ERROR|Not possible to know if the work-item "{0}" is completed|It occurs when a task ended abnormally wothout any excpetion.<br>The launcher will complete the internal actions.|
|JEMM0049|ERROR|Invalid arguments are passed to launcher|It occurs when JBPM laucnher has been scheduled.<br>Please contact your JEM administrator.|
|JEMM0050|ERROR|Disposition is missing for data description "{0}"|It occurs when the dispostion of data description is missing.<br>Please have a look to JCL.|
|JEMM0051|ERROR|SYSOUT has been specified with a dataset for data description "{0}". Not allowed|It occurs when you put both SYSOUT and a DSN parameters for a data description.<br>Please have a look to JCL.|
|JEMM0052|ERROR|More than 1 dataset has been specified with DATASOURCE key word for data description "{0}". Not allowed|It occurs when you put both DATASOURE and more than 1 dataset for a data description.<br>Please have a look to JCL.|
|JEMM0053|ERROR|Dataset name and content are null for data description "{0}"|It occurs when you put nothing for a data description.<br>Please have a look to JCL.|
|JEMM0054|ERROR|PROPERTIES syntax error for data source "{0}"|It occurs when you put a wrong syntax for properteis for a data source.<br>Please have a look to JCL.|
|JEMM0055|ERROR|---------------ATTENTION----------------<br>{0}|It occurs when JEM is not able to finalize the operations after work item execution.<br> Please see the exception.|
|JEMM0056|ERROR|Invalid class name: {0} |It occurs when the class name passed to work item is not valid (contains blanks).<br> Please have a look to JCL.|
|JEMM0057|INFO|Task "{0}" is ended with return code {1}|It occurs when a task ended and shows the return code.|
|JEMM0058|WARNING|Unable to parse sort statements from COMMAND data description.|It occurs when you are using SORT utility but you had got an error parsng or reading statement. It uses the default comparator.|
|JEMM0059|ERROR|Unable to create internal lock manager.|It occurs when you are not able to create a locker which should lock resourcess.<br>Please contact your JEM administrators.|
|JEMM0060|ERROR|Unable to get lock for resources.|It occurs when you are not able to get lock for requested resources.<br>Please contact your JEM administrators.|
|JEMM0061|ERROR|Unable to unlock resources.|It occurs when you are not able to unlock resources.<br>Please contact your JEM administrators.|
|JEMM0062|INFO|"{0}" bytes have been written|It occurs when the copy task is ended, showing how many bytes have been written.|
|JEMM0063|ERROR|Unable to get process|It occurs when you can't get the process.<br>Please contact your JEM administrators.|