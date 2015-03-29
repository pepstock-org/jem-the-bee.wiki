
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
<tr><td>JEMC0024</td><td>ERROR</td><td>Member removed "{0}" is not in {1} queue</td><td>Display the member which is not present on queue as expected. Internal error.</td></tr>
<tr><td>JEMC0025</td><td>WARNING</td><td>Process ID is null and "cancel" command is ignored</td><td>Cancel command aborted because the job is ended.</td></tr>
<tr><td>JEMC0026</td><td>INFO</td><td>Path "{0}" has been created</td><td>Display the path that is necessary but it doesn't exist so JEM created.</td></tr>
<tr><td>JEMC0027</td><td>ERROR</td><td>Unable to write job log record</td><td>Internal error.</td></tr>
<tr><td>JEMC0028</td><td>WARNING</td><td>Ask canceling job {0} which is not equal to job {1}, currently running</td><td>Cancel command aborted because the job is ended.</td></tr>
<tr><td>JEMC0029</td><td>INFO</td><td>Cancel command for job {0} by {1} (force mode:{2})</td><td>Display the job name, id of job and user who canceled it.</td></tr>
<tr><td>JEMC0030</td><td>INFO</td><td>Initiator is {0}</td><td>Display the status of JEM node.</td></tr>
<tr><td>JEMC0031</td><td>ERROR</td><td>Unable to load factory "{0}"</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node</td></tr>
<tr><td>JEMC0032</td><td>INFO</td><td>Factory "{0}" [type="{1}"] loaded</td><td>Display the JEM factory loaded and its type.</td></tr>
<tr><td>JEMC0033</td><td>ERROR</td><td>Unable to submit job</td><td>It occurs when the submitter is not able to submit a job.<br>Please have a look to the root cause exception</td></tr>
<tr><td>JEMC0034</td><td>INFO</td><td>Job lifecycle listeners are ready</td><td>Informs that the job lifecycle listeners are loaded and ready to work.</td></tr>
<tr><td>JEMC0035</td><td>ERROR</td><td>Unable to load job listener "{0}"</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node.</td></tr>
<tr><td>JEMC0036</td><td>ERROR</td><td>Configured job listener "{0}" is not an instance of JobLifecycleListener</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node because is not a JobLifecycleListener.</td></tr>
<tr><td>JEMC0037</td><td>INFO</td><td>JobLifecycle listener "{0}" loaded</td><td>Display the JobLifecycle listener loaded.</td></tr>
<tr><td>JEMC0038</td><td>WARNING</td><td>{0} "{1}" is not well-defined</td><td>Display the element of xml that is not well defined.<br>Check configuration file.</td></tr>
<tr><td>JEMC0039</td><td>ERROR</td><td>Value of path "{0}" is not defined</td><td>Display the path name not defined even if is mandatory.<br>Check configuration file.</td></tr>
<tr><td>JEMC0040</td><td>ERROR</td><td>Configured factory "{0}" is not an instance of JemFactory</td><td>Display the JEM factory that is not a JEM Factory.<br>Check configuration file and source code of factory.</td></tr>
<tr><td>JEMC0041</td><td>ERROR</td><td>Job lifecycle listener system is not able to process the queue</td><td>Internal error of event manager.</td></tr>
<tr><td>JEMC0042</td><td>ERROR</td><td>Job lifecycle listener system is not able to add a event in queue</td><td>Internal error of event manager.</td></tr>
<tr><td>JEMC0043</td><td>ERROR</td><td>Unable to persist objects due to an exception on database</td><td>Occurs when the persistent MapManager is not able to store data on database.</td></tr>
<tr><td>JEMC0044</td><td>ERROR</td><td>Database manager instance is null.</td><td>Occurs when the persistent MapManager is not able to store data on database.</td></tr>
<tr><td>JEMC0045</td><td>INFO</td><td>{0} keys loaded for "{1}" queue</td><td>Display the map name and keys loaded (and then the objects) for Hazelcast.</td></tr>
<tr><td>JEMC0046</td><td>INFO</td><td>HTTPS submitter is starting on port {0}</td><td>Display the listening HTTPS submitter port.</td></tr>
<tr><td>JEMC0047</td><td>ERROR</td><td>Job {0} is ended in exception:<br> {1}</td><td>  </td></tr>
<tr><td>JEMC0048</td><td>INFO</td><td>{0} jobs loaded for "{1}" queue</td><td>Display how many jobs are loaded from database.</td></tr>
<tr><td>JEMC0049</td><td>INFO</td><td>AffinityFactory "{0}" loaded</td><td>Display the affinity factory loaded.</td></tr>
<tr><td>JEMC0050</td><td>INFO</td><td>{0}</td><td>Display all information of configured and calculated execution environment.</td></tr>
<tr><td>JEMC0051</td><td>INFO</td><td>Policy file "{0}" executed</td><td>Display script file used for policy by affinity factory.</td></tr>
<tr><td>JEMC0052</td><td>INFO</td><td>Resource {0} is added</td><td>Display the common resource added.</td></tr>
<tr><td>JEMC0053</td><td>INFO</td><td>Resource {0} is replaced</td><td>Display the common resource removed.</td></tr>
<tr><td>JEMC0054</td><td>ERROR</td><td>Unable to add or replace a resource</td><td>Internal error.</td></tr>
<tr><td>JEMC0055</td><td>INFO</td><td>{0} resources loaded for "{1}" queue</td><td>Display how many resources are loaded from database.</td></tr>
<tr><td>JEMC0056</td><td>INFO</td><td>Missing required options:<br>{0}</td><td>Display all necessary options and how command usage, because the command has been launched without all mandatory options.<br>Check command line</td></tr>
<tr><td>JEMC0057</td><td>INFO</td><td>Environment variable "{0}" is loaded. Value: "{1}"</td><td>  </td></tr>
<tr><td>JEMC0058</td><td>ERROR</td><td>Environment variable "{0}" is missing but mandatory</td><td>  </td></tr>
<tr><td>JEMC0059</td><td>INFO</td><td>"{0}" successfully created see path: "{1}"</td><td>  </td></tr>
<tr><td>JEMC0060</td><td>ERROR</td><td>The path "{0}" already exist cannot create node</td><td>  </td></tr>
<tr><td>JEMC0061</td><td>INFO</td><td>Resource {0} is removed</td><td>  </td></tr>
<tr><td>JEMC0062</td><td>WARNING</td><td>Resource {0} does not exist</td><td>  </td></tr>
<tr><td>JEMC0063</td><td>INFO</td><td>Resource {0} properties:<br>{1}</td><td>  </td></tr>
<tr><td>JEMC0064</td><td>INFO</td><td>Resources list:<br>{0}</td><td>  </td></tr>
<tr><td>JEMC0065</td><td>ERROR</td><td>Error while substituting variable on string {0}</td><td>  </td></tr>
<tr><td>JEMC0066</td><td>ERROR</td><td>Missing required property {0}</td><td>  </td></tr>
<tr><td>JEMC0067</td><td>ERROR</td><td>Folder {0} does not exist, you need to create it</td><td>  </td></tr>
<tr><td>JEMC0068</td><td>WARNING</td><td>Component {0} is shutting down</td><td>  </td></tr>
<tr><td>JEMC0069</td><td>INFO</td><td>{0} shutdown is completed</td><td>  </td></tr>
<tr><td>JEMC0070</td><td>ERROR</td><td>{0} shutdown is completed with exception</td><td>  </td></tr>
<tr><td>JEMC0071</td><td>INFO</td><td>{0} starts shutdown procedure</td><td>  </td></tr>
<tr><td>JEMC0072</td><td>INFO</td><td>Job {0} is still running. Wait for 20 seconds to check again</td><td>  </td></tr>
<tr><td>JEMC0073</td><td>ERROR</td><td>Error during creation of database for environment {0}.</td><td>  </td></tr>
<tr><td>JEMC0074</td><td>ERROR</td><td>Job lifecycle listener error.</td><td>It occurs when there is a general problem inside the Job lifecycle listener execution.<br>Main Job lifecycle listener methods cannot throw exceptions, so errors are cached and this log is written.<br>No exception is thrown, but this error is logged.<br>Check the log because the real problem cause is surely written before this log, so it is possible to correct the error.</td></tr>
<tr><td>JEMC0075</td><td>INFO</td><td>Created the folder "{0}" to store statistics logs files</td><td>It occurs when the statistics folder is missing but necessary to store the statistics log record so it creates it.</td></tr>
<tr><td>JEMC0076</td><td>INFO</td><td>The folder "{0}" is used to store statistics logs files</td><td>It occurs when the statistics manager is starting and informs the folder used to store the statistics log record so it creates it.</td></tr>
<tr><td>JEMC0077</td><td>INFO</td><td>The statistics manager is stopped</td><td>It occurs when shutdown hook is started to close the JEM node.</td></tr>
<tr><td>JEMC0078</td><td>INFO</td><td>The current statistics manager is managing statistics for whole JEM environment</td><td>It occurs when the node is the coordinator and works to extract from all nodes and store all statistics.</td></tr>
<tr><td>JEMC0079</td><td>ERROR</td><td>Unable to execute statistics remote command on all nodes</td><td>It occurs when receives an exception during the execution of future task on all node to extract statistics.<br>Check the showed exception.</td></tr>
<tr><td>JEMC0080</td><td>ERROR</td><td>Unable to write statistics log record in "{0}" file</td><td>It occurs when receives an exception during the writing of statistics log records in the file.<br>Check the showed exception and if there's any file system error.</td></tr>
<tr><td>JEMC0081</td><td>WARNING</td><td>Statistics management lasted {0} ms</td><td>It occurs when the statistics manager ends its activities to extract and store the stat log records and it lasted more than 2 seconds.<br>It shows the elapsed time in milliseconds spent to complete the activities.</td></tr>
<tr><td>JEMC0082</td><td>INFO</td><td>The statistics log file used to store records is "{0}" file</td><td>It occurs to inform what file is used to store statistics log records.</td></tr>
<tr><td>JEMC0083</td><td>INFO</td><td>Database for environment {0} already present.</td><td>It occurs during the creation of a new environment in case the database is alreadty present, for example because you have installed the same environment in different machines.</td></tr>
<tr><td>JEMC0084</td><td>INFO</td><td>File  {0} is been modified. {1} </td><td>It occurs when a configuration file is been modified.</td></tr>
<tr><td>JEMC0085</td><td>INFO</td><td>Map {0} has size {1} KB</td><td>It occurs when the cluster check if there are enough member to start up</td></tr>
<tr><td>JEMC0086</td><td>WARNING</td><td>Cluster free memory= {0} KB is less than the needed memory= {1} KB. Wait for other nodes to join the claster.</td><td>It occurs at cluster start up when the are not enough nodes to bring the persisted queue in meory</td></tr>
<tr><td>JEMC0087</td><td>ERROR</td><td>The path {0} set for property {1} must not contain spaces.</td><td>It occurs when configuring a node if the path for the some folders of the gfs contains white spaces.</td></tr>
<tr><td>JEMC0088</td><td>ERROR</td><td>The path {0} set for property {1} does not exist.</td><td>It occurs when configuring a node if the path for the some folders of the gfs does not exist.</td></tr>
<tr><td>JEMC0089</td><td>ERROR</td><td>Configured factory "{0}" is not an instance of AffinityLoader</td><td>Display the affintity loader that is not a loader.<br>Check configuration file and source code of affinity loader.</td></tr>
<tr><td>JEMC0090</td><td>INFO</td><td>Node "{0}" loaded</td><td>Display the node implementation which is loaded.</td></tr>
<tr><td>JEMC0091</td><td>ERROR</td><td>Configured node "{0}" is not an instance of NodeInfo</td><td>Display the node class that is not a NodeInfo.<br>Check configuration file and source code of Node.</td></tr>
<tr><td>JEMC0092</td><td>ERROR</td><td>Unable to read {0} object after javascript execution</td><td>Errors during retreving the object result after javascript execution.<br>Check the javascript policy file.</td></tr>
<tr><td>JEMC0093</td><td>INFO</td><td>Job "{0}" is in input queue</td><td>Simple information from default job listener that job is inut queue.</td></tr>
<tr><td>JEMC0094</td><td>INFO</td><td>Job "{0}" is running</td><td>Simple information from default job listener that job is running.</td></tr>
<tr><td>JEMC0095</td><td>INFO</td><td>Job "{0}" is ended. Return-code={1}</td><td>Simple information from default job listener that job is ended.</td></tr>
<tr><td>JEMC0096</td><td>ERROR</td><td>Hazelcast configuration file "{0}" for the environment is null.</td><td>It occurs when it's not possible to locate Hazelcast configuration file.<br>Check the location and path for JEM node installation.</td></tr>
<tr><td>JEMC0097</td><td>ERROR</td><td>JCL url is null.</td><td>It occurs when url, which represents JCL, is null.<br> Check where JCL is and its URL.</td></tr>
<tr><td>JEMC0098</td><td>ERROR</td><td>{0} is not a directory.</td><td>  </td></tr>
<tr><td>JEMC0099</td><td>ERROR</td><td>{0} does not exist.</td><td>  </td></tr>
<tr><td>JEMC0100</td><td>ERROR</td><td>{0} not found.</td><td>  </td></tr>
<tr><td>JEMC0101</td><td>ERROR</td><td>{0} does not name a context.</td><td>  </td></tr>
<tr><td>JEMC0102</td><td>ERROR</td><td>Use rebind to override.</td><td>  </td></tr>
<tr><td>JEMC0103</td><td>ERROR</td><td>Error while retrieving roles for user {0}</td><td>  </td></tr>
<tr><td>JEMC0104</td><td>ERROR</td><td>{0} not allowed!</td><td>  </td></tr>
<tr><td>JEMC0105</td><td>ERROR</td><td>User not allowed for permission {0}</td><td>  </td></tr>
<tr><td>JEMC0106</td><td>WARNING</td><td>Login denied.</td><td>  </td></tr>
<tr><td>JEMC0107</td><td>WARNING</td><td>Login denied for {0}</td><td>  </td></tr>
<tr><td>JEMC0108</td><td>ERROR</td><td>Password in Hazelcast configuration must not be null or empty</td><td>Password in Hazelcast configuration must not be null or empty</td></tr>
<tr><td>JEMC0109</td><td>WARNING</td><td>Invalid request/response {0}</td><td>  </td></tr>
<tr><td>JEMC0110</td><td>INFO</td><td>Changed database encryption for environment {0}.</td><td>It occurs during during the execution of the command ChangeDbEncryption if the database is already encrypted.</td></tr>
<tr><td>JEMC0111</td><td>INFO</td><td>Encrypted database for environment {0}.</td><td>It occurs during during the execution of the command ChangeDbEncryption if the database is not encrypted.</td></tr>
<tr><td>JEMC0112</td><td>ERROR</td><td>Executor call back exception.</td><td>Internal error during a command. It may be called from user interface.</td></tr>
<tr><td>JEMC0113</td><td>INFO</td><td>Executor call back result {0}.</td><td>Internal error during a command. It may be called from user interface.</td></tr>
<tr><td>JEMC0114</td><td>ERROR</td><td>Property "{0}" is not defined.</td><td>The JS affinity file is null.</td></tr>
<tr><td>JEMC0115</td><td>ERROR</td><td>{0} is shutting down.</td><td>  </td></tr>
<tr><td>JEMC0116</td><td>ERROR</td><td>Key is null.</td><td>  </td></tr>
<tr><td>JEMC0117</td><td>ERROR</td><td>Connection object instance is null.</td><td>  </td></tr>
<tr><td>JEMC0118</td><td>ERROR</td><td>Hashed valued is not equals to orginal cryted value.</td><td>  </td></tr>
<tr><td>JEMC0119</td><td>ERROR</td><td>Unable to lock "{0}" map in 10 seconds.</td><td>  </td></tr>
<tr><td>JEMC0120</td><td>ERROR</td><td>User "{0}" have not got the {1}.</td><td>  </td></tr>
<tr><td>JEMC0121</td><td>ERROR</td><td>User "{0}" is not authorized for "{1}".</td><td>  </td></tr>
<tr><td>JEMC0122</td><td>ERROR</td><td>{0} is not defined!</td><td>  </td></tr>
<tr><td>JEMC0123</td><td>ERROR</td><td>Role "{0}" could not be changed.</td><td>  </td></tr>
<tr><td>JEMC0124</td><td>ERROR</td><td>Role "{0}" does not exist.</td><td>  </td></tr>
<tr><td>JEMC0125</td><td>ERROR</td><td>Role "{0}" is not removable.</td><td>  </td></tr>
<tr><td>JEMC0126</td><td>ERROR</td><td>Role "{0}" already exists.</td><td>  </td></tr>
<tr><td>JEMC0127</td><td>ERROR</td><td>Any override to a "jem" property is not allowed!</td><td>  </td></tr>
<tr><td>JEMC0128</td><td>ERROR</td><td>Access to RMI listener is not allowed.</td><td>  </td></tr>
<tr><td>JEMC0129</td><td>ERROR</td><td>Wildcard string cannot be null or empty. Make sure permission strings are properly formatted.</td><td>  </td></tr>
<tr><td>JEMC0130</td><td>ERROR</td><td>Wildcard string cannot contain parts with only dividers. Make sure permission strings are properly formatted.</td><td>  </td></tr>
<tr><td>JEMC0131</td><td>ERROR</td><td>Wildcard string cannot contain only dividers. Make sure permission strings are properly formatted.</td><td>  </td></tr>
<tr><td>JEMC0132</td><td>ERROR</td><td>Resource "{0}" is not a InputStream.</td><td>  </td></tr>
<tr><td>JEMC0133</td><td>ERROR</td><td>Object is not a reference {0}.</td><td>  </td></tr>
<tr><td>JEMC0134</td><td>ERROR</td><td>Resource "{0}" is not a OutputStream.</td><td>  </td></tr>
<tr><td>JEMC0135</td><td>ERROR</td><td>DataSet INLINE is not allowed to open in output mode.</td><td>  </td></tr>
<tr><td>JEMC0136</td><td>ERROR</td><td>Mandatory property "{0}" is missing.</td><td>  </td></tr>
<tr><td>JEMC0137</td><td>ERROR</td><td>The protocol must be "ftp" or "ftps" instead of "{0}".</td><td>  </td></tr>
<tr><td>JEMC0138</td><td>ERROR</td><td>Reply code "{0}", during connection, is not positive.</td><td>  </td></tr>
<tr><td>JEMC0139</td><td>ERROR</td><td>Cannot bind empty name.</td><td>  </td></tr>
<tr><td>JEMC0140</td><td>ERROR</td><td>getObjectInstance failed.</td><td>  </td></tr>
<tr><td>JEMC0141</td><td>ERROR</td><td>System property "{0}" is not set.</td><td>  </td></tr>
<tr><td>JEMC0142</td><td>ERROR</td><td>Object "{0}" is missing.</td><td>  </td></tr>
<tr><td>JEMC0143</td><td>ERROR</td><td>Factory for {0} is missing.</td><td>  </td></tr>
<tr><td>JEMC0144</td><td>ERROR</td><td>User "{0}" does not have the "{1}" permission.</td><td>  </td></tr>
<tr><td>JEMC0145</td><td>ERROR</td><td>Resource name is null.</td><td>  </td></tr>
<tr><td>JEMC0146</td><td>ERROR</td><td>Mode must be READ_MODE or WRITE_MODE value.</td><td>  </td></tr>
<tr><td>JEMC0147</td><td>ERROR</td><td>Error while loading node.</td><td>  </td></tr>
<tr><td>JEMC0148</td><td>INFO</td><td>File "{0}" is opened for reading</td><td>It occurs when a statistic file is opened for processing.</td></tr>
<tr><td>JEMC0149</td><td>INFO</td><td>File "{0}" is removed</td><td>It occurs when a statistic file is removed after processing.</td></tr>
<tr><td>JEMC0150</td><td>WARNING</td><td>File "{0}" is not removed</td><td>It occurs when a statistic file is not removed after processing because it is not able to delete the file from file system.</td></tr>
<tr><td>JEMC0151</td><td>WARNING</td><td>File "{0}" is not removed due to previuos error on samples</td><td>It occurs when a statistic file is not removed after processing because it is not able to read all samples.</td></tr>
<tr><td>JEMC0152</td><td>ERROR</td><td>The sample at line "{0}" is not correct. Exception: "{1}"</td><td>It occurs when a sample in the statistic file is not correct, usually not XML well-formed<br> Please check content of file and correct it.</td></tr>
<tr><td>JEMC0153</td><td>ERROR</td><td>Unable to create {0} directory. Disable statistics persistence</td><td>It occurs when the path (indicated in JEM node configuration) doesn't exists.<br> Please check 'statistics-manager' element in JEM node configuration file.</td></tr>
<tr><td>JEMC0154</td><td>ERROR</td><td>Unable to rename the node folder</td><td>  </td></tr>
<tr><td>JEMC0155</td><td>WARNING</td><td>Unable to write JCL and message log for {0} job, after job validation</td><td>  </td></tr>
<tr><td>JEMC0156</td><td>ERROR</td><td>Error creating the HttpClient for HttpResource. Exception: "{0}"</td><td>It occurs when an error occurs creating the HttpClient for HttpResource.<br> Please check the configuration file of the HttpResource.</td></tr>
<tr><td>JEMC0157</td><td>ERROR</td><td>Error executing Http Request Method. Exception: "{0}"</td><td>It occurs when an error occurs executing Http Request Method.<br> Please check the log file for details.</td></tr>
<tr><td>JEMC0158</td><td>WARNING</td><td>Property "{0}" not found in the Context Environment executing Http Request Method.</td><td>It occurs executing Http Request Method when a property for is not found in the context Environment.</td></tr>
<tr><td>JEMC0159</td><td>ERROR</td><td>Error executing login for HttpResource: {0} or {1} is mandatory</td><td>  </td></tr>
<tr><td>JEMC0160</td><td>ERROR</td><td>Error executing login for HttpResource: {0} or is mandatory</td><td>  </td></tr>
<tr><td>JEMC0161</td><td>WARNING</td><td>Statistic executor is still running from previous scheduling</td><td>It occurs executing statistic manager try to execute the collector task but it's still running.<br> Please check the log file for details and contact your JEM administrators.</td></tr>
<tr><td>JEMC0162</td><td>ERROR</td><td>Error during shutdown of {0} component</td><td>It occurs during shutdown phase and it wasn't able to shutdown a component.<br> Please check the log file for details and contact your JEM administrators.</td></tr>
<tr><td>JEMC0163</td><td>ERROR</td><td>Time occurs during polling on JCL queue</td><td>It occurs during JCL check. It means that node wasn't able to get the object from queue due to a lock on queue itself.<br> Please check the log file for details and contact your JEM administrators.</td></tr>
<tr><td>JEMC0164</td><td>WARNING</td><td>Unable to remove output job {0} on directory {1}</td><td>It occurs when after purge command, output folder for job is not deleted.<br>Please check file system where otuput folder is stored.</td></tr>
<tr><td>JEMC0165</td><td>ERROR</td><td>Unable to create the database connection for {0}</td><td>It occurs during start up of node when opens the connection with database to persist Hazelcast structures.<br>Please check configuration file on database element and contact your JEM administrators.</td></tr>
<tr><td>JEMC0166</td><td>ERROR</td><td>Unable to parse URL string parameter for the database connection: {0}</td><td>It occurs during start up of node when it try to understand what is type of database.<br>Please check configuration file on database element and contact your JEM administrators.</td></tr>
<tr><td>JEMC0167</td><td>ERROR</td><td>Unable to create the tables for the persistency</td><td>It occurs during start up of node when tries to create the necessary tables to persist jobs.<br>Please check configuration file on database element and contact your JEM administrators.</td></tr>
<tr><td>JEMC0168</td><td>ERROR</td><td>Unable to write job object in xml format</td><td>It occurs when the node tries to write the job in XML on output path.<br>Please check global file system availability and contact your JEM administrators.</td></tr>
<tr><td>JEMC0169</td><td>WARNING</td><td>Unable to create statistic record</td><td>It occurs when the node is trying to create statistics but it gets an exception.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMC0170</td><td>ERROR</td><td>Unable to move job {0} from checking map to input one</td><td>It occurs when the node is not able to put a job in input map.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMC0171</td><td>ERROR</td><td>Unable to move job {0} from checking map to output one</td><td>It occurs when the node is not able to put a job in output map, after a validation of JCL.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMC0172</td><td>INFO</td><td>Node is operational</td><td>It occurs when the node, after applying all REDO statements, is again ready to work.</td></tr>
<tr><td>JEMC0173</td><td>ERROR</td><td>Node is not operational</td><td>It occurs when the node is not able to persist the job in queues on data base.<br>Please check database availability and contact your JEM administrators.</td></tr>
<tr><td>JEMC0174</td><td>ERROR</td><td>Unable to store node information in memory data map</td><td>It occurs when the node is not able to store its data in Hazelcast.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMC0175</td><td>ERROR</td><td>Unable to move job {0} from running map to output one</td><td>It occurs when the node is not able to put a job in output map, job execution.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMC0176</td><td>INFO</td><td>Redo {0} applied</td><td>It occurs when the node is able to redo all cached actions, after that database is available again.</td></tr>
<tr><td>JEMC0177</td><td>INFO</td><td>All Redo statemente ({0}) has been applied</td><td>It occurs when the node applied all redo statements.</td></tr>
<tr><td>JEMC0178</td><td>ERROR</td><td>Unable to apply redo statements</td><td>It occurs when the node is not able to apply redo statement on data base.<br>Please check database availability and contact your JEM administrators.</td></tr>
<tr><td>JEMC0179</td><td>INFO</td><td>Store a redo statement: {0}</td><td>It occurs when the node is not able to persist data and save a redo statement in Hazelcast map.</td></tr>
<tr><td>JEMC0180</td><td>ERROR</td><td>Unable to store a redo statement</td><td>It occurs when the node is not able to store redo statement in a Hazelcast map.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMC0181</td><td>ERROR</td><td>Unable to check the free space of global file system</td><td>It occurs when the node is not able to read the freespace of OUTPUT folder.<br>Please check file system availability and contact your JEM administrators.</td></tr>
<tr><td>JEMC0182</td><td>ERROR</td><td>Not enough free space in global file system: {0}</td><td>It occurs when the node is aware that there is less than 10 MB free on global file system.<br>Please check file system usage and contact your JEM administrators.</td></tr>
<tr><td>JEMC0183</td><td>WARNING</td><td>Statistics persistence is disabled</td><td>It occurs when in JEM node configuration file the statistics manager doesn't have 'path' attribute.<br /> No statistics record is saved on filesystem.</td></tr>
<tr><td>JEMC0184</td><td>WARNING</td><td>Unable to extract jem version from jem.jar</td><td>It occurs when JEM node is unable to extract jem version from jem.jar</td></tr>
<tr><td>JEMC0185</td><td>WARNING</td><td>Installed nodes has different release version, the behavior of the cluster may become unpredictable</td><td>It occurs when JEM nodes inside the cluster have different release version</td></tr>
<tr><td>JEMC0186</td><td>ERROR</td><td>Path "{0}" does not exist</td><td>It occurs when you're going thru global file system but you asked a path that doesn't exist! Please check inserted path.</td></tr>
<tr><td>JEMC0187</td><td>ERROR</td><td>Path "{0}" is not a folder</td><td>It occurs when you're going thru global file system but you asked a path that is not a path but a file! Please check inserted path.</td></tr>
<tr><td>JEMC0188</td><td>ERROR</td><td>Path "{0}" is not a file</td><td>It occurs when you're going thru global file system but you asked a file that is not a file but a path! Please check inserted file name.</td></tr>
<tr><td>JEMC0189</td><td>INFO</td><td>JEM is started in maintainance mode</td><td>It occurs when the node is started in access maint, by the JEM property set to true.</td></tr>
<tr><td>JEMC0190</td><td>WARNING</td><td>Job {0} was executing. ID: {1}</td><td>Display the job name and id of job which was executing and it was in ruuning queue due to a cluster failover. It moved on output queue. Please check the job if any action is needed to recover any inconsistent situation.</td></tr>
<tr><td>JEMC0191</td><td>ERROR</td><td>Installed nodes has different release version</td><td>It occurs when JEM nodes inside the cluster have different release version</td></tr>
<tr><td>JEMC0192</td><td>INFO</td><td>JVM version: {0}, home: {1}, vendor: {2}</td><td>Print jvm information</td></tr>
<tr><td>JEMC0193</td><td>INFO</td><td>Database url: {0}</td><td>Print databe url on node startup</td></tr>
<tr><td>JEMC0194</td><td>ERROR</td><td>Platform not supported!</td><td>JEM is running in a platform not supported yet, to execute any job. Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0195</td><td>INFO</td><td>External Remote-object "{0}" is added</td><td>Display the name of RMI EXTERNAL object, binded on registry. It's used for ANT utilities</td></tr>
<tr><td>JEMC0196</td><td>WARNING</td><td>Unable to add external remote-object by "{0}"</td><td>Display the name of RMI object which wasn't able to be binded on registry. See the exception. It's used for ANT utilities</td></tr>
<tr><td>JEMC0197</td><td>WARNING</td><td>{0} is been routed to environment {1}, cannot provide output.</td><td>Inform user that the job was routed so it is not possible to get the log back.</td></tr>
<tr><td>JEMC0198</td><td>WARNING</td><td>Arguments "{0}" and "{1}" are not compatible</td><td>Using the command line, you're using 2 arguments that are non comaptible. That means JEM is not able to apply both. Please check better command line. </td></tr>
<tr><td>JEMC0199</td><td>WARNING</td><td>User private key is not protected by password</td><td>Inform user that the RSA private key supplied is not protected by password</td></tr>
<tr><td>JEMC0200</td><td>ERROR</td><td>The certificate with alias {0} is not a X.509 certificate or is not present in the keystore</td><td>Inform user that the provided certificate is not a valid X.509 certificate or is not present in the keystore.</td></tr>
<tr><td>JEMC0201</td><td>ERROR</td><td>Certificate for user {0} has expired on {1}, you need to substitute it.</td><td>Inform user that the user certificate has expired.</td></tr>
<tr><td>JEMC0202</td><td>INFO</td><td>Using socket interceptor for autentication</td><td>Inform that nodes are connecting via socket interceptor.</td></tr>
<tr><td>JEMC0203</td><td>INFO</td><td>request/response on login phase<br> {0}</td><td>print the protocol during login phase.</td></tr>
<tr><td>JEMC0204</td><td>ERROR</td><td>Error while decrypting password</td><td>Error while decrypting password</td></tr>
<tr><td>JEMC0205</td><td>ERROR</td><td>User private key need password that has not been provided</td><td>Error while decrypting password</td></tr>
<tr><td>JEMC0206</td><td>ERROR</td><td>Unable to get FTP stream for file "{0}" with reply code "{1}"</td><td>It occurs when it's not able to have FTP stream. Please check if file exists.</td></tr>
<tr><td>JEMC0207</td><td>ERROR</td><td>Unable to load licenses information</td><td>It occurs when is not able to read the licenses, required by user interface. Please check licenses files.</td></tr>
<tr><td>JEMC0208</td><td>ERROR</td><td>Inconsistent entity: current: {0}, modified {1}</td><td>It occurs when you are trying to modify an entity that someone else has already chanegd and saved.<br>reapply own updates to new instance.</td></tr>
<tr><td>JEMC0209</td><td>WARNING</td><td>Used default value for parallel jobs due to inconsistent value: {0} </td><td>It occurs when a prallel jobs value has been set in configuration file but it's not a number. Default value is used.</td></tr>
<tr><td>JEMC0210</td><td>WARNING</td><td>Used default value for parallel jobs due to the value {0} is too high. Maximum is {1}</td><td>It occurs when a prallel jobs value has been set in configuration file but it's too high. Default value is used.</td></tr>
<tr><td>JEMC0211</td><td>WARNING</td><td>Used default value for parallel jobs due to the value {0} is too low. Minimum is {1}</td><td>It occurs when a prallel jobs value has been set in configuration file but it's too high. Default value is used.</td></tr>
<tr><td>JEMC0212</td><td>INFO</td><td>Parallel jobs is set to {0} </td><td>It shows maximum number of jobs executed in parallel inside the node.</td></tr>
<tr><td>JEMC0213</td><td>WARNING</td><td>Used default value for memory due to inconsistent value: {0} </td><td>It occurs when a prallel jobs value has been set in configuration file but it's not a number. Default value is used.</td></tr>
<tr><td>JEMC0214</td><td>WARNING</td><td>Used default value for memory due to the value {0} is too high. Maximum is {1}</td><td>It occurs when a prallel jobs value has been set in configuration file but it's too high. Default value is used.</td></tr>
<tr><td>JEMC0215</td><td>WARNING</td><td>Used default value for memory due to the value {0} is too low. Minimum is {1}</td><td>It occurs when a parallel jobs value has been set in configuration file but it's too high. Default value is used.</td></tr>
<tr><td>JEMC0216</td><td>INFO</td><td>Memory is set to {0} </td><td>It shows maximum number of jobs executed in parallel inside the node.</td></tr>
<tr><td>JEMC0217</td><td>ERROR</td><td>Invalid submitter class:  {0} </td><td>It occurs when a invalid submitter is running on pool. Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0218</td><td>INFO</td><td>{0} jobs are still running</td><td>It occurs when node is shutting down, informing about how many jobs are still running on node.</td></tr>
<tr><td>JEMC0219</td><td>INFO</td><td>Recovery from database is started</td><td>It occurs when Hazelcast has got some data loss and JEM recovers the data from database.</td></tr>
<tr><td>JEMC0220</td><td>INFO</td><td>Recovery of map {0} is started</td><td>It occurs when a recovery of a map is started.</td></tr>
<tr><td>JEMC0221</td><td>INFO</td><td>Recovery from database is ended in {0} ms</td><td>It occurs when a recovery from database is ended an shows how long it took.</td></tr>
<tr><td>JEMC0222</td><td>ERROR</td><td>Unable to recovery map {0} from database</td><td>It occurs when a recovery from database thows an exception. Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0223</td><td>WARNING</td><td>{0} has been removed but is not in queue</td><td>It occurs when a member has been removed but it's not in queue where events are stored. Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0224</td><td>ERROR</td><td>Error in multicast service</td><td>It occurs when there is an exception in the multicast service.</td></tr>
<tr><td>JEMC0225</td><td>INFO</td><td>Received multicast request from web client with address:{0}</td><td>It occurs when a correct multicast request is received form a web client.</td></tr>
<tr><td>JEMC0226</td><td>WARNING</td><td>Received from host {0} unknown message on JEM multicast group {0}:{1}. Unknown message: {2}</td><td>It occurs when we received an unknown message on JEM multicast group and port.</td></tr>
<tr><td>JEMC0227</td><td>INFO</td><td>Multicast service {0}</td><td>It occurs when the multicast service change status.</td></tr>
<tr><td>JEMC0228</td><td>WARNING</td><td>Unable to stop Multicast service gracefullt.</td><td>It occurs when the Multicast service can't be stopped gracefully.</td></tr>
<tr><td>JEMC0229</td><td>ERROR</td><td>Unable to clean up information in modes memory data map</td><td>It occurs when the node is not able to clean its nodes data in Hazelcast.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMC0230</td><td>ERROR</td><td>Error executing Http Login Method. Exception: "{0}"</td><td>It occurs when an error occurs executing Http login Method.<br> Please check the log file for details.</td></tr>
<tr><td>JEMC0231</td><td>ERROR</td><td>Error executing Http Logoff Method. Exception: "{0}"</td><td>It occurs when an error occurs executing Http login Method.<br> Please check the log file for details.</td></tr>
<tr><td>JEMC0232</td><td>ERROR</td><td>Object is a file reference what does not exist: {0}.</td><td>It occurs when JNDI dataset factory is looking for a file what doesn't exist.<br> Please check JCL definition.</td></tr>
<tr><td>JEMC0233</td><td>ERROR</td><td>FTP URL "{0}" is malformed.</td><td>It occurs when JNDI FTP factory is trying to create a URL but the property set is not well-formed.<br> Please check FTP resource definition.</td></tr>
<tr><td>JEMC0234</td><td>ERROR</td><td>Unable to create FTP client or to get file stream.</td><td>It occurs when JNDI FTP factory is not able to create a FTP client.<br> Please check FTP exception.</td></tr>
<tr><td>JEMC0235</td><td>ERROR</td><td>Unable to add references by name.</td><td>It occurs when JNDI JMS factory is not able to add environemnt property to context.<br> Please check JMS exception.</td></tr>
<tr><td>JEMC0236</td><td>ERROR</td><td>Invalid internal key value.</td><td>It occurs when absolute map, cross classloaders, received a wrong key to decrypt values.<br> Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0237</td><td>ERROR</td><td>Unable to invoke the proxy method.</td><td>It occurs when absolute map, cross classloaders, is not able to call a mthod by a proxy.<br> Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0238</td><td>ERROR</td><td>Unable to read or save file {0}.</td><td>It occurs when you are trying to read or save a file by a executor.<br>Please check the generated exception.</td></tr>
<tr><td>JEMC0239</td><td>ERROR</td><td>Unable to manage certificates.</td><td>It occurs when you are trying to add, remove or get certificates.<br>Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0240</td><td>ERROR</td><td>Unable to encrypt a secret.</td><td>It occurs when you are trying to encrypt a secret.<br>Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0241</td><td>ERROR</td><td>Unable to check XML configuration content: {0}</td><td>It occurs when you are trying to check XML file but is not well formed.<br>Please check XML syntax.</td></tr>
<tr><td>JEMC0242</td><td>ERROR</td><td>Unable to read file {0}</td><td>It occurs when you're trying to read a file but an IO error occurs.<br>Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0243</td><td>ERROR</td><td>Unable to get system activity for job {0}</td><td>It occurs when you're trying to get job system activity but error occurs.<br>Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0244</td><td>ERROR</td><td>Unable to get system activity.</td><td>It occurs when you're trying to get system activity but error occurs.<br>Please contact your JEM administrator.</td></tr>
<tr><td>JEMC0245</td><td>ERROR</td><td>{0} is not supported.</td><td>It occurs when node is starting on operating system not supported.<br>Please check JEM requirements.</td></tr>
<tr><td>JEMC0246</td><td>ERROR</td><td>Content of job {0}<br>{1}</td><td>It occurs when a submit command has been executed and -printOutput parm has been set.</td></tr>
<tr><td>JEMC0247</td><td>ERROR</td><td>Unable to delete war/lib folder</td><td>It occurs when you are creating a node but the process is not able to remove WAR lib folder.</td></tr>
<tr><td>JEMC0248</td><td>INFO</td><td>Selected interface {0} for multicast service</td><td>It occurs when in hazelcast configuration interfaces is enabled and JEM uses those to set the right onr for multicast service.</td></tr>
<tr><td>JEMC0249</td><td>WARNING</td><td>No interfaces of the nodes matches those configured in hazelcast configuration or network inetrfaces are not properly defined</td><td>It occurs when the inetrfaces set in hazelcast configuration does not match the node interfaces</td></tr>
<tr><td>JEMC0250</td><td>ERROR</td><td>Unable to extract the interfaces by network service</td><td>It occurs when JEM tries to extract the right netwoirk interface to use but network service return an excpetion.</td></tr>
<tr><td>JEMC0251</td><td>ERROR</td><td>File {0} does not match with any dataset rule</td><td>It occurs when the filename, put in JCL, does not match with any dataset rule. Please have a look and correct file name.</td></tr>
<tr><td>JEMC0252</td><td>INFO</td><td>{0} datasets rules loaded</td><td>It shows the amount of datasets rules loaded.</td></tr>
<tr><td>JEMC0253</td><td>WARNING</td><td>Rules file is not defined but the default file {0} exists</td><td>It occurs when a data path is defined and rules file name not. JEM tries to create a rule file on the file but the default file already exists. Please have a look to JEM environment configuration.</td></tr>
<tr><td>JEMC0254</td><td>ERROR</td><td>No rule has been loaded</td><td>It occurs when rules definition file contains wrong defintions and no rule has been loaded. Please have a look at rules file configuration.</td></tr>
<tr><td>JEMC0255</td><td>WARNING</td><td>Path "{0}" is undefined</td><td>It occurs when a rule definition contains a link to undefined path. Please have a look at rules file configuration.</td></tr>
<tr><td>JEMC0256</td><td>WARNING</td><td>"pathName" is a mandatory attribute</td><td>It occurs when a rule definition doesn't contain any path name. Please have a look at rules file configuration.</td></tr>
<tr><td>JEMC0257</td><td>ERROR</td><td>Unable to load rules : {0}</td><td>It occurs when JEM node is not able to load rule definition. Please have a look at JEM environment configuration folder.</td></tr>
<tr><td>JEMC0258</td><td>ERROR</td><td>Invalid data paths defintions: cluster has got {0} definitions, node {1}</td><td>It occurs when JEM node at startup checks is own data paths are coherent with data paths of cluster. The data paths must be logically  the same. Please have a look at JEM node configuration fils.</td></tr>
<tr><td>JEMC0259</td><td>ERROR</td><td>Invalid data paths defintion: path {0} does not exist</td><td>It occurs when JEM node at startup checks is own data paths are coherent with data paths of cluster. The data paths must be logically  the same. Please have a look at JEM node configuration file.</td></tr>
<tr><td>JEMC0260</td><td>ERROR</td><td>Unable to acquire lock for {0}</td><td>It occurs when JEM node is not able to use lock by semaphore a specific file. Please check what Hazelcast structure is not locked and contatc you JEM adminitrator.</td></tr>
<tr><td>JEMC0261</td><td>ERROR</td><td>Unable to release lock for {0}</td><td>It occurs when JEM node is not able to use lock by semaphore a specific file. Please check what Hazelcast structure is not locked and contatc you JEM adminitrator.</td></tr>
<tr><td>JEMC0262</td><td>ERROR</td><td>No rule has been defined</td><td>It occurs when JEM node is not able to load rule definition. Please have a look at JEM environment configuration folder.</td></tr>
<tr><td>JEMC0263</td><td>ERROR</td><td>No datasets pattern has been defined for rule with pathName {0}</td><td>It occurs when JEM node is not able to load rule definition. Please have a look at JEM environment configuration folder.</td></tr>
<tr><td>JEMC0264</td><td>ERROR</td><td>Upload are allowed only on the following GFS folder: LIBRARY, SOURCE, CLASS, BINARY</td><td>It occurs when user try to upload a file in the GFS in a folder different from LIBRARY, SOURCE, CLASS or BINARY.</td></tr>
<tr><td>JEMC0265</td><td>ERROR</td><td>Error while trying to upload file {0}. Exception {1}</td><td>It occurs there is an exception during the upload of a file.</td></tr>
<tr><td>JEMC0266</td><td>ERROR</td><td>Error while trying to create complete path of uploaded file {0}</td><td>It occurs there is an exception during the creation of upload of a file.</td></tr>
<tr><td>JEMC0267</td><td>ERROR</td><td>Error while trying to rename  temp file {0} to uploaded file {1}</td><td>It occurs there is an exception renaming temporary file to final one during uploading.</td></tr>
<tr><td>JEMC0268</td><td>ERROR</td><td>Error while trying to delete uploaded file {0}</td><td>It occurs there is an exception deleting to final file after upload.</td></tr>
<tr><td>JEMC0269</td><td>ERROR</td><td>Unable to login to JEM by REST call.</td><td>It occurs when JNDI JEM factory is not able to login to JEM.<br> Please check JEM login exception.</td></tr>
<tr><td>JEMC0270</td><td>ERROR</td><td>System.exit call is not allowed</td><td>It occurs when a java class call a System.exit inside the job execution.<br> Please check java code.</td></tr>
<tr><td>JEMC0271</td><td>ERROR</td><td>Property "{0}" is unknown.</td><td>It occurs when inside of a resource you used a property not known.<br> Please check definition.</td></tr>
<tr><td>JEMC0272</td><td>ERROR</td><td>Property "{0}" contains a wrong value.</td><td>It occurs when the value assigns to a property has got  awrong value.<br> Please check definition.</td></tr>
<tr><td>JEMC0273</td><td>INFO</td><td>Network interface {0} is used</td><td>It occurs when Jem choose which network interface to use.</td></tr>
<tr><td>JEMC0274</td><td>ERROR</td><td>To change the security manager is not allowed!</td><td>It occurs when you try to set a new Security manager but it's not allowed.<br>Please change your code to be compliant with JEM security rules.</td></tr>
<tr><td>JEMC0275</td><td>INFO</td><td>Job migration of map "{0}" is started</td><td>It occurs when the migration of jobs starts. Shows which map is affected.</td></tr>
<tr><td>JEMC0276</td><td>INFO</td><td>Job "{0}" has been migrated</td><td>It occurs when a job has been migrated. Shows the job id.</td></tr>
<tr><td>JEMC0277</td><td>ERROR</td><td>Job "{0}" hasn't been migrated due to an exception: {1}</td><td>It occurs when a job has been migrated. Shows the job id.</td></tr>
<tr><td>JEMC0278</td><td>INFO</td><td>Job migration of map "{0}" is ended</td><td>It occurs when the migration of jobs ends. Shows which map was affected.</td></tr>
<tr><td>JEMC0279</td><td>INFO</td><td>Resource migration is started</td><td>It occurs when the migration of resource starts.</td></tr>
<tr><td>JEMC0280</td><td>INFO</td><td>Resource "{0}" has been migrated</td><td>It occurs when a resource has been migrated.</td></tr>
<tr><td>JEMC0281</td><td>ERROR</td><td>Resource "{0}" hasn't been migrated due to an exception: {1}</td><td>It occurs when a resouce has been migrated. Shows the resource name.</td></tr>
<tr><td>JEMC0282</td><td>INFO</td><td>Resource migration is ended</td><td>It occurs when the migration of jobs ends. Shows which map was affected.</td></tr>
<tr><td>JEMC0283</td><td>INFO</td><td>XML: {0}</td><td>It occurs when the migration ends with exception and shows the XML.</td></tr>
<tr><td>JEMC0284</td><td>WARNING</td><td>{0} method is not supported from {1}</td><td>It occurs when the client access to HTTPS submitter without using POST.<br> Please checks the client implementation.</td></tr>
<tr><td>JEMC0285</td><td>WARNING</td><td>URI {0} action is not supported from {1}</td><td>It occurs when the client access to HTTPS submitter using a wrong URI.<br> Please checks the client implementation.</td></tr>
<tr><td>JEMC0286</td><td>WARNING</td><td>Wrong signature for user {0} from {1}</td><td>It occurs when the client access to HTTPS submitter using a wrong signature.<br> Please checks the client execution.</td></tr>
<tr><td>JEMC0287</td><td>WARNING</td><td>Signature for user {0} is missing from {1}</td><td>It occurs when the client access to HTTPS submitter without passing any signature.<br> Please checks the client execution.</td></tr>
<tr><td>JEMC0288</td><td>WARNING</td><td>Environment or password of JEM environment is not valid from {0}</td><td>It occurs when the client access to HTTPS submitter with worng environment or password.<br> Please checks the client execution.</td></tr>
<tr><td>JEMC0289</td><td>ERROR</td><td>Unable to callback {0} after the end of the job {1}</td><td>It occurs when the job lifecycle listener is not able to connect the clinet in HTTP listening mode.<br>Please have a look to the root exception.</td></tr></tbody></table>

<h2>Swarm component messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMO0001</td><td>INFO</td><td>Swarm node is starting</td><td>It occurs when the Swarm Node is starting. A Swarm node is a node that belong to different environments</td></tr>
<tr><td>JEMO0002</td><td>INFO</td><td>The configuration of Swarm Environment is not enable.</td><td>It occurs when active configuration for the Swarm Environment is not enable.</td></tr>
<tr><td>JEMO0003</td><td>INFO</td><td>Swarm node is shutting down</td><td>It occurs when the Swarm Node is shutting down. A Swarm node is a node that belong to different environments</td></tr>
<tr><td>JEMO0004</td><td>INFO</td><td>Swarm node shutdown is completed</td><td>It occurs when the Swarm Node is shut down. A Swarm node is a node that belong to different environments</td></tr>
<tr><td>JEMO0005</td><td>ERROR</td><td>Error while trying to notify the end of the routed job: {0}</td><td>It occurs when there is an exception during the notification of the end of a job that was routed</td></tr>
<tr><td>JEMO0006</td><td>INFO</td><td>Notifying the of the execution for routed job {0}</td><td>It occurs when the notification for the end of a routed job start.</td></tr>
<tr><td>JEMO0007</td><td>INFO</td><td>End of execution of routed job {0} is been notified</td><td>It occurs when the end of a routed job is been notified to the environment that route it</td></tr>
<tr><td>JEMO0008</td><td>ERROR</td><td>Hazelcast instance is null cannot process job {0}</td><td>It occurs when a ditributed task find a member down</td></tr>
<tr><td>JEMO0009</td><td>INFO</td><td>Routing job {0}</td><td>It occurs when the routing process start.</td></tr>
<tr><td>JEMO0010</td><td>INFO</td><td>Job {0} is been routed</td><td>It occurs when the routing process end.</td></tr>
<tr><td>JEMO0011</td><td>ERROR</td><td>Error while routing job: {0}</td><td>It occurs when there is an exception during the routing process of a job</td></tr>
<tr><td>JEMO0012</td><td>INFO</td><td>Removed job {0} from ROUTING QUEUE</td><td>It occurs when the system remove a job from ROUTING QUEUE</td></tr>
<tr><td>JEMO0013</td><td>INFO</td><td>Inserted job {0} in ROUTED QUEUE</td><td>It occurs when the system insert the job in the ROUTED QUEUE</td></tr>
<tr><td>JEMO0014</td><td>ERROR</td><td>Unable to execute the service for swarm nodes</td><td>It occurs when there is an exception inside of swarm nodes service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMO0015</td><td>ERROR</td><td>Unexpeted Exception</td><td>It occurs when an unespected exception occurs</td></tr>
<tr><td>JEMO0016</td><td>ERROR</td><td>Unable to store swarm node information in memory data map</td><td>It occurs when the swarm node is not able to store its data in Hazelcast.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMO0017</td><td>ERROR</td><td>Member removed "{0}" is not in {1} queue</td><td>Display the member which is not present on queue as expected. Internal error.</td></tr>
<tr><td>JEMO0018</td><td>ERROR</td><td>Unable to store node information in swarm memory data map</td><td>It occurs when the web node is not able to store its data in Swarm Hazelcast.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMO0019</td><td>ERROR</td><td>Unable to start swarm because it's disable by configuration</td><td>It occurs you try to start a node but the configuration is enable to false.<br>Please change the configuration and start again.</td></tr>
<tr><td>JEMO0020</td><td>ERROR</td><td>Unable to start swarm because members of swarm configuration is empty</td><td>It occurs you try to start a node but the configuration has no members defined.<br>Please change the configuration and start again.</td></tr>
<tr><td>JEMO0021</td><td>ERROR</td><td>Unable to get swarm configuration</td><td>It occurs when web app is not able to get sarm configuration to manage.<br>Please contact your JEM administrators.</td></tr></tbody></table>

<h2>Web component messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMG0001</td><td>ERROR</td><td>Executor call back exception.</td><td>Internal error during a command from user interface.</td></tr>
<tr><td>JEMG0002</td><td>INFO</td><td>Executor call back result {0}.</td><td>Internal error during a command from user interface.</td></tr>
<tr><td>JEMG0003</td><td>ERROR</td><td>Group "{0}" is not available, no member is running. Please try again</td><td>  </td></tr>
<tr><td>JEMG0004</td><td>INFO</td><td>JEM Group {0} is available</td><td>  </td></tr>
<tr><td>JEMG0005</td><td>ERROR</td><td>JEM Group {0} is unavailable</td><td>  </td></tr>
<tr><td>JEMG0006</td><td>INFO</td><td>Hazelcast node is starting</td><td>  </td></tr>
<tr><td>JEMG0007</td><td>INFO</td><td>Hazelcast node [{0}] started</td><td>Display the UUID of Hazelcast member</td></tr>
<tr><td>JEMG0008</td><td>ERROR</td><td>Current user {0} does not have permission for {1}</td><td>  </td></tr>
<tr><td>JEMG0009</td><td>ERROR</td><td>Current user {0} is not authenticated</td><td>  </td></tr>
<tr><td>JEMG0010</td><td>ERROR</td><td>Login for {0} is failed: Installation is needed</td><td>It occurs when you are still in config phase. Installation is needed. Use default grantor id and at least add an administrator</td></tr>
<tr><td>JEMG0011</td><td>ERROR</td><td>There is no user with username of {0}</td><td>  </td></tr>
<tr><td>JEMG0012</td><td>ERROR</td><td>Login failed</td><td>It occurs when user is not authorized or authenticated to access to JEM.</td></tr>
<tr><td>JEMG0013</td><td>ERROR</td><td>Password for account {0} was incorrect</td><td>It occurs when user typed a wrong password.</td></tr>
<tr><td>JEMG0014</td><td>ERROR</td><td>The account for username {0} is locked</td><td>It occurs when user is locked. Please contact your administrator to unlock it.</td></tr>
<tr><td>JEMG0015</td><td>ERROR</td><td>Login for {0} is failed: {1}</td><td>It occurs when user wans't able to login JEM</td></tr>
<tr><td>JEMG0016</td><td>INFO</td><td>User {0} logged in successfully</td><td>  </td></tr>
<tr><td>JEMG0017</td><td>INFO</td><td>User {0} logged off successfully</td><td>  </td></tr>
<tr><td>JEMG0018</td><td>ERROR</td><td>Unable to execute statistics remote command on all nodes</td><td>It occurs when receives an exception during the execution of future task on all node to extract statistics.<br>Check the showed exception.</td></tr>
<tr><td>JEMG0019</td><td>WARNING</td><td>This is the new installation</td><td>It occurs when there is new installation and there's not any administrator.<br>Connet with default grantor and define an administrator, and then logoff.</td></tr>
<tr><td>JEMG0020</td><td>INFO</td><td>Security framework is using {0} cache manager</td><td>It informs about which kind of cache Apache Shiro is using. When is MEMORY, means that JEM cluster is down, otherwise uses Halzecast layer to retrievs permissions.</td></tr>
<tr><td>JEMG0021</td><td>ERROR</td><td>Init context parameter 'hazelcast.config' is missing</td><td>It occurs when in web.xml the hazelcast configuration parameter is missing.<br>Check the web.xml configuration file, adding the right value for Hazelcast configuration.</td></tr>
<tr><td>JEMG0022</td><td>ERROR</td><td>Unable to lock "{0}" map in 10 seconds</td><td>It occurs when webappl wasn't able to lock Hazelcast map.<br>Check who is locking map or contact JEM administrator.</td></tr>
<tr><td>JEMG0023</td><td>ERROR</td><td>Unable to have a JEM member to perfom task: {0}</td><td>It occurs when webappl wasn't able to have a JEM node to schedule a remote executotion.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0024</td><td>ERROR</td><td>Hazelcast instance is null</td><td>It occurs when Hazelcast instance inside of webapp is null.<br>No action but contact JEM administrator.</td></tr>
<tr><td>JEMG0025</td><td>ERROR</td><td>Invalid queue name: {0}</td><td>It occurs when the service is called by web client with a wrong parameter, wrong queue name.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0026</td><td>ERROR</td><td>Role "{0}" already exists</td><td>It occurs when role is already defined.<br>Check the name of role and change name.</td></tr>
<tr><td>JEMG0027</td><td>ERROR</td><td>Role "{0}" doen't exist</td><td>It occurs when role is not defined.<br>Check the name of role and change name.</td></tr>
<tr><td>JEMG0028</td><td>ERROR</td><td>Unable to {0} resource: invalid resource instance "{1}"</td><td>It occurs when the resource passed to be managed is wrong.<br>Check resource defintion file or command.</td></tr>
<tr><td>JEMG0029</td><td>ERROR</td><td>Unable to submit job: {0} is null</td><td>It occurs during job submit when the user or password parameter is null.<br>Check command arguments.</td></tr>
<tr><td>JEMG0030</td><td>ERROR</td><td>Unable to submit job: invalid prejob instance "{0}" </td><td>It occurs during job submit when the object passed by http is not a prejob instance.<br>Check command arguments.</td></tr>
<tr><td>JEMG0031</td><td>ERROR</td><td>Unable to load user {0} attributes</td><td>It occurs during authorization is not able to load attributes for the user.<br>Check security framework configuration.</td></tr>
<tr><td>JEMG0032</td><td>ERROR</td><td>Unable to add permissions and roles out-of-the-box</td><td>It occurs during webapp start up, when JEM tried to load the permissions and roles defined for JEM itself.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0033</td><td>ERROR</td><td>Unable to retrieve job because "{0}" parameter is missing</td><td>It occurs during calling a servlet to retrieve job by id, the ID or queue name are missing.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0034</td><td>INFO</td><td>Job "{0}" has been correctly submitted. The job ID is "{1}" </td><td>Returns the successful submit of job, reporting the job id.</td></tr>
<tr><td>JEMG0035</td><td>ERROR</td><td>No job JCL has been submitted. Please check JCL file you choosed</td><td>It occurs when the submit service is not able to create a job because same arguments are missing.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0036</td><td>INFO</td><td>User id "{0}" configured for first installation</td><td>It shows user id configured to be used druing the first installation to define an administrator at least.</td></tr>
<tr><td>JEMG0037</td><td>ERROR</td><td>Unable to execute the service for common resource</td><td>It occurs when there is an exception inside of common resource service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0038</td><td>ERROR</td><td>Unable to execute the service for jobs</td><td>It occurs when there is an exception inside of jobs service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0039</td><td>ERROR</td><td>Unable to execute the service for login</td><td>It occurs when there is an exception inside of login service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0040</td><td>ERROR</td><td>Unable to execute the service for nodes</td><td>It occurs when there is an exception inside of nodes service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0041</td><td>ERROR</td><td>Unable to execute the service for roles</td><td>It occurs when there is an exception inside of roles service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0042</td><td>ERROR</td><td>Unable to execute the service for statistics</td><td>It occurs when there is an exception inside of statistics service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0043</td><td>ERROR</td><td>Unable to execute the service for info</td><td>It occurs when there is an exception inside of info service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0044</td><td>ERROR</td><td>Routing Config "{0}" doen't exist</td><td>It occurs when routing config is not defined.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0045</td><td>ERROR</td><td>Unable to execute the service for GFS</td><td>It occurs when there is an exception inside of gfs service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0046</td><td>ERROR</td><td>Unable to execute the service for RoutingConfig</td><td>It occurs when there is an exception inside of routing config service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0047</td><td>ERROR</td><td>Inconsistent entity: current: {0}, modified {1}</td><td>It occurs when you are trying to modify an entity that someone else has already chanegd and saved.<br>reapply own updates to new instance.</td></tr>
<tr><td>JEMG0048</td><td>ERROR</td><td>Unable to submit job. Exception: "{0}" </td><td>It occurs when it wasn't able to put the job in checking JCL queue. Please check persistent engine (database down) and contact your JEM administrator.</td></tr>
<tr><td>JEMG0049</td><td>ERROR</td><td>Unable to upload file. Exception: "{0}" </td><td>It occurs when it wasn't able to upload a file. Please contact your JEM administrator.</td></tr>
<tr><td>JEMG0050</td><td>ERROR</td><td>Unable to create certificate. Parameter "{0}" is missing</td><td>It occurs when it wasn't able to upload a certificate or userid. Please contact your JEM administrator.</td></tr>
<tr><td>JEMG0051</td><td>ERROR</td><td>Unable to add certificate. Exception: "{0}" </td><td>It occurs when it wasn't able to add a certificate and userid. Please contact your JEM administrator.</td></tr>
<tr><td>JEMG0052</td><td>INFO</td><td>Alias "{0}" has been correctly created</td><td>Returns the successful creation of alias.</td></tr>
<tr><td>JEMG0053</td><td>INFO</td><td>Job has been correctly submitted. The job ID is "{0}" </td><td>Returns the successful submit of job, reporting the job id.</td></tr>
<tr><td>JEMG0054</td><td>ERROR</td><td>Unable to call purge task for job {0} </td><td>It occurs when you try to pruge jobs by UI but the distributed executor failed. Please contact your JEM administrator.</td></tr>
<tr><td>JEMG0055</td><td>ERROR</td><td>Unable to execute the service for custom resource definition</td><td>It occurs when there is an exception inside of common resource service.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0056</td><td>ERROR</td><td>Error in multicast service</td><td>It occurs when there is an exception in the multicast service.</td></tr>
<tr><td>JEMG0057</td><td>WARNING</td><td>Received from host {0} unknown message on JEM multicast group {0}:{1}. Unknown message: {2}</td><td>It occurs when we received an unknown message on JEM multicast group and port.</td></tr>
<tr><td>JEMG0058</td><td>INFO</td><td>Received from host {0} JEM cluster nodes addresses: {1}</td><td>It occurs when we received the list of nodes of JEM cluster from the JEM multicast service.</td></tr>
<tr><td>JEMG0060</td><td>INFO</td><td>{0} service {1}.</td><td>It occurs when a service change status.</td></tr>
<tr><td>JEMG0061</td><td>WARNING</td><td>Unable to stop {0} service gracefully.</td><td>It occurs when a service can't be stopped gracefully.</td></tr>
<tr><td>JEMG0062</td><td>WARNING</td><td>No JEM Cluster detected try again in {0} seconds.</td><td>It occurs when the web application cannot connect to the JEM cluster probably because is down.</td></tr>
<tr><td>JEMG0063</td><td>ERROR</td><td>Unable to call executor {0}.</td><td>It occurs when the web application is not able to call an executor.<br> Please have a look to generated exception.</td></tr>
<tr><td>JEMG0064</td><td>ERROR</td><td>Unable to indent document {0}.</td><td>It occurs when the web application try to indent a document but it receives an error.<br> Please have a look to generated exception.</td></tr>
<tr><td>JEMG0065</td><td>ERROR</td><td>Unable to execute the service for certificates management</td><td>It occurs when there is an exception inside of certificate manager.<br>Contact JEM administrator.</td></tr>
<tr><td>JEMG0066</td><td>INFO</td><td>The sleeping thread {0} was unexpectedly interrupted</td><td>It occours when a thread that was sleeping is interrupted for some reasons</td></tr>
<tr><td>JEMG0067</td><td>ERROR</td><td>Unable to call executor. Cause: {0}.</td><td>It occurs when the web application is not able to call an executor.<br> Please have a look to generated exception.</td></tr>
<tr><td>JEMG0068</td><td>INFO</td><td>Keystore file "{0}" has been read from system property "{1}"</td><td>It occurs when the web application is started and the key store to connect to JEM cluster is mandatory. Informs that the file path is read by system property.</td></tr>
<tr><td>JEMG0069</td><td>INFO</td><td>Keystore file "{0}" has been read from Halzelcast config, absolute path</td><td>It occurs when the web application is started and the key store to connect to JEM cluster is mandatory. Informs that the file absolute path is read by Hazelcast configuration file.</td></tr>
<tr><td>JEMG0070</td><td>INFO</td><td>Keystore file "{0}" has been read from Halzelcast config, relative path</td><td>It occurs when the web application is started and the key store to connect to JEM cluster is mandatory. Informs that the file relative path is read by Hazelcast configuration file and uses the ServletContext to read the file.</td></tr></tbody></table>

<h2>Ant messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMA0001</td><td>ERROR</td><td>Data path is null</td><td>It occurs when the system property <pre><code>jem.data</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMA0002</td><td>ERROR</td><td>Data description "{0}" not found</td><td>It occurs when a data description is not defined in JCL but the program needs for it.<br> Please check JCL data description definition.</td></tr>
<tr><td>JEMA0003</td><td>ERROR</td><td>Unable to create a data description implementation</td><td>It occurs when a data description implementation method throw an exception.<br> Please check JCL data description definition.</td></tr>
<tr><td>JEMA0004</td><td>ERROR</td><td>RMI port is null</td><td>It occurs when the system property <pre><code>jem.rmi.port</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMA0005</td><td>ERROR</td><td>Data description doesn't have 'name' attribute</td><td>It occurs when a data description in JCL does't have <pre><code>name</code></pre> attribute.<br>Check data description definition.</td></tr>
<tr><td>JEMA0006</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : MultiDataset is not allowed in STEP-EXEC</td><td>It occurs when you try to define a data description with many datasets and this is possibile because the datasets are cahnged in environment variables and not in a list.<br>Check data description definition.</td></tr>
<tr><td>JEMA0007</td><td>ERROR</td><td>Output path is null</td><td>It occurs when the system property <pre><code>jem.output</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMA0008</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : Disposition wrong with a multi: only SHR is allowed</td><td>It occurs when you try to access to data description with many datasets without using SHR disposition.<br>Check data description definition.</td></tr>
<tr><td>JEMA0009</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a reference: only SHR is allowed</td><td>It occurs when you try to access to data description reference without using SHR disposition which is mandatory.<br>Check data description definition.</td></tr>
<tr><td>JEMA0010</td><td>ERROR</td><td>Data description "{0}", "{1}" : Dataset doesn't exist</td><td>It occurs when you try to access to a dataset which doesn't exist.<br>Check data description definition or file system.</td></tr>
<tr><td>JEMA0011</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : File not found</td><td>It occurs when you try to access to file which is not found.<br>Check data description definition or file system.</td></tr>
<tr><td>JEMA0012</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Dataset is not a reference</td><td>It occurs when you try to access to a reference but dataset is not a reference.<br>Check data description definition.</td></tr>
<tr><td>JEMA0013</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a temporary file: only NEW is allowed</td><td>It occurs when you try to access to temporary dataset without using NEW disposition which is mandatory.<br>Check data description definition.</td></tr>
<tr><td>JEMA0014</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : Dataset doesn't have 'name' attribute</td><td>It occurs when you try to define a data set without <pre><code>name</code></pre> attribute.<br>Check data description definition.</td></tr>
<tr><td>JEMA0015</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Dataset already exists</td><td>It occurs when you try to access to dataset using NEW disposition but the data set already exists.<br>Check data description definition and file system.</td></tr>
<tr><td>JEMA0016</td><td>ERROR</td><td>Data description name "{0}" is not a OutputStream instance but "{1}"</td><td>It occurs when data description is not a output stream, as expect<br>Check JCL definition.</td></tr>
<tr><td>JEMA0017</td><td>ERROR</td><td>Data description name "{0}" is not a InputStream instance but "{1}"</td><td>It occurs when data description is not a input stream, as expect<br>Check JCL definition.</td></tr>
<tr><td>JEMA0018</td><td>ERROR</td><td>Data description "{0}" is missing</td><td>It occurs when a mandatory data description is not defined in JCL.<br>Check data description definition.</td></tr>
<tr><td>JEMA0019</td><td>ERROR</td><td>Shell is not defined</td><td>It occurs when a shell script task is defined but the shell to use is missing.<br>Check JCL task definition.</td></tr>
<tr><td>JEMA0020</td><td>ERROR</td><td>Data source value is empty</td><td>It occurs when you try to define a data set using data source attribute which is empty even if defined.<br>Check data description definition.</td></tr>
<tr><td>JEMA0021</td><td>ERROR</td><td>Data source name attribute is empty</td><td>It occurs when you try to define a data source but the name attribute is empty even if defined.<br>Check data source definition.</td></tr>
<tr><td>JEMA0022</td><td>ERROR</td><td>Data source resource attribute is empty</td><td>It occurs when you try to define a data source but the resource attribute is empty even if defined.<br>Check data source definition.</td></tr>
<tr><td>JEMA0023</td><td>ERROR</td><td>Lock name attribute is empty</td><td>It occurs when you try to define a lock but the name attribute is empty even if defined.<br>Check lock definition.</td></tr>
<tr><td>JEMA0024</td><td>ERROR</td><td>Task "{0}" is not present in the procedure "{0}": overriding is not allowed</td><td>It occurs when you try to override a task inside a procedure but the task is not defined in procedure definition.<br>Check procedure definition.</td></tr>
<tr><td>JEMA0025</td><td>ERROR</td><td>Only one nested element allowed</td><td>It occurs when you try to define more than one task inside of procedure definition.<br>use <pre><code>SEQUENTIAL</code></pre> tasks of ANT if more than one task is needed.</td></tr>
<tr><td>JEMA0026</td><td>ERROR</td><td>'addTask' method is called with a task that is not an unknown element but is a "{0}" </td><td>It occurs when you try to define a task inside a procedure but the task is not a UnknownElement.<br>Check ANT log because this is ANT internal error.</td></tr>
<tr><td>JEMA0027</td><td>ERROR</td><td>Data source is not well defined: 'resource' is null</td><td>It occurs when data source element doesn't contain <pre><code>resource</code></pre>.<br>Check JCL data source definition.</td></tr>
<tr><td>JEMA0028</td><td>ERROR</td><td>Access to "{0}" is not allowed</td><td>It occurs when you try to access to a resource but you're not authorized.<br>Check permissions on resources that job user has got.</td></tr>
<tr><td>JEMA0029</td><td>ERROR</td><td>Key  "{0}" for resource  "{1}" can not be overrided</td><td>It occurs when you try to override a property which is defined as not overridable.<br>Check resource definition.</td></tr>
<tr><td>JEMA0030</td><td>ERROR</td><td>Resorce "{0}" with type "{1}" is not supported</td><td>It occurs when you try to use a resource which has go a type not supported.<br>Check with JEM administrator which types of resources are available.</td></tr>
<tr><td>JEMA0031</td><td>ERROR</td><td>Job name is null</td><td>It occurs when the job name is missing.<br>Check JCL and fill name attribute project element or use <pre><code>jem.job.name</code></pre> property.</td></tr>
<tr><td>JEMA0032</td><td>ERROR</td><td>Property "{0}" must be job, step or task, instead of "{1}"</td><td>It occurs when the <pre><code>jem.job.lockingScope</code></pre> property is wrong.<br>Check JCL using the right locking scope.</td></tr>
<tr><td>JEMA0033</td><td>INFO</td><td>Job is using "{0}" locking scope.</td><td>It informs what kind of locking scope the job is using.</td></tr>
<tr><td>JEMA0034</td><td>INFO</td><td>Data description instance: "{0}"</td><td>It informs what data description is currently used.</td></tr>
<tr><td>JEMA0035</td><td>INFO</td><td>Data source instance: "{0}"</td><td>It informs what data source is currently used.</td></tr>
<tr><td>JEMA0036</td><td>ERROR</td><td>Unable to complete storing GDG : {0}</td><td>It occurs when an exception is thrown during the commit phase on GDG.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMA0037</td><td>ERROR</td><td>Unable to unbind resources from JNDI: {0}</td><td>It occurs when an exception is thrown during the unbind phase of JNDI resources.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMA0038</td><td>ERROR</td><td>RMI object {0} is not binded</td><td>It occurs when it tries to get object by RMI but is not binded.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMA0039</td><td>ERROR</td><td>Security Manager already instantiated.</td><td>It occurs when it tries to get a new batch security manager but is already instantiated.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMA0040</td><td>ERROR</td><td>Error while starting job {0}</td><td>It occurs when for any exception, ANT is stopped during the initialization phase.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMA0041</td><td>ERROR</td><td>Dataset name attribute is empty</td><td>It occurs when you try to define a dataset but the name attribute is empty even if defined.<br>Check lock definition.</td></tr>
<tr><td>JEMA0042</td><td>INFO</td><td>Sort is using the following comparator class: {0}</td><td>It occurs when you are using SORT utility. It show which comparator class is used.</td></tr>
<tr><td>JEMA0043</td><td>INFO</td><td>Sort is using default comparator class</td><td>It occurs when you are using SORT utility without any comparator. It uses the default comparator.</td></tr>
<tr><td>JEMA0044</td><td>WARNING</td><td>Unable to load sort statements from COMMAND data description: {0}</td><td>It occurs when you are using SORT utility but you don't put any command. It uses the default comparator.</td></tr>
<tr><td>JEMA0045</td><td>INFO</td><td>Sort statements from COMMAND data description: {0}</td><td>It occurs when you are using SORT utility. It shows the commands to use to sort.</td></tr>
<tr><td>JEMA0046</td><td>WARNING</td><td>Syntax error parsing sort statement "{0}": {1}</td><td>It occurs when you are using SORT utility and commands contain some mistakes.<br> Please check the syntax of your command.</td></tr>
<tr><td>JEMA0047</td><td>ERROR</td><td>JCL Validation error, look:"{0}"</td><td>It occurs when JCL validation fails. <br>Check JCL definition.</td></tr>
<tr><td>JEMA0048</td><td>ERROR</td><td>JCL validator file not found, look:"{0}"</td><td>It occurs when the file is not found<br>Check definition.</td></tr>
<tr><td>JEMA0049</td><td>ERROR</td><td>JCL validator file has an invalid value, look:"{0}"</td><td>It occurs when the file name has an invalid value<br>Check definition.</td></tr>
<tr><td>JEMA0050</td><td>ERROR</td><td>JCL validator did not find a SAX-compatible TransformerFactory</td><td>It occurs when there isn't a SAX-compatible TransformerFactory<br>Check xalan library.</td></tr>
<tr><td>JEMA0051</td><td>INFO</td><td>JCL validator successfully loaded with "{0}"</td><td>Annunce to have successfully loaded the xslt validator.</td></tr>
<tr><td>JEMA0052</td><td>ERROR</td><td>WrapperTask accepts ONLY a ANT task</td><td>It occurs when you added more than a ANT task to a wrapper task.<br>Please check JCL defintion.</td></tr>
<tr><td>JEMA0053</td><td>ERROR</td><td>Binary path is null</td><td>It occurs when the system property <pre><code>jem.bianry</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMA0054</td><td>ERROR</td><td>COMMAND attribute is not allowed</td><td>It occurs when the ExecBinaryTask is used but COMMAND is not allowed.<br> Please use EXECUTABLE.</td></tr>
<tr><td>JEMA0055</td><td>ERROR</td><td>EXECUTABLE attribute is missing</td><td>It occurs when the ExecBinaryTask is used but EXECUTABKE is missing.<br> Please use EXECUTABLE.</td></tr>
<tr><td>JEMA0056</td><td>ERROR</td><td>{0} is not supported</td><td>It occurs when the ExecBinaryTask is used but operating system is not supported.</td></tr>
<tr><td>JEMA0057</td><td>ERROR</td><td>Unable to load JCL validator from "{0}"</td><td>It occurs when the validator engine is not able to load validator file.<br>Please check validator file defintion.</td></tr>
<tr><td>JEMA0058</td><td>WARNING</td><td>Unable to parse sort statements from COMMAND data description.</td><td>It occurs when you are using SORT utility but you had got an error parsng or reading statement. It uses the default comparator.</td></tr>
<tr><td>JEMA0059</td><td>ERROR</td><td>Unable to create internal lock manager.</td><td>It occurs when you are not able to create a locker which should lock resourcess.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMA0060</td><td>ERROR</td><td>Unable to get lock for resources.</td><td>It occurs when you are not able to get lock for requested resources.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMA0061</td><td>ERROR</td><td>Unable to unlock resources.</td><td>It occurs when you are not able to unlock resources.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMA0062</td><td>INFO</td><td>"{0}" bytes have been written</td><td>It occurs when the copy task is ended, showing how many bytes have been written.</td></tr>
<tr><td>JEMA0063</td><td>ERROR</td><td>{0} parameter missing</td><td>It occurs when an attribute is missing but mandatory.<br>Please check your ANT task.</td></tr>
<tr><td>JEMA0064</td><td>ERROR</td><td>GfsManager instance is null</td><td>It occurs when GFS manager is null. If happems, there is an internal error.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMA0065</td><td>INFO</td><td>{0} files have been uploaded</td><td>It occurs when the upload task is ended, showing how many files have been uploaded.</td></tr>
<tr><td>JEMA0066</td><td>WARNING</td><td>{0} files haven't been uploaded due to an error</td><td>It occurs when the upload task is ended, showing how many files haven't been uploaded.<br>Please see ANT task log.</td></tr>
<tr><td>JEMA0067</td><td>INFO</td><td>Destination GFS type:  "{0}" </td><td>It occurs when the upload task is started, showing the GFS type where the files will be uploaded.</td></tr>
<tr><td>JEMA0068</td><td>INFO</td><td>Local source folder:  "{0}" with {1} files to upload</td><td>It occurs when the upload task is started, showing the folder where the files are.</td></tr>
<tr><td>JEMA0069</td><td>INFO</td><td>Copying file "{0}" to JEM</td><td>It occurs when the upload task starts uploading a file to JEM.</td></tr>
<tr><td>JEMA0070</td><td>ERROR</td><td>Invalid meta data area: duplicated tag "{0}"</td><td>It occurs when the comments on the script to submit have got the begin element twice.<br />Please have a look to the script and metadata part.</td></tr>
<tr><td>JEMA0071</td><td>ERROR</td><td>Invalid meta data area: missing tag "{0}"</td><td>It occurs when the comments on the script to submit doesn't have some elements.<br />Please have a look to the script and metadata part.</td></tr>
<tr><td>JEMA0072</td><td>ERROR</td><td>Disposition is missing for data description "{0}"</td><td>It occurs when the dispostion of data description is missing.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMA0073</td><td>ERROR</td><td>SYSOUT has been specified with a dataset for data description "{0}". Not allowed</td><td>It occurs when you put both SYSOUT and a DSN parameters for a data description.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMA0074</td><td>ERROR</td><td>More than 1 dataset has been specified with DATASOURCE key word for data description "{0}". Not allowed</td><td>It occurs when you put both DATASOURE and more than 1 dataset for a data description.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMA0075</td><td>ERROR</td><td>Dataset name and content are null for data description "{0}"</td><td>It occurs when you put nothing for a data description.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMA0076</td><td>ERROR</td><td>PROPERTIES syntax error for data source "{0}"</td><td>It occurs when you put a wrong syntax for properteis for a data source.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMA0076</td><td>WARNING</td><td>Java Task "{0}" has been changed setting attribute fork=false. </td><td>It occurs when you have a JAVA ANT task in your JCL defined with attribute fork=true. This is not allowed for security reason.<br>JEM overrides your configuration, setting the fork attribute to false.</td></tr></tbody></table>

<h2>SpringBatch messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMS0001</td><td>ERROR</td><td>Data path is null</td><td>It occurs when the system property <pre><code>jem.data</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMS0002</td><td>ERROR</td><td>RMI port is null</td><td>It occurs when the system property <pre><code>jem.rmi.port</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMS0003</td><td>ERROR</td><td>Data description doesn't have 'name' attribute</td><td>It occurs when a data description in JCL does't have <pre><code>name</code></pre> attribute.<br>Check data description definition.</td></tr>
<tr><td>JEMS0004</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : MultiDataset is not allowed with ItemWriter</td><td>It occurs when you try to define a data description with many datasets to write and this is not allowed.<br>Check data description definition.</td></tr>
<tr><td>JEMS0005</td><td>ERROR</td><td>Output path is null</td><td>It occurs when the system property <pre><code>jem.output</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMS0006</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : Disposition wrong with a ItemReader: only SHR is allowed</td><td>It occurs when you try to access to data description with ItemReader without using SHR disposition.<br>Check data description definition.</td></tr>
<tr><td>JEMS0007</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a temporary file: only NEW is allowed</td><td>It occurs when you try to access to temporary dataset without using NEW disposition which is mandatory.<br>Check data description definition.</td></tr>
<tr><td>JEMS0008</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : Dataset doesn't have 'name' attribute</td><td>It occurs when you try to define a data set without <pre><code>name</code></pre> attribute.<br>Check data description definition.</td></tr>
<tr><td>JEMS0009</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Dataset already exists</td><td>It occurs when you try to access to dataset using NEW disposition but the data set already exists.<br>Check data description definition and file system.</td></tr>
<tr><td>JEMS0010</td><td>ERROR</td><td>Data description name "{0}" is not a OutputStream instance but "{1}"</td><td>It occurs when data description is not a output stream, as expect<br>Check JCL definition.</td></tr>
<tr><td>JEMS0011</td><td>ERROR</td><td>Data description name "{0}" is not a InputStream instance but "{1}"</td><td>It occurs when data description is not a input stream, as expect<br>Check JCL definition.</td></tr>
<tr><td>JEMS0012</td><td>ERROR</td><td>Data source value is empty</td><td>It occurs when you try to define a data set using data source attribute which is empty even if defined.<br>Check data description definition.</td></tr>
<tr><td>JEMS0013</td><td>ERROR</td><td>Data source name attribute is empty</td><td>It occurs when you try to define a data source but the name attribute is empty even if defined.<br>Check data source definition.</td></tr>
<tr><td>JEMS0014</td><td>ERROR</td><td>Data source resource attribute is empty</td><td>It occurs when you try to define a data source but the resource attribute is empty even if defined.<br>Check data source definition.</td></tr>
<tr><td>JEMS0015</td><td>ERROR</td><td>Lock name attribute is empty</td><td>It occurs when you try to define a lock but the name attribute is empty even if defined.<br>Check lock definition.</td></tr>
<tr><td>JEMS0016</td><td>ERROR</td><td>Data source is not well defined: 'resource' is null</td><td>It occurs when data source element doesn't contain <pre><code>resource</code></pre>.<br>Check JCL data source definition.</td></tr>
<tr><td>JEMS0017</td><td>ERROR</td><td>Access to "{0}" is not allowed</td><td>It occurs when you try to access to a resource but you're not authorized.<br>Check permissions on resources that job user has got.</td></tr>
<tr><td>JEMS0018</td><td>ERROR</td><td>Key  "{0}" for resource  "{1}" can not be overrided</td><td>It occurs when you try to override a property which is defined as not overridable.<br>Check resource definition.</td></tr>
<tr><td>JEMS0019</td><td>ERROR</td><td>Resorce "{0}" with type "{1}" is not supported</td><td>It occurs when you try to use a resource which has go a type not supported.<br>Check with JEM administrator which types of resources are available.</td></tr>
<tr><td>JEMS0020</td><td>ERROR</td><td>Job name is null</td><td>It occurs when the job name is missing.<br>Check JCL and fill name attribute project element or use <pre><code>jem.job.name</code></pre> property.</td></tr>
<tr><td>JEMS0021</td><td>ERROR</td><td>Property 'lockingScope' must be job' or 'step, instead of "{0}"</td><td>It occurs when the <pre><code>lockingScope</code></pre> property is wrong.<br>Check JCL using the right locking scope.</td></tr>
<tr><td>JEMS0022</td><td>INFO</td><td>Job "{0}" is using "{1}" locking scope.</td><td>It informs what kind of locking scope the job is using.</td></tr>
<tr><td>JEMS0023</td><td>INFO</td><td>Data description instance: "{0}"</td><td>It informs what data description is currently used.</td></tr>
<tr><td>JEMS0024</td><td>INFO</td><td>Data source instance: "{0}"</td><td>It informs what data source is currently used.</td></tr>
<tr><td>JEMS0025</td><td>ERROR</td><td>Unable to complete storing GDG : {0}</td><td>It occurs when an exception is thrown during the commit phase on GDG.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMS0026</td><td>ERROR</td><td>RMI object {0} is not binded</td><td>  </td></tr>
<tr><td>JEMS0027</td><td>ERROR</td><td>Security Manager already instantiated.</td><td>  </td></tr>
<tr><td>JEMS0028</td><td>ERROR</td><td>Error while starting job {0}</td><td>  </td></tr>
<tr><td>JEMS0029</td><td>ERROR</td><td>Dataset name attribute is empty</td><td>It occurs when you try to define a dataset but the name attribute is empty even if defined.<br>Check lock definition.</td></tr>
<tr><td>JEMS0030</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : Disposition wrong with a ItemWriter: SHR is not allowed</td><td>It occurs when you try to access to data description with ItemWriter using SHR disposition.<br>Check data description definition.</td></tr>
<tr><td>JEMS0031</td><td>ERROR</td><td>Resources instance is invalid. Must 1 but is {0}</td><td>It occurs when a item sets resources which are read by JCL but the container has more than 1 resource or null<br>Check data description definition.</td></tr>
<tr><td>JEMS0032</td><td>ERROR</td><td>Delegate is mandatory property to set. Instance is null</td><td>It occurs when a item doesn't have any delegate.<br>Check data description definition.</td></tr>
<tr><td>JEMS0033</td><td>ERROR</td><td>Input resource must not be null, must exists, must be readable and must be a Dataset.</td><td>It occurs when a item is not able to read the resource for one of described cases.<br>Check data description definition.</td></tr>
<tr><td>JEMS0034</td><td>ERROR</td><td>Reader must be open before it can be read</td><td>It occurs when a reader engine is null during the read phase.<br>Check how the item reader is called.</td></tr>
<tr><td>JEMS0035</td><td>ERROR</td><td>"{0}" bean is not defined</td><td>It occurs when JEM bean is not present in JCL.<br>Check JCL and add JEM bean defining all necessary attributes.</td></tr>
<tr><td>JEMS0036</td><td>ERROR</td><td>"{0}" bean is not a "{1}" bean instance but "{2}"</td><td>It occurs when for JEM bean it's defined a different class in JCL.<br>Check JCL and correct the JEM bean defintion using JemBean class.</td></tr>
<tr><td>JEMS0037</td><td>WARNING</td><td>Unable to create dataset implementation: {0}</td><td>It occurs when the reader is not able to create a dataset implementation.<br>Check JCL and correct the JCL or contact your JM administrator.</td></tr>
<tr><td>JEMS0038</td><td>ERROR</td><td>Unable to load data description "{0}", cause: "{1}"</td><td>It occurs when you are not able to create a data description implementation.<br>Check data description definition and generated exception.</td></tr>
<tr><td>JEMS0039</td><td>ERROR</td><td>Unable to get lock for resources.</td><td>It occurs when you are not able to get lock for requested resources.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMS0040</td><td>ERROR</td><td>Unable to unlock resources.</td><td>It occurs when you are not able to unlock resources.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMS0041</td><td>ERROR</td><td>Unable to create internal lock manager.</td><td>It occurs when you are not able to create a locker which should lock resourcess.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMS0042</td><td>ERROR</td><td>Unable to notify change step status to JEM node.</td><td>It occurs when you are not able to send by RMI the change step status.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMS0043</td><td>ERROR</td><td>Unable to consume necessary information by JNDI context</td><td>It occurs when it is not able to access to JNDI.<br> Please check generated exception.</td></tr>
<tr><td>JEMS0044</td><td>ERROR</td><td>Unable to load GDG : {0}</td><td>It occurs when an exception is thrown during GDG information loading.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMS0045</td><td>ERROR</td><td>{0} ended with exception: {1}</td><td>It occurs when an exception is thrown during tasklet execution.</td></tr>
<tr><td>JEMS0046</td><td>INFO</td><td>Echo: {0}</td><td>It occurs when Echotasklet is running.</td></tr>
<tr><td>JEMS0047</td><td>ERROR</td><td>Unable to unbind resources from JNDI: {0}</td><td>It occurs when an exception is thrown during the unbind phase of JNDI resources.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMS0048</td><td>ERROR</td><td>Unable to create JNDI context: {0}</td><td>It occurs when an exception is thrown during the JNDI context creation.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMS0049</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" dataset does not exist</td><td>It occurs when you try to access to dataset using a disposition different from NEWbut the data does not exists.<br>Check data description definition and file system.</td></tr>
<tr><td>JEMS0050</td><td>ERROR</td><td>Class "{0}" is not an instance of Runnable or without ToBeExecuted annotation</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job because is not a Runnable or without ToBeExecuted annotation.</td></tr>
<tr><td>JEMS0051</td><td>ERROR</td><td>Mandatory variable "className" is missing</td><td>It occurs when the JEM work item doesn't have all necessary parameter.<br>Check JCL.</td></tr>
<tr><td>JEMS0052</td><td>ERROR</td><td>Unable to load class "{0}"</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job</td></tr>
<tr><td>JEMS0053</td><td>INFO</td><td>"{0}" bytes have been written</td><td>It occurs when the copy task is ended, showing how many bytes have been written.</td></tr>
<tr><td>JEMS0054</td><td>ERROR</td><td>Class "{0}" does not have any public static void main method</td><td>It occurs whene the launcher can try to execute a java main class but the class does not have any main method.<br>Check the class  and the signature of main method.</td></tr></tbody></table>

<h2>GDG component messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMD0001</td><td>ERROR</td><td>dd={0}, dsn={1} doesn't exist</td><td>  </td></tr>
<tr><td>JEMD0002</td><td>ERROR</td><td>dd={0}, dsn={1} Offset greater than 0 and not allowed in {2}</td><td>  </td></tr>
<tr><td>JEMD0003</td><td>ERROR</td><td>dd={0}, dsn={1} Offset equals or less than 0 and not allowed in NEW</td><td>  </td></tr>
<tr><td>JEMD0004</td><td>ERROR</td><td>dd={0}, dsn={1} exists</td><td>  </td></tr>
<tr><td>JEMD0005</td><td>ERROR</td><td>Relative position {0} is too high</td><td>  </td></tr>
<tr><td>JEMD0006</td><td>ERROR</td><td>File is null</td><td>  </td></tr>
<tr><td>JEMD0007</td><td>ERROR</td><td>{0} already exists</td><td>  </td></tr>
<tr><td>JEMD0008</td><td>ERROR</td><td>{0} unable to create generation 0</td><td>  </td></tr>
<tr><td>JEMD0009</td><td>ERROR</td><td>{0} unable to create directories</td><td>  </td></tr>
<tr><td>JEMD0010</td><td>ERROR</td><td>File {0} not found</td><td>  </td></tr>
<tr><td>JEMD0011</td><td>ERROR</td><td>{0} is not a directory</td><td>  </td></tr>
<tr><td>JEMD0012</td><td>ERROR</td><td>Last Generation is not an Integer: {0}</td><td>  </td></tr>
<tr><td>JEMD0013</td><td>ERROR</td><td>Last Generation is not setted</td><td>  </td></tr></tbody></table>

<h2>License component messages (Enterprise Edition Only)</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEML0001</td><td>ERROR</td><td>File {0} is not a valid license {1}.</td><td>  </td></tr>
<tr><td>JEML0002</td><td>ERROR</td><td>File {0} contains the following license {1} that is for module {2} while you need a license for module {3}</td><td>  </td></tr>
<tr><td>JEML0003</td><td>ERROR</td><td>File {0} contains the following license {1} that has expired.</td><td>  </td></tr>
<tr><td>JEML0004</td><td>INFO</td><td>File {0} contains a valid license: {1}.</td><td>  </td></tr>
<tr><td>JEML0005</td><td>ERROR</td><td>Error while trying to read public key:{0} for license decryption.</td><td>  </td></tr>
<tr><td>JEML0006</td><td>ERROR</td><td>Public key {0} is not a valid key.</td><td>  </td></tr>
<tr><td>JEML0007</td><td>ERROR</td><td>License max number of nodes reached. Actual number of nodes in the cluster: {0}, max nodes in license: {1}.</td><td>  </td></tr>
<tr><td>JEML0008</td><td>INFO</td><td>Checking license...</td><td>  </td></tr>
<tr><td>JEML0009</td><td>ERROR</td><td>Unable to unmarshall XML license.</td><td>  </td></tr></tbody></table>

<h2>ANT utilities messages (Enterprise Edition Only)</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMZ0001</td><td>INFO</td><td>{0} on "{1}" is ended. Complete file: {2}</td><td>It occurs when the indicated phase on gdg is completed.</td></tr>
<tr><td>JEMZ0002</td><td>WARNING</td><td>File "{0}" is not deleted</td><td>It occurs when during the cleanup phase it is not able to delete the indicated file.</td></tr>
<tr><td>JEMZ0003</td><td>INFO</td><td>File "{0}" is deleted</td><td>It occurs when during the cleanup phase the indicated file is deleted.</td></tr>
<tr><td>JEMZ0004</td><td>ERROR</td><td>"{0}" command syntax error in command "{1}" </td><td>It occurs when syntax of command is not correct.<br>Check command in JCL and correct it.</td></tr>
<tr><td>JEMZ0005</td><td>INFO</td><td>Generation "{0}" is created</td><td>It occurs when after the GDG defintion, an empty generation is created.</td></tr>
<tr><td>JEMZ0006</td><td>INFO</td><td>Generation key "{0}" is removed</td><td>It occurs when during the rebuild phase, the key is not longer valid and it must be removed from root.</td></tr>
<tr><td>JEMZ0007</td><td>INFO</td><td>File "{0}" with key "{1}" is added</td><td>It occurs when during the rebuild phase a new file with a specific key is added to root.</td></tr>
<tr><td>JEMZ0008</td><td>INFO</td><td>GDG "{0}" has got generation zero to "{1}"</td><td>It occurs when after rebuild phase a new generation 0 is set and saved to root.</td></tr>
<tr><td>JEMZ0009</td><td>INFO</td><td>Resource "{0}" XML definition is created</td><td>It occurs when a new resource is created and added to JEM.</td></tr>
<tr><td>JEMZ0010</td><td>ERROR</td><td>Data description name "{0}" is not a OutputStream instance but "{1}"</td><td>It occurs when data description is not a output stream, as expect.<br>Check JCL definition.</td></tr>
<tr><td>JEMZ0011</td><td>ERROR</td><td>Data description name "{0}" is not a InputStream instance but "{1}"</td><td>It occurs when data description is not a input stream, as expect.<br>Check JCL definition.</td></tr>
<tr><td>JEMZ0012</td><td>INFO</td><td>"{0}" resources XML definitions are created</td><td>It informs about how many resources defintions are created.</td></tr>
<tr><td>JEMZ0013</td><td>ERROR</td><td>Resource "{0}" is not removed</td><td>It informs that resource is not removed.</td></tr>
<tr><td>JEMZ0014</td><td>INFO</td><td>Resource "{0}" is removed</td><td>It informs that resource is removed.</td></tr>
<tr><td>JEMZ0015</td><td>INFO</td><td>Resource "{0}" is added</td><td>It informs that resource is added.</td></tr>
<tr><td>JEMZ0016</td><td>INFO</td><td>Resource "{0}" is replaced</td><td>It informs that resource is replaced.</td></tr>
<tr><td>JEMZ0017</td><td>ERROR</td><td>Source file doesn't contain any resource or resources object but "{0}" </td><td>It occurs when inside of file with all resources dfinitions doesn't contain all resources defintion.<br>Check the content of file.</td></tr>
<tr><td>JEMZ0018</td><td>INFO</td><td>User "{0}" added to role "{1}"</td><td>It informs that user is added to a role.</td></tr>
<tr><td>JEMZ0019</td><td>INFO</td><td>Role "{0}" is created</td><td>It informs that new role is created.</td></tr>
<tr><td>JEMZ0020</td><td>INFO</td><td>User "{0}" deleted from role "{1}"</td><td>It informs that user is deleted from a role.</td></tr>
<tr><td>JEMZ0021</td><td>ERROR</td><td>Manage <b>permission is not allowed</b></td><td>It occurs when you try to add or remove '<b>' permission to anyone. This is not possible because ONLY administrators can have this permission.</b></td></tr>
<tr><td>JEMZ0022</td><td>INFO</td><td>Permission "{0}" granted to role "{1}"</td><td>It informs that a new permission is assinged to a role.</td></tr>
<tr><td>JEMZ0023</td><td>INFO</td><td>Role "{0}" is removed</td><td>It informs that role is removed.</td></tr>
<tr><td>JEMZ0024</td><td>INFO</td><td>Permission "{0}" revoked from role "{1}"</td><td>It informs that a permission is revoked from a role.</td></tr>
<tr><td>JEMZ0025</td><td>INFO</td><td>Parsing command "{0}" </td><td>It informs that is parsing the indicated command line.</td></tr>
<tr><td>JEMZ0026</td><td>ERROR</td><td>"{0}" command is unknown: "{1}" </td><td>It occurs when syntax of command is unknown.<br>Check command in JCL and correct it.</td></tr>
<tr><td>JEMZ0027</td><td>ERROR</td><td>DATE and DAYS arguments are missing either</td><td>It occurs when both DATE and DAYS arguments are missing in stats collect task.<br>Check arguments in JCL and correct them.</td></tr>
<tr><td>JEMZ0028</td><td>ERROR</td><td>Class "{0}" is not an instance of "{1}", but "{2}"</td><td>It occurs when the class of transformer and loader is not of the right class.<br>Check transformer and loader implemented class.</td></tr>
<tr><td>JEMZ0029</td><td>INFO</td><td>Date is set to "{0}" and TransformAndLoader is set to "{1}" </td><td>It informs about the date what will use to load stats files and the transformer and loader class to use to compute the data.</td></tr>
<tr><td>JEMZ0030</td><td>WARNING</td><td>TransformAndLoader "{0}" throws an excpetion parsing record {1} : {2} </td><td>It occurs when the transformer and loader throws a exception during computing the sample at line indicated in MessageLevel.<br>Check if the sample is correct.</td></tr>
<tr><td>JEMZ0031</td><td>WARNING</td><td>The sample at record "{0}" is not XML well-formed : {1} </td><td>It occurs when the task is not able to read the sample at indicated record.<br>Check if the sample is XML well-formed.</td></tr>
<tr><td>JEMZ0032</td><td>WARNING</td><td>TransformAndLoader "{0}" skips file "{1}" </td><td>It occurs when the transformer and loader skips to compute the file.<br>Check if the transformer and loader has a correct business logic.</td></tr>
<tr><td>JEMZ0033</td><td>ERROR</td><td>Statistics folder "{0}" doesn't exist</td><td>It occurs when the folder used by JEM to save stats files doesn't exists.<br>Check in global file system the folder 'stats' or the log of JEM node if any exceptions occurred.</td></tr>
<tr><td>JEMZ0034</td><td>INFO</td><td>Collected and managed "{0}" files</td><td>It shows how many files have been managed by task.</td></tr>
<tr><td>JEMZ0035</td><td>ERROR</td><td>Property "{0}" hasn't got any 'hash' attribute</td><td>It occurs when a property is set as crypted but the hash, used to check it, is missing.<br>Check the resource property definition.</td></tr>
<tr><td>JEMZ0036</td><td>ERROR</td><td>Property "{0}" hasn't got any value</td><td>It occurs when a property is set but its value is null.<br>Check the resource property definition.</td></tr>
<tr><td>JEMZ0037</td><td>ERROR</td><td>Permission "{0}" is not defined</td><td>It occurs when you try to add/revoke a permission that doesn't exist.<br>Check command.</td></tr>
<tr><td>JEMZ0038</td><td>ERROR</td><td>Attribute  "license" is missing</td><td>It occurs when you did not put any license file. Please check the file name of license and put it in persistence path, adding licence attribute.</td></tr>
<tr><td>JEMZ0039</td><td>ERROR</td><td>License file  "{0}" does not exist</td><td>It occurs when you did not put a valid license file which does not exist. Please check the file name of license and put it in persistence path.</td></tr>
<tr><td>JEMZ0040</td><td>ERROR</td><td>Unable to create "{0}" generation druing rebuild by root phase</td><td>It occurs when it's unable to create the generation file (empty) during the rebuild of GDG. Please check the GDG path on GFS and its consistency.</td></tr>
<tr><td>JEMZ0041</td><td>INFO</td><td>Current GDG root content: {0}</td><td>It occurs after GDG clean up.</td></tr>
<tr><td>JEMZ0042</td><td>ERROR</td><td>Class "{0}" is not an instance of "{1}", but "{2}"</td><td>It occurs when the class of job output archive is not of the right class.<br>Check job output archive implemented class.</td></tr>
<tr><td>JEMZ0043</td><td>INFO</td><td>Job Output Archive is set to "{0}" </td><td>It informs about job output archive class to use to compute the job data.</td></tr>
<tr><td>JEMZ0044</td><td>ERROR</td><td>Unable to remove job "{0}" from output queue</td><td>It occurs when the job output archive task wasn't able to remove the job from queue.<br>Check node log and contact JEM administrators.</td></tr>
<tr><td>JEMZ0045</td><td>WARNING</td><td>Job "{0}" is not removed by JobOutputArchive decision</td><td>It occurs when the job output archive plugin return 'false' because it decided to maintain the job.</td></tr>
<tr><td>JEMZ0046</td><td>ERROR</td><td>JobOutputArchive invocation error with job "{0}" </td><td>It occurs when the job output archive plugin return an exception.<br>Please check the job output archive plugin.</td></tr>
<tr><td>JEMZ0047</td><td>INFO</td><td>Job "{0}" has been archived</td><td>It informs about job has been correctly archived.</td></tr>
<tr><td>JEMZ0048</td><td>INFO</td><td>{0} jobs has been archived on {1}</td><td>It informs about how many jobs have been correctly archived on all candidated ones.</td></tr>
<tr><td>JEMZ0049</td><td>ERROR</td><td>Invalid parameter {0}: is not a valid generation</td><td>During a delete or rename of GDG command, an invalid generation is past. Please check jcl GDG command.</td></tr>
<tr><td>JEMZ0050</td><td>ERROR</td><td>Invalid parameter {0}: does not exist</td><td>During a delete or rename of GDG command, a generation which does not exist is past. Please check jcl GDG command.</td></tr>
<tr><td>JEMZ0051</td><td>INFO</td><td>File "{0}" is renamed in "{0}"</td><td>It occurs when a rename of GDG generation ends correctly.</td></tr>
<tr><td>JEMZ0052</td><td>ERROR</td><td>File "{0}" is not renamed</td><td>GDG command hasn't been able to rename a GDG generation. Please check jcl GDG command and file system.</td></tr>
<tr><td>JEMZ0053</td><td>INFO</td><td>{0} node(s) drained</td><td>It shows a number of nodes which has been drained after a command.</td></tr>
<tr><td>JEMZ0054</td><td>INFO</td><td>{0} node(s) started</td><td>It shows a number of nodes which has been started after a command.</td></tr>
<tr><td>JEMZ0055</td><td>INFO</td><td>Certificate with alias "{0}" is added</td><td>It informs that certificate with given alias is added.</td></tr>
<tr><td>JEMZ0056</td><td>INFO</td><td>Certificate with alias "{0}" is removed</td><td>It informs that certificate with given alias is removed.</td></tr>
<tr><td>JEMZ0057</td><td>WARNING</td><td>Statistics manager is disabled</td><td>It occurs when JEM has not activated the statistics storing on file system.<br>Check JEM environment configuration file.</td></tr></tbody></table>

<h2>GRS component messages (Enterprise Edition Only)</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMV0001</td><td>INFO</td><td>You can't override GrsRequestLock instance.</td><td>It occurs when programmatically you call <pre><code>setRequest</code></pre> method.</td></tr></tbody></table>

<h2>JPPF component messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMJ0001</td><td>ERROR</td><td>Runnable class name attribute is null and is not allowed</td><td>It occurs when runnable class name attribute is missing.<br>Please check JCL definition.</td></tr>
<tr><td>JEMJ0002</td><td>ERROR</td><td>Runnable class {0} must be {1} or {2} instance</td><td>It occurs when runnable class is neither a Runnable nor a JPPFTask.<br>Please check JCL definition and runnable class implementation.</td></tr>
<tr><td>JEMJ0003</td><td>INFO</td><td>Job {0} is submitted on JPPF grid</td><td>Informs that the job has been submitted on JPPF grid.</td></tr>
<tr><td>JEMJ0004</td><td>INFO</td><td>{0} is executed on node {1} </td><td>Informs that the task has been excuted on JPPF grid.</td></tr>
<tr><td>JEMJ0005</td><td>ERROR</td><td>{0} ended with exception: {1}</td><td>It occurs when runnable is ended with some errors.<br>Please check output to find the error.</td></tr>
<tr><td>JEMJ0006</td><td>INFO</td><td>{0} ended providing the following result: {1}</td><td>Informs that task is ended and shows the result provided from task.</td></tr>
<tr><td>JEMJ0007</td><td>INFO</td><td>{0} ended without any result</td><td>Informs that task is ended, without any result.</td></tr>
<tr><td>JEMJ0008</td><td>ERROR</td><td>Host or port definition is missing: {0}</td><td>It occurs when you defined port vwithout host or viceversa.<br>Please check JCL and add the missing attribute.</td></tr>
<tr><td>JEMJ0009</td><td>ERROR</td><td>String reference addr {0} is missing</td><td>It occurs when JEM is trying to create a JPPF resource but there is any property.<br>Please check JPPF resource definition.</td></tr>
<tr><td>JEMJ0010</td><td>ERROR</td><td>Resource "{0}" is a "{1}" instance instead of "{2}"</td><td>It occurs when JNDI factory for JPPF create an object of a wrong type.<br>Please check JPPF resource definition.</td></tr>
<tr><td>JEMJ0011</td><td>ERROR</td><td>Bean with JPPF configuration is missing</td><td>It occurs when SpringBatch bean to configure JPPF is missing.<br>Please check SpringBtach JCL.</td></tr>
<tr><td>JEMJ0012</td><td>ERROR</td><td>{0} ended without any result</td><td>It occurs before merging when result is null.<br> Please check with JEM administrator.</td></tr>
<tr><td>JEMJ0013</td><td>ERROR</td><td>Delimiter is defined but chunkableDataDescription is missing</td><td>It occurs when you defined the delimiter to read chunks but no input datadescription is passed.<br> Please check your JCL JPPF task.</td></tr>
<tr><td>JEMJ0014</td><td>ERROR</td><td>DataDescription "{0}" is in disposition SHR and is not allowed</td><td>It occurs when you defined the mergedDataDescription parameter but is defined in SHR. It couldn't be due to you must write the file.<br> Please check your JCL JPPF task.</td></tr>
<tr><td>JEMJ0015</td><td>ERROR</td><td>DataDescription "{0}"  is not in disposition SHR and is not allowed</td><td>It occurs when you defined the chunkableDataDescription parameter but is not defined in SHR. It couldn't be due to you must read the file.<br> Please check your JCL JPPF task.</td></tr>
<tr><td>JEMJ0016</td><td>ERROR</td><td>DataDescription "{0}"  is multidataset but only singledataset is allowed</td><td>It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is more than a dataset. It couldn't be due to you must read a single file.<br> Please check your JCL JPPF task.</td></tr>
<tr><td>JEMJ0017</td><td>ERROR</td><td>DataDescription "{0}"  is a datasource link and is not allowed</td><td>It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is linked to a datasource. It couldn't be due to you must read a single file.<br> Please check your JCL JPPF task.</td></tr>
<tr><td>JEMJ0018</td><td>ERROR</td><td>DataDescription "{0}"  is inline and is not allowed</td><td>It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is a inline dataset. It couldn't be due to you must read a single file.<br> Please check your JCL JPPF task.</td></tr>
<tr><td>JEMJ0019</td><td>ERROR</td><td>DataDescription "{0}"  is missing</td><td>It occurs when you defined the chunkableDataDescription parameter but datadescritpiton is not defined.<br> Please check your JCL JPPF task.</td></tr>
<tr><td>JEMJ0020</td><td>INFO</td><td>Delimiter "{0}" used for chunking</td><td>It informs about the delimiter used to creates the chunks.</td></tr>
<tr><td>JEMJ0021</td><td>INFO</td><td>Chunks {0} </td><td>It informs about the list of chunks.</td></tr>
<tr><td>JEMJ0022</td><td>INFO</td><td>Temporary file "{0}" used for task {1} for merging </td><td>It informs about the temporary file created and passed to task, necessary for emrging after computing.</td></tr>
<tr><td>JEMJ0023</td><td>INFO</td><td>{0} tasks has been created to be executed in grid</td><td>It informs about how many tasks has been created.</td></tr>
<tr><td>JEMJ0024</td><td>INFO</td><td>Merge phase is starting</td><td>It informs that merging is starting.</td></tr>
<tr><td>JEMJ0025</td><td>INFO</td><td>{0} has been merged, {1} bytes written</td><td>It informs that merging is starting.</td></tr>
<tr><td>JEMJ0026</td><td>INFO</td><td>Merge phase is ended</td><td>It informs that merging is ended.</td></tr>
<tr><td>JEMJ0027</td><td>ERROR</td><td>Both delimiter and delimiterString attribute are defined and is not allowed</td><td>It occurs when both 'delimiter' and 'delimiterString' are defined. Please check JCL.</td></tr>
<tr><td>JEMJ0028</td><td>ERROR</td><td>Unable to submit JPFF job</td><td>It occurs when JPPF client is not able to submit the job.<br> Please check generated exception.</td></tr>
<tr><td>JEMJ0029</td><td>ERROR</td><td>Merge phase is ended with exception: {0}</td><td>It occurs when it is not able to merge the results of all tasks.<br> Please check generated exception.</td></tr>
<tr><td>JEMJ0030</td><td>ERROR</td><td>Unable to create the JPPF job</td><td>It occurs when it is not able to create JPPF job, accessing to JNDI or JPPF internal exception.<br> Please check generated exception.</td></tr>
<tr><td>JEMJ0031</td><td>ERROR</td><td>Unable to create JPPF job, accessing to chunks utility</td><td>It occurs when it is not able to chunk the files.<br> Please check generated exception.</td></tr>
<tr><td>JEMJ0032</td><td>ERROR</td><td>Unable to consume necessary information by JNDI context</td><td>It occurs when it is not able to create JPPF job, accessing to JNDI or JPPF internal exception.<br> Please check generated exception.</td></tr>
<tr><td>JEMJ0033</td><td>ERROR</td><td>Unable to get files stream</td><td>It occurs when it is not able to create input or output stream for files.<br> Please check generated exception.</td></tr></tbody></table>

<h2>Resource component messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMR0001</td><td>ERROR</td><td>The resource template location is missing.</td><td>It occurs if the resource template location is missing or value is null inside of XmlConfigurationResourceDefinition.<br>In particular it means that the annotation @ResourceTemplate has'nt been used inside the resource definition class.<br>An exception is thrown.<br>Check the resource definition class.</td></tr>
<tr><td>JEMR0002</td><td>ERROR</td><td>Configuration resource template location "{0}" does not exist.</td><td>It occurs if the resource template location for the resource User interface (specified in the log) does not exist.<br>An exception is thrown.<br>Check the resource definition class.</td></tr>
<tr><td>JEMR0003</td><td>ERROR</td><td>Error loading ResourceTemplate.</td><td>It occurs if there is a problem loading the resource template for the resources User interface.<br>No exception is thrown, but this error is logged.<br>Check if the resource template location and correct it. Automatically it will be reloaded, so no node restart is needed.</td></tr>
<tr><td>JEMR0004</td><td>ERROR</td><td>Type of resource is null</td><td>It occurs if the type of resource is missing.<br>Please check your resource definition class, adding @ResourceMetaData annotation.</td></tr>
<tr><td>JEMR0005</td><td>ERROR</td><td>Error reading resource template "{0}".</td><td>It occurs if there is a problem reading the resource template for the resources User interface.<br>An exception is thrown.<br>Check if the resource template is an XML well formed and correct it.</td></tr>
<tr><td>JEMR0007</td><td>ERROR</td><td>Error building: {0}. {1} is null. It is mandatory.</td><td>It occurs when building the descriptor {0} the following thing is null.<br>An exception is thrown.<br>Check the log and the resource template. In the log the cause is written, so it is possible to correct the error.</td></tr>
<tr><td>JEMR0008</td><td>ERROR</td><td>Type of field not found: {0}.</td><td>It occurs when building a field descriptor the type of the field template is unknown.<br>An exception is thrown.</td></tr>
<tr><td>JEMR0009</td><td>ERROR</td><td>List field must have at least one value!</td><td>It occurs when building a list field descriptor the list field template has no values.<br>An exception is thrown.<br>Check the resource template xml and add at least one value.</td></tr>
<tr><td>JEMR0010</td><td>ERROR</td><td>In a SingleSelectableListFieldTemplate the default value "{0}" must be contained inside the list of values.</td><td>It occurs when building a SingleSelectableListFieldTemplateDescriptor the default value is not contained inside the list of values.<br>An exception is thrown.<br>Check the resource template xml and change the default value or add it in the list of values.</td></tr>
<tr><td>JEMR0011</td><td>ERROR</td><td>Configured resource definition "{0}" is not an instance of ResourceDefinition</td><td>Display the class name which wasn't able to be loaded.<br> Check the class name and classpath of JEM node because is not a ResourceDefinition.</td></tr>
<tr><td>JEMR0012</td><td>ERROR</td><td>Impossible to add Configured resource definition: "{0}" is null.</td><td>It occurs adding a Configured resource definition because the value is null. <br>Check the JEM node configuration and the classes added.</td></tr>
<tr><td>JEMR0013</td><td>ERROR</td><td>Impossible to get Configured resource definition: "{0}" is null.</td><td>It occurs getting a Configured resource definition because the value is null.</td></tr>
<tr><td>JEMR0014</td><td>ERROR</td><td>Resource type "{0}" not found inside the Configured resource definitions.</td><td>It occurs getting a Configured resource definition because the resource type is not configured.<br>Check the JEM node configuration and the classes added.</td></tr>
<tr><td>JEMR0015</td><td>ERROR</td><td>Unable to load class "{0}"</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of JEM node.</td></tr>
<tr><td>JEMR0016</td><td>INFO</td><td>ResourceDefinition "{0}" of type "{1}" loaded</td><td>Display the ResourceDefinition loaded.</td></tr>
<tr><td>JEMR0017</td><td>ERROR</td><td>No resource template is configured for Resource"{0}". Add template in configuration.</td><td>It occurs getting the ResourceDescriptor associated to a resource when no resource template xml is configured. Add template file in configuration</td></tr>
<tr><td>JEMR0018</td><td>ERROR</td><td>Impossible to find Configured resource definition: "{0}" is null.</td><td>It occurs finding a Configured resource definition because the value is null.</td></tr>
<tr><td>JEMR0019</td><td>WARNING</td><td>Removed resource "{0}" of type "{1}": type no longer exists!</td><td>It occurs when the sturtup phase of jem is found a resource of type no longer existing: it is removed.</td></tr>
<tr><td>JEMR0020</td><td>INFO</td><td>Loaded ResourceDescriptor from "{0}".</td><td>It occurs when a resource template has been loaded.</td></tr>
<tr><td>JEMR0021</td><td>INFO</td><td>Loading ResourceDescriptor for resource type "{0}" from "{1}".</td><td>It occurs when the ResourceDescriptor is loaded from a source.</td></tr>
<tr><td>JEMR0022</td><td>ERROR</td><td>List Field must be the only one field in a section!</td><td>It occurs when someone defines in the template xml file a section containing a List Field and other fields. List Field must be the only one field in a section.</td></tr>
<tr><td>JEMR0023</td><td>ERROR</td><td>Found duplicate resource with type "{0}". Check the configuration.</td><td>It occurs when you try to load more than one resource with the same type</td></tr>
<tr><td>JEMR0024</td><td>WARNING</td><td>Changing a resource definition type from "{0}" to "{1}", it was not possible to clean the resources of the old type!</td><td>It occurs when changing the type of a resource definition it was not possible to remove the resource of the old type</td></tr>
<tr><td>JEMR0025</td><td>INFO</td><td>Changed the resource definition type from "{0}" to "{1}".</td><td>It occurs when changing the type of a resource definition.</td></tr>
<tr><td>JEMR0026</td><td>INFO</td><td>Deleted all resources of type: "{0}".</td><td>It occurs when a resource type is deleted: all corresponding resources must be removed.</td></tr>
<tr><td>JEMR0027</td><td>WARNING</td><td>Mode "{0}" is not valid. A classpath mode is used</td><td>It occurs when a resource template is defined to be loaded from a wrong source. The valid sources are classpath, filesystem and url.<br>Check the resource definition class.</td></tr>
<tr><td>JEMR0028</td><td>ERROR</td><td>Unable to get registry from {0}:{1}</td><td>It occurs creating a RMI object accessing to the registry. Please check the inner exception.</td></tr></tbody></table>

<h2>Notification engine messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMN0001</td><td>ERROR</td><td>Wrong email address "{0}".</td><td>Email address defined in JCL for notification is not well-formed</td></tr>
<tr><td>JEMN0002</td><td>ERROR</td><td>No email address found: all mail addresses are wrong.</td><td>It occurs if in the JCL all the email addresses (the recipients of the notification email of the end of the job) are not well formed. <br>An exception is thrown.<br> Check all the email addresses in the JCL and correct them.</td></tr>
<tr><td>JEMN0003</td><td>ERROR</td><td>No email address found as destination of the email.</td><td>It occurs if the email to send has no email address as destination recipients. <br>It is used inside the email Factory and inside the EmailNotifier. <br>An exception is thrown.<br>Now this log will not occur, because for now only the EmailEndJobListener extends EmailNotifier.<br>EmailEndJobListener immediately checks if in the JCL there is at least one email addresses, if there is none it only<br>logs there is no email address and does nothing.</td></tr>
<tr><td>JEMN0004</td><td>ERROR</td><td>Error creating email text with text template: [{0}].</td><td>It occurs if there is a problem substituting the values of the fields of the Job and of the NodeInfo inside the text of the notification email of the end of the job.<br>An exception is thrown.<br>Check the email template file. Check if the email text template is well formed. The variables inside the template are so done: ${variable name}, for example ${jem.job.startedTime}.</td></tr>
<tr><td>JEMN0005</td><td>ERROR</td><td>Error creating email subject with subject template: [{0}].</td><td><br>It occurs if there is a problem substituting the values of the fields of the Job and of the NodeInfo inside the subject of the notification email of the end of the job.<br>An exception is thrown.<br>Check the email template file. Check if the email subject template is well formed. The variables inside the template are so done: ${variable name}, for example ${jem.job.startedTime}.</td></tr>
<tr><td>JEMN0006</td><td>ERROR</td><td>Wrong email template file directory: "{0}".</td><td>It occurs if the email template file for the Job end notification is configured not properly inside EmailEndJobListener configuration.<br>In particular it means that the directory of the template file (specified in the log: {0}) does not exist or is the root directory, for example '/emailTempateFile.xml' or 'emailTempateFile.xml' or '/dir/emailTempateFile.xml' if 'dir' doesn't exist.<br>An exception is thrown.<br>Check the EmailEndJobListener configuration, in particular the property: 'jem.emailTemplateFile'. Correct it.</td></tr>
<tr><td>JEMN0007</td><td>WARNING</td><td>Configuration email template file "{0}" does not exist. Create new email template file "{0}" inside directory: "{1}".</td><td>It occurs if the email template file for the Job end notification (specified in the log: {0}) inside EmailEndJobListener configuration does not exist.<br>No exception is thrown, but this warning is logged.<br>Check the EmailEndJobListener configuration, in particular the property: 'jem.emailTemplateFile'. Write an existing email template file, and automatically it will be loaded, so no node restart is needed.</td></tr>
<tr><td>JEMN0008</td><td>ERROR</td><td>Error loading EmailTemplate.</td><td>It occurs if there is a problem loading the email template file for the Job end notification.<br>No exception is thrown, but this error is logged.<br>Check if the email template file is an XML well formed and correct it. Automatically it will be reloaded, so no node restart is needed.</td></tr>
<tr><td>JEMN0009</td><td>ERROR</td><td>Error starting automatic control for email template file changes. The template file is: "{0}".</td><td>It occurs if there is an error trying to start the automatic control for email template file changes.<br>It may occurs if the automatic control is already started, or if there is a problem initializing the directory Observer that checks directory changes. It is a system error.</td></tr>
<tr><td>JEMN0010</td><td>ERROR</td><td>Error reading email template file "{0}".</td><td>It occurs if there is a problem reading the email template file for the Job end notification (specified in the log: {0}).<br>An exception is thrown.<br>Check if the email template file is an XML well formed and correct it. Automatically it will be reloaded, so no node restart is needed.</td></tr>
<tr><td>JEMN0011</td><td>WARNING</td><td>The email template xml file "{0}" has been deleated, using previous EmailTemplate. Create new email template file "{0}" inside directory: {1}.</td><td><br>It occurs if someone delete the email template file for the Job end notification (specified in the log: {0}).<br>No exception is thrown, but this warning is logged.<br>Create a new email template xml file in the correct directory, and automatically it will be reloaded, so no node restart is needed.</td></tr>
<tr><td>JEMN0012</td><td>ERROR</td><td>{0} not configured. It must have a value.</td><td>It occurs when the following things (specified in the log: {0}) are not configured:<br>- the email template file for the Job end notification: property 'jem.emailTemplateFile' inside EmailEndJobListener configuration<br>- the from user address of the email of the Job end notification: the tag 'from-user-email-address' inside the email template file<br>- the Email Server: property 'jem.emailServer' inside EmailEndJobListener configuration<br>In case of 'email template file' missing no exception is thrown, but this error is logged. In the other cases<br>an exception is thrown.<br>To correct the problem, respectively:<br>- add or fill the property 'jem.emailTemplateFile' inside EmailEndJobListener configuration and restart the node<br>- add or fill the the tag 'from-user-email-address' inside the email template file no node restart is needed<br>- add or fill the property 'jem.emailServer' inside EmailEndJobListener configuration and restart the node</td></tr>
<tr><td>JEMN0013</td><td>ERROR</td><td>{0} is null.</td><td>It occurs when the following thing (specified in the log: {0}) is null:<br>- the email to send: some problem occurred before the process of email sending, it depends on other errors.<br>An exception is thrown.<br>Check the log and the configuration. In the log the cause is written, so it is possible to correct the error.</td></tr>
<tr><td>JEMN0014</td><td>WARNING</td><td>The email has no {0}.</td><td>It occurs when the following things (specified in the log: {0}) are not configured:<br>- the subject of the email of the Job end notification: the tag 'subject' inside the email template file<br>- the text of the email of the Job end notification: the tag 'text' inside the email template file<br>No exception is thrown, but this warning is logged.<br>To correct the problem, respectively:<br>- add or fill the the tag 'subject' inside the email template file<br>- add or fill the the tag 'text' inside the email template file</td></tr>
<tr><td>JEMN0015</td><td>INFO</td><td>Email {0} <br>sent properly.</td><td>This log informs you that the email of the Job end notification was successfully sent.<br>It writes in the log all the properties of the email sent.<br>No exception is thrown, but this information is logged.</td></tr>
<tr><td>JEMN0016</td><td>ERROR</td><td>Problems sending email: {0} <br>.</td><td>It occurs when there is a problem sending the email of the Job end notification, with the cause of the error specified in the log: {0}.<br>For example it may occurs if the email server is down or wrong, or if SMTP port is not configured properly or if the configuration is not correct:<br>email server need SSL or TLS protocol, but they are not configured or there is no user configured(properties 'jem.isSSLProtocol', 'jem.isTLSProtocol', 'jem.authorization.userid' and 'jem.authorization.password' inside EmailEndJobListener configuration)<br>An exception is thrown.<br>The cause of the error specified in the log may suggest how to solve the problem.<br>If it is a configuration problem check the EmailEndJobListener configuration properties:<br>- jem.emailServer<br>- jem.smtpPort<br>- jem.isSSLProtocol<br>- jem.isTLSProtocol<br>- jem.authorization.userid<br>- jem.authorization.password</td></tr>
<tr><td>JEMN0017</td><td>INFO</td><td>{0}</td><td>This logs is used to write all the properties of the EmailNotifier:<br>- Email Server<br>- SMTP Port<br>- Is SSL<br>- Is TLS<br>- Bounce Address<br>No exception is thrown, but this information is logged.<br>It is general because it may be used for different purposes.</td></tr>
<tr><td>JEMN0018</td><td>WARNING</td><td>The Jcl of the Job has no notification email addresses</td><td>It occurs if in the JCL there is no email address as destination of the Job end notification.<br>No exception is thrown, but this warning is logged.<br>Add at least one email address in the JCL if job end notification is needed.</td></tr></tbody></table>

<h2>IO messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMI0001</td><td>ERROR</td><td>Negative initial size: {0}.</td><td>  </td></tr>
<tr><td>JEMI0002</td><td>ERROR</td><td>Invalid parameters for write: start offset = {0}, number of bytes to write={1}, data length = {2}.</td><td>  </td></tr>
<tr><td>JEMI0003</td><td>ERROR</td><td>Encoding must not be null.</td><td>  </td></tr>
<tr><td>JEMI0004</td><td>ERROR</td><td>Stream Closed.</td><td>  </td></tr></tbody></table>

<h2>Utility component messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMB0001</td><td>ERROR</td><td>Registry Container is not instantiated.</td><td>  </td></tr>
<tr><td>JEMB0002</td><td>ERROR</td><td>Instance CLIENT is null! Call 'createInstance' method before to get an instance.</td><td>  </td></tr>
<tr><td>JEMB0003</td><td>ERROR</td><td>RMI {0} error: {1}</td><td>  </td></tr>
<tr><td>JEMB0004</td><td>ERROR</td><td>Error building MapVariableDereferencer for: [{0}].</td><td>It occurs if there are problems building the MapVariableDereferencer with the properties of the Job end of the NodeInfo. It is a system error.<br>An exception is thrown.<br>Check in the log if other errors are displayed, they could be the real cause.</td></tr>
<tr><td>JEMB0005</td><td>INFO</td><td>Added variabile: key [{0}] - value [{1}].</td><td>It occurs building the MapVariableDereferencer with the properties of the Job end of the NodeInfo.<br>In particular it is displayed when a new variable name (a Job or NodeInfo property name, specified in the log: {0}) and value(the respective Job or NodeInfo property value, specified in the log: {1}) is added in the MapVariableDereferencer.<br>No exception is thrown, but this information is logged.</td></tr>
<tr><td>JEMB0006</td><td>INFO</td><td>Unable to unbind {0} object</td><td>  </td></tr>
<tr><td>JEMB0007</td><td>ERROR</td><td>Access to RMI listener from other machine is not allowed: {0}</td><td>It occurs when someone is trying to access to RMI listener.<br>RMI listener can be used ONLY by job in execution on the same machine.</td></tr>
<tr><td>JEMB0008</td><td>ERROR</td><td>Unable to activate SSL protocol for REST client</td><td>It occurs when the client receives an execption during the SSL initialization.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMB0009</td><td>ERROR</td><td>No URLS have been loaded! </td><td>It occurs when the URLs list necessary for custom classloader is empty.<br>Please hve a look to JEM configuration.</td></tr></tbody></table>

<h2>Submit jobs messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMW0001</td><td>ERROR</td><td>Unable to get the members of JEM cluter</td><td>  </td></tr>
<tr><td>JEMW0002</td><td>ERROR</td><td>Unable to get the name of JEM cluter</td><td>  </td></tr>
<tr><td>JEMW0003</td><td>ERROR</td><td>Unable to submit into JEM</td><td>  </td></tr>
<tr><td>JEMW0004</td><td>ERROR</td><td>Unable to get job from output queue</td><td>  </td></tr>
<tr><td>JEMW0005</td><td>ERROR</td><td>Unable to create a Hazelcast client</td><td>  </td></tr>
<tr><td>JEMW0006</td><td>ERROR</td><td>Unable to read JCL because URL {0} is malformed</td><td>  </td></tr>
<tr><td>JEMW0007</td><td>ERROR</td><td>Unable to create a JOB from JCL {0}</td><td>  </td></tr>
<tr><td>JEMW0008</td><td>ERROR</td><td>Unable to get the necessary password by console</td><td>  </td></tr>
<tr><td>JEMW0009</td><td>ERROR</td><td>Unable to get output of job {0}</td><td>  </td></tr>
<tr><td>JEMW0010</td><td>INFO</td><td>Memory used by submit: {0}</td><td>Display the amout of memory used by submit</td></tr>
<tr><td>JEMW0011</td><td>INFO</td><td>Duration: {0}</td><td>Display the amout of milliseconds to submit the job and to end.</td></tr>
<tr><td>JEMW0012</td><td>ERROR</td><td>Argument {0} is unknown</td><td>It occurs when submitting a job with NodeJS, there is an unplanned argument. <br> PLease check the command line used to submit the job.</td></tr>
<tr><td>JEMW0013</td><td>INFO</td><td>Connecting to JEM node {0}:{1}</td><td>It occurs when submitting a job with NodeJS, it shows which JEM nod eis used to submit.</td></tr></tbody></table>

<h2>JBPM messages</h2>
<table><thead><th> <b>Message ID</b> </th><th> <b>Level</b> </th><th> <b>Description</b> </th><th> <b>Explanation</b> </th></thead><tbody>
<tr><td>JEMM0001</td><td>ERROR</td><td>Mandatory variable "{0}" is missing</td><td>It occurs when the JEM work item doesn't have all necessary parameter.<br>Check JBPM JCL.</td></tr>
<tr><td>JEMM0002</td><td>ERROR</td><td>Current Task with ID "{0}" not found</td><td>It occurs when the JEM work item is not able to get the task related to itself.<br> Please check JBPM JCL.</td></tr>
<tr><td>JEMM0003</td><td>ERROR</td><td>Unable to create a data description implementation</td><td>It occurs when a data description implementation method throw an exception.<br> Please check JCL data description definition.</td></tr>
<tr><td>JEMM0004</td><td>ERROR</td><td>WorkiItem class "{0}" is not an instance of JemWorkItem</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job because is not a JemWorkItem.</td></tr>
<tr><td>JEMM0005</td><td>ERROR</td><td>Data description doesn't have 'name' attribute</td><td>It occurs when a data description in JCL does't have <pre><code>name</code></pre> attribute.<br>Check data description definition.</td></tr>
<tr><td>JEMM0006</td><td>ERROR</td><td>Unable to load work item class "{0}"</td><td>Display the class name which wasn't able to be loaded.<br>Check the class name and classpath of job</td></tr>
<tr><td>JEMM0007</td><td>ERROR</td><td>Output path is null</td><td>It occurs when the system property <pre><code>jem.output</code></pre> is null.<br>Check node log because some exception should be occurred.</td></tr>
<tr><td>JEMM0008</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : Disposition wrong with a multi: only SHR is allowed</td><td>It occurs when you try to access to data description with many datasets without using SHR disposition.<br>Check data description definition.</td></tr>
<tr><td>JEMM0009</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a reference: only SHR is allowed</td><td>It occurs when you try to access to data description reference without using SHR disposition which is mandatory.<br>Check data description definition.</td></tr>
<tr><td>JEMM0010</td><td>ERROR</td><td>Data description "{0}", "{1}" : Dataset doesn't exist</td><td>It occurs when you try to access to a dataset which doesn't exist.<br>Check data description definition or file system.</td></tr>
<tr><td>JEMM0011</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : File not found</td><td>It occurs when you try to access to file which is not found.<br>Check data description definition or file system.</td></tr>
<tr><td>JEMM0012</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Dataset is not a reference</td><td>It occurs when you try to access to a reference but dataset is not a reference.<br>Check data description definition.</td></tr>
<tr><td>JEMM0013</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Disposition wrong with a temporary file: only NEW is allowed</td><td>It occurs when you try to access to temporary dataset without using NEW disposition which is mandatory.<br>Check data description definition.</td></tr>
<tr><td>JEMM0014</td><td>ERROR</td><td>Data description "{0}", disposition "{1}" : Dataset doesn't have 'name' attribute</td><td>It occurs when you try to define a data set without <pre><code>name</code></pre> attribute.<br>Check data description definition.</td></tr>
<tr><td>JEMM0015</td><td>ERROR</td><td>Data description "{0}", disposition "{1}", "{2}" : Dataset already exists</td><td>It occurs when you try to access to dataset using NEW disposition but the data set already exists.<br>Check data description definition and file system.</td></tr>
<tr><td>JEMM0016</td><td>ERROR</td><td>Data description name "{0}" is not a OutputStream instance but "{1}"</td><td>It occurs when data description is not a output stream, as expect<br>Check JCL definition.</td></tr>
<tr><td>JEMM0017</td><td>ERROR</td><td>Data description name "{0}" is not a InputStream instance but "{1}"</td><td>It occurs when data description is not a input stream, as expect<br>Check JCL definition.</td></tr>
<tr><td>JEMM0018</td><td>INFO</td><td>Task name:"{0}", id:"{1}"  started</td><td>It occurs when a task of JBPM flow has started.</td></tr>
<tr><td>JEMM0019</td><td>INFO</td><td>Task name:"{0}", id:"{1}"  ended</td><td>It occurs when a task of JBPM flow has ended.</td></tr>
<tr><td>JEMM0020</td><td>ERROR</td><td>Data source value is empty</td><td>It occurs when you try to define a data set using data source attribute which is empty even if defined.<br>Check data description definition.</td></tr>
<tr><td>JEMM0021</td><td>ERROR</td><td>Data source name attribute is empty</td><td>It occurs when you try to define a data source but the name attribute is empty even if defined.<br>Check data source definition.</td></tr>
<tr><td>JEMM0022</td><td>ERROR</td><td>Data source resource attribute is empty</td><td>It occurs when you try to define a data source but the resource attribute is empty even if defined.<br>Check data source definition.</td></tr>
<tr><td>JEMM0023</td><td>ERROR</td><td>Lock name attribute is empty</td><td>It occurs when you try to define a lock but the name attribute is empty even if defined.<br>Check lock definition.</td></tr>
<tr><td>JEMM0024</td><td>INFO</td><td>Process "{0}" started</td><td>It occurs when a process of JBPM flow has started.</td></tr>
<tr><td>JEMM0025</td><td>INFO</td><td>Process "{0}" ended</td><td>It occurs when a process of JBPM flow has ended.</td></tr>
<tr><td>JEMM0026</td><td>ERROR</td><td>List of current tasks is null</td><td>It occurs when the engine is not able to extract all tasks necessary to be tracked.<br> Please contact your JEM administrator .</td></tr>
<tr><td>JEMM0027</td><td>ERROR</td><td>Data source is not well defined: 'resource' is null</td><td>It occurs when data source element doesn't contain <pre><code>resource</code></pre>.<br>Check JCL data source definition.</td></tr>
<tr><td>JEMM0028</td><td>ERROR</td><td>Access to "{0}" is not allowed</td><td>It occurs when you try to access to a resource but you're not authorized.<br>Check permissions on resources that job user has got.</td></tr>
<tr><td>JEMM0029</td><td>ERROR</td><td>An exception ["{0}"] happened in process instance ["{1}"] of process ["{2}"] in node [id: "{3}", name: "{4}"]</td><td>It occurs when JBPM work flow went in error and the launcher manages the exception.<br>Check the exception occurred.</td></tr>
<tr><td>JEMM0030</td><td>ERROR</td><td>Resorce "{0}" with type "{1}" is not supported</td><td>It occurs when you try to use a resource which has go a type not supported.<br>Check with JEM administrator which types of resources are available.</td></tr>
<tr><td>JEMM0031</td><td>ERROR</td><td>Job name is null</td><td>It occurs when the job name is missing.<br>Check JCL and fill name attribute project element or use <pre><code>jem.job.name</code></pre> property.</td></tr>
<tr><td>JEMM0032</td><td>ERROR</td><td>Property "{0}" must be job, step or jem.job.environment, instead of "{1}"</td><td>It occurs when the <pre><code>jem.job.lockingScope</code></pre> property is wrong.<br>Check JCL using the right locking scope.</td></tr>
<tr><td>JEMM0033</td><td>INFO</td><td>Job is using "{0}" locking scope.</td><td>It informs what kind of locking scope the job is using.</td></tr>
<tr><td>JEMM0034</td><td>INFO</td><td>Data description instance: "{0}"</td><td>It informs what data description is currently used.</td></tr>
<tr><td>JEMM0035</td><td>INFO</td><td>Data source instance: "{0}"</td><td>It informs what data source is currently used.</td></tr>
<tr><td>JEMM0036</td><td>ERROR</td><td>Unable to complete storing GDG : {0}</td><td>It occurs when an exception is thrown during the commit phase on GDG.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMM0037</td><td>ERROR</td><td>Unable to unbind resources from JNDI: {0}</td><td>It occurs when an exception is thrown during the unbind phase of JNDI resources.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMM0038</td><td>ERROR</td><td>RMI object {0} is not binded</td><td>It occurs when it tries to get object by RMI but is not binded.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMM0039</td><td>ERROR</td><td>Security Manager already instantiated.</td><td>It occurs when it tries to get a new batch security manager but is already instantiated.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMM0040</td><td>ERROR</td><td>Error while starting job {0}</td><td>It occurs when for any exception, JBPM is stopped during the initialization phase.<br>Check with JEM adnimistrator.</td></tr>
<tr><td>JEMM0041</td><td>ERROR</td><td>Dataset name attribute is empty</td><td>It occurs when you try to define a dataset but the name attribute is empty even if defined.<br>Check lock definition.</td></tr>
<tr><td>JEMM0042</td><td>INFO</td><td>Sort is using the following comparator class: {0}</td><td>It occurs when you are using SORT utility. It show which comparator class is used.</td></tr>
<tr><td>JEMM0043</td><td>INFO</td><td>Sort is using default comparator class</td><td>It occurs when you are using SORT utility without any comparator. It uses the default comparator.</td></tr>
<tr><td>JEMM0044</td><td>WARNING</td><td>Unable to load sort statements from COMMAND data description: {0}</td><td>It occurs when you are using SORT utility but you don't put any command. It uses the default comparator.</td></tr>
<tr><td>JEMM0045</td><td>INFO</td><td>Sort statements from COMMAND data description: {0}</td><td>It occurs when you are using SORT utility. It shows the commands to use to sort.</td></tr>
<tr><td>JEMM0046</td><td>WARNING</td><td>Syntax error parsing sort statement "{0}": {1}</td><td>It occurs when you are using SORT utility and commands contain some mistakes.<br> Please check the syntax of your command.</td></tr>
<tr><td>JEMM0047</td><td>ERROR</td><td>JCL Validation error, look:"{0}"</td><td>It occurs when JCL validation fails. <br>Check JCL definition.</td></tr>
<tr><td>JEMM0048</td><td>ERROR</td><td>Not possible to know if the work-item "{0}" is completed</td><td>It occurs when a task ended abnormally wothout any excpetion.<br>The launcher will complete the internal actions.</td></tr>
<tr><td>JEMM0049</td><td>ERROR</td><td>Invalid arguments are passed to launcher</td><td>It occurs when JBPM laucnher has been scheduled.<br>Please contact your JEM administrator.</td></tr>
<tr><td>JEMM0050</td><td>ERROR</td><td>Disposition is missing for data description "{0}"</td><td>It occurs when the dispostion of data description is missing.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMM0051</td><td>ERROR</td><td>SYSOUT has been specified with a dataset for data description "{0}". Not allowed</td><td>It occurs when you put both SYSOUT and a DSN parameters for a data description.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMM0052</td><td>ERROR</td><td>More than 1 dataset has been specified with DATASOURCE key word for data description "{0}". Not allowed</td><td>It occurs when you put both DATASOURE and more than 1 dataset for a data description.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMM0053</td><td>ERROR</td><td>Dataset name and content are null for data description "{0}"</td><td>It occurs when you put nothing for a data description.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMM0054</td><td>ERROR</td><td>PROPERTIES syntax error for data source "{0}"</td><td>It occurs when you put a wrong syntax for properteis for a data source.<br>Please have a look to JCL.</td></tr>
<tr><td>JEMM0055</td><td>ERROR</td><td>---------------ATTENTION----------------<br>{0}</td><td>It occurs when JEM is not able to finalize the operations after work item execution.<br> Please see the exception.</td></tr>
<tr><td>JEMM0056</td><td>ERROR</td><td>Invalid class name: {0} </td><td>It occurs when the class name passed to work item is not valid (contains blanks).<br> Please have a look to JCL.</td></tr>
<tr><td>JEMM0057</td><td>INFO</td><td>Task "{0}" is ended with return code {1}</td><td>It occurs when a task ended and shows the return code.</td></tr>
<tr><td>JEMM0058</td><td>WARNING</td><td>Unable to parse sort statements from COMMAND data description.</td><td>It occurs when you are using SORT utility but you had got an error parsng or reading statement. It uses the default comparator.</td></tr>
<tr><td>JEMM0059</td><td>ERROR</td><td>Unable to create internal lock manager.</td><td>It occurs when you are not able to create a locker which should lock resourcess.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMM0060</td><td>ERROR</td><td>Unable to get lock for resources.</td><td>It occurs when you are not able to get lock for requested resources.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMM0061</td><td>ERROR</td><td>Unable to unlock resources.</td><td>It occurs when you are not able to unlock resources.<br>Please contact your JEM administrators.</td></tr>
<tr><td>JEMM0062</td><td>INFO</td><td>"{0}" bytes have been written</td><td>It occurs when the copy task is ended, showing how many bytes have been written.</td></tr>
<tr><td>JEMM0063</td><td>ERROR</td><td>Unable to get process</td><td>It occurs when you can't get the process.<br>Please contact your JEM administrators.</td></tr>