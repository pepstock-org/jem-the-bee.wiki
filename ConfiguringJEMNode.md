
# Configuration #

The config folder contains all configuration files necessary to start JEM.

The files are the following:

  * _jem-node.xml_ is JEM configuration file
  * _customResourcesConfiguration.xml_ is JEM configuration file for the definition of custom resources.

See the details for configuration files.


## JEM node ##

JEM node configuration file is an XML file which contains the following information:

  * Execution Environment
  * Directories' struture (see previous section about file-systems)

all other information about the node will be present inside the [jem-env.xml](../wiki/ConfiguringJEMCluster#jem-env.xml) file, this beacause they are considered common configuration for all nodes of the cluster.

Here is a configuration file sample:

```
<configuration>
 
    <execution-environment>
        <environment>ENV-1</environment>
        <domain>domain</domain>
        <affinity>classA,classB</affinity>
        <affinityfactory classname="org.pepstock.jem.node.affinity.JSPolicyAffinityLoader">
            <properties>
                <property name="jem.affinity.loader.policy" value="gfs/persistence/environment/policy/policy.js">
                </property>
            </properties>
        </affinityfactory>
	<parallel-jobs>1</parallel-jobs>
	<memory>128</memory>
    </execution-environment>
 
    <paths>
        <output>C:/JemFS/output</output>
        <data>
           <path name="default">C:/JemFS/default</path>
           <path name="hdfs">C:/JemFS/hdfs</path>
        </data>
        <source>C:/JemFS/source</source>
        <binary>C:/JemFS/binary</binary>
        <classpath>C:/JemFS/classpath</classpath>
        <library>C:/JemFS/library</library>
        <persistence>C:/JemFS/persistence</persistence>
    </paths>

    <java-runtimes>
        <java name="jdk6">C:\Program Files\Java\jdk1.6\</java>
        <java name="jdk7" default="true">C:\Program Files\Java\jdk1.7\</java>
    </java-runtimes>

</configuration>                          
```

## Execution environment ##

Inside the environment element you define the JEM cluster name. It must be the same as the tag used inside [Hazelcast](http://www.hazelcast.com/) configuration file (see next section). This configuration element is mandatory.

In the domain element you define the Domain of JEM node. This is optional: if missing, JEM node will get all jobs with default Domain.

In the affinity element you define the set of static Affinities of JEM node, as a list of comma-separated tag. This is optional: if missing, the JEM node will get all the jobs with the default Affinity.

In the affinityFactory element you define a factory class which will be called by JEM node, when it's starting, to have a list of affinities tags to add to the static ones. The factory is configured via properties/property elements. This is optional: if missing, JEM node will use only the static Affinities.
Affinity Loader

The factory class must implement `org.pepstock.jem.node.affinity.AffinityLoader` interface which is described as following:

```
/**
 * Is a interface which could be implemented by a custom class to assign a set of affinities labels.<br>
 * These labels are used by node to evaluate if a job could be executed or not in the node. 
 */
public interface AffinityLoader {
 
        /**
         * Called to initialize the listener. A set of properties are passed, or a
         * empty collection if the properties are not defined
         */
        void init(Properties properties);
 
        /**
         * Called to have the list of affinities and memory, using the system information if needed.
         */
        Result load(SystemInfo info) throws Exception;
         
}
```

JEM passes to affintiy loader implementation, by method `load(SystemInfo info)`, a object with several of system information to use to evaluate the right affinities to set. All information are stored inside of object by a key-value map. Here the list of keys and their meanings:

| **Category** | **Description** | **Keys** |
|:-------------|:----------------|:---------|
| System | Determines the current system properties | [Here](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#getProperties()) is the list of key. |
| Runtime | Runtime information, like processors and memory | `availableProcessors`: the number of processors available <br>`totalMemory`: the total amount of memory<br><code>freeMemory</code>: the amount of free memory <br>
| Environment | The current system environment and variables |  |
| Network | Basic network information | `ipaddresses`: list of ipaddresses of system, comma separated <br>`hostnames`: list of hostnames of system, comma separated |
| Running processes | List of current processes in execution | List of strings with the following format:<br> `"PID", "USER", "STIME", "SIZE", "RSS", "SHARE", "STATE", "TIME", "%CPU", "COMMAND"` | 

JEM has 2 OOTB Affinity Factory classes, which use Java Script and Groovy code to define the right tags for affinities of JEM node.<br>
<br>
It's possible to configure the initial maximum number that JEM node is able to manage in parallel mode. The default is <b>1</b>. This value can be changed at runtime from web interface or from a affinity loader (if defined).<br>
<br>
It's possible to configure the initial maximum amiut of memory (in MB) to use to execute jobs. The default is <b>128</b>. This value can be changed at runtime from web interface or from a affinity loader (if defined).<br>
<br>
<h3><code>JavaScript AffinityLoader</code></h3>

The class is <code>org.pepstock.jem.node.affinity.JSPolicyAffinityLoader</code>: it loads and evaluates an Affinity JS definition file, specified by <code>jem.affinity.loader.policy</code>. The suggested location for policies' files is the policy directory.<br>
<br>
The JS Affinity Factory prepares a global read-only variable, named <i>SYSINFO</i>, which contains a lot of system information that the policy can use to defined the affinities. The factory, after policy execution, reads <i>RESULT</i> variable which has got all methods to set:<br>
<br>
<ul><li><i>AFFINITIES</i>: a string used as affinity tag from node<br>
</li><li><i>MEMORY</i>: an integer value representing the memory to be uses to execute the job<br>
</li><li><i>PARALLELJOBS</i>: an integer value representing the maximum amount of jobs which can be executed at the same time inside the node</li></ul>

Other 2 global read-only variables are set:<br>
<br>
<ul><li><i>ENVIRONMENT</i>: the name of environment of JEM cluster<br>
</li><li><i>DOMAIN</i>: the name of domain of JEM node where JS script is running</li></ul>

An example of java script policy is the following:<br>
<br>
<pre><code>/**<br>
 * Sets maximum number of parallel jobs<br>
 */<br>
RESULT.setParallelJobs(1);<br>
<br>
/**<br>
 * Extracts the OS type<br>
 */<br>
var osName = SYSINFO.getSystemProperties().getProperty('os.name');<br>
<br>
if (osName.contains('Windows')){<br>
	RESULT.getAffinities().add("Windows");<br>
} else if (osName.contains('Linux')){<br>
	RESULT.getAffinities().add("Linux");<br>
} else if (osName.contains('Mac')){<br>
	RESULT.getAffinities().add("MacOS");<br>
} else if (osName.contains('Solaris')){<br>
	RESULT.getAffinities().add("Solaris");<br>
} else if (osName.contains('HP')){<br>
	RESULT.getAffinities().add("HPUX");<br>
} else if (osName.contains('AIX')){<br>
	RESULT.getAffinities().add("AIX");	<br>
} else {<br>
	RESULT.getAffinities().add("AnyOS");<br>
}<br>
<br>
/**<br>
 * Extracts the hostname<br>
 */<br>
var hostnames = SYSINFO.getNetworkProperties().getProperty('hostnames');<br>
if (hostnames != null)<br>
	RESULT.getAffinities().add(hostnames);<br>
<br>
/**<br>
 * Computes 80% of free memory, in slot of 128MB<br>
 */<br>
var freemem = SYSINFO.getRuntimeProperties().getProperty('freeMemory');<br>
freemem = freemem / 1024 / 1024 * 0.80;<br>
RESULT.setMemory(Math.min(Math.max(Math.floor(freemem / 64) * 64, 64), 1024));<br>
</code></pre>

In this way, JEM node can recalculate its own dynamic affinities at runtime, after a command or periodically, at a given interval, without closing JEM node.<br>
<br>
<code>org.pepstock.jem.node.affinity.JSPolicyAffinityLoader</code> is aware when the JS script file is changed and can reload new affinities, removing old ones.<br>
<br>
<h3><code>Groovy AffinityLoader</code></h3>

The class is <code>org.pepstock.jem.node.affinity.GroovyPolicyAffinityLoader</code>: it loads and evaluates an Affinity Groovy definition file, specified by <code>jem.affinity.loader.policy</code>. The suggested location for policies' files is the policy directory.<br>
<br>
The Groovy Affinity Factory prepares a global object, named <i>SYSINFO</i>, which contains a lot of system information that the policy can use to defined the affinities. The factory, after policy execution, reads a object (named <i>RESULT</i>), which has got all fields to set:<br>
<br>
<ul><li><i>AFFINITIES</i>: a string used as affinity tag from node<br>
</li><li><i>MEMORY</i>: an integer value representing the memory to be uses to execute the job<br>
</li><li><i>PARALLELJOBS</i>: an integer value representing the maximum amount of jobs which can be executed at the same time inside the node</li></ul>

Other 2 global read-only variables are set:<br>
<br>
<ul><li><i>ENVIRONMENT</i>: the name of environment of JEM cluster<br>
</li><li><i>DOMAIN</i>: the name of domain of JEM node where Groovy script is running</li></ul>

An example of Groovy policy is the following:<br>
<br>
<pre><code>/**<br>
 * Sets maximum number of parallel jobs<br>
 */<br>
RESULT.parallelJobs = 1; <br>
<br>
/**<br>
 * Extracts the OS type<br>
 */ <br>
def osName = SYSINFO.getSystemProperties().get("os.name");<br>
<br>
if (osName.contains("Windows")){<br>
	RESULT.affinities.add("windows");	<br>
} else if (osName.contains("Linux")){<br>
	RESULT.affinities.add("linux");<br>
} else if (osName.contains("Mac")){<br>
	RESULT.affinities.add("macos");<br>
} else if (osName.contains("Solaris")){<br>
	RESULT.affinities.add("solaris");<br>
} else if (osName.contains("HP")){<br>
	RESULT.affinities.add("hpux");<br>
} else if (osName.contains("AIX")){<br>
	RESULT.affinities.add("aix");	<br>
} else { <br>
	RESULT.affinities.add("anyos");<br>
}<br>
<br>
/**<br>
 * Extracts the hostname<br>
 */<br>
def hostnames = SYSINFO.getNetworkProperties().get("hostnames");<br>
<br>
if (hostnames != null){<br>
	items = hostnames.split(',')<br>
	items.each{ <br>
		if (it.indexOf(".") &gt; -1){<br>
			names = it.split('.');<br>
			shortHostname = names[0];<br>
			RESULT.affinities.add(shortHostname);			<br>
		} else {<br>
			RESULT.affinities.add(it);<br>
		}<br>
	}<br>
}<br>
<br>
/**<br>
 * Computes 80% of free memory, in slot of 128MB<br>
 */<br>
 <br>
def freemem = SYSINFO.getRuntimeProperties().get("freeMemory").toLong();<br>
freemem = freemem / 1024 / 1024 * 0.80; <br>
RESULT.memory = Math.min(Math.max(Math.floor(freemem / 64) * 64, 64), 1024);<br>
<br>
return<br>
</code></pre>

In this way, JEM node can recalculate its own dynamic affinities at runtime, after a command or periodically, at a given interval, without closing JEM node.<br>
<br>
<code>org.pepstock.jem.node.affinity.GroovyPolicyAffinityLoader</code> is aware when the JS script file is changed and can reload new affinities, removing old ones.<br>
<br>
<h2>Paths</h2>

In paths element, you must define the mount point to file system used by JEM for common purposes:<br>
<br>
<ul><li><b><code>data</code></b> path where all the Environment datasets (read and written) are stored.<br>
</li><li><b><code>output</code></b> path where JEM nodes will store all output produced by job, during its execution (see output management section)<br>
</li><li><b><code>source</code></b> path where JCL sources are stored. Typically, it contains INCLUDE or other JCL snippets.<br>
</li><li><b><code>library</code></b> path where all native system libraries (like .dll, .so), nedded by the executable files present in the binary folder, are   stored<br>
</li><li><b><code>binary</code></b> path where all the executable files (like .exe, .cmd, .sh ) called by the JCL are stored<br>
</li><li><b><code>classpath</code></b> path where all the Java libraries (like jar and zip files), needed at runtime by a Java JCL, are stored<br>
</li><li><b><code>persistence</code></b> contains the following directories structure:<br>
<ul><li><b><code>Jem Licence file</code></b> for enterprise edition only<br>
</li><li><b><code>[ENV-NAME]</code></b> is the folder containing all the information relative to a specific environment<br>
<ul><li><b><code>config</code></b> path containing the configuration files relative to the environment. See <a href='Configuring_JEM_Cluster?ts=1384528831&updated=Configuring_JEM_Cluster'>Configuring Jem Cluster</a>
</li><li><b><code>keystores</code></b> pqth where keystores, used by jem when running in secure mode, are stored. For more information see <a href='Security#Cluster_Security'>JEM cluster security</a>
</li><li><b><code>policy</code></b> path where is present the standard policy file provide by JEM installation (policy.js). This file can be modify to reach custom needs.</li></ul></li></ul></li></ul>

<h3>Multiple data paths</h3>
<i>(from version 2.1)</i>

It's possible to define more than 1 mount point (and than global file systems) for data. This is very helpful if you want to separate files from their nature or if you want to have different kind of files (i.e. Hadoop files) depending on their purposes.<br>
<br>
To activate this features, you must:<br>
<br>
<ol><li>modify JEM node configuration, defining all mount points fo data paths<br>
</li><li>modify JEM env configuration, setting the definition file of all datsets rules<br>
</li><li>create or modify data rules files, adding all necessary rules to address the right path, base on file name</li></ol>

<h4>JEM node configuration</h4>

It's necessary to chane the JEM node XML configuration file, setting all necessary mount point.<br>
All paths must have a unique <i>name</i> and the absolute path of mount point.<br>
<br>
<pre><code>&lt;paths&gt;<br>
   &lt;data&gt;<br>
      &lt;path name="default"&gt;/mnt/jem/default&lt;/path&gt;<br>
      &lt;path name="hdfs"&gt;/mnt/jem/hdfs&lt;/path&gt;<br>
   &lt;/data&gt;<br>
   ...<br>
   ...<br>
&lt;/paths&gt;<br>
</code></pre>

The names of data paths will be checked internally of cluster because they must be consistent. That means that all nodes should see all data paths (by different absolute path).<br>
<br>
If a multi data paths are defined, a dataset rules XMl file must be set in JEM env configuration.<br>
<br>
<h4>JEM env configuration</h4>

Due to the rules to allocate files must be same in all cluster, the XML definition of dataset rules must be se in JEM environment configuration.<br>
<br>
To do that, it's mandatory to indicate the absolute path of a dataset rules file.<br>
<br>
<pre><code>&lt;datasetsRules&gt;${jem.persistence}/#[jem.environment.name]/config/datasetsRules.xml&lt;/datasetsRules&gt;<br>
</code></pre>

<h4>Dataset rules file</h4>

It's a XML file which contains all regular expressions, applicable on file name, used to allocate and address the files to the right file systems.<br>
<br>
If a file name does'nt match with any regular expression, JEM will throw an exception.<br>
<br>
Be aware that the regular expressions will apply to file defined by dataset entity in JCL. If a dinamic allocation of a file is done, there is not possibility to address it to the right file system.<br>
<br>
<pre><code>&lt;rules&gt;<br>
  &lt;rule pathName="hdfs"&gt;<br>
    &lt;dataSetPattern&gt;hadoop/.*&lt;/dataSetPattern&gt;<br>
  &lt;/rule&gt;<br>
<br>
  &lt;rule pathName="default"&gt;<br>
    &lt;dataSetPattern&gt;.*&lt;/dataSetPattern&gt;<br>
  &lt;/rule&gt;<br>
&lt;/rules&gt;<br>
</code></pre>

#Java runtimes#

JEM allows you to use a specific JAVA rutime to execute your job if you have business logic which needs a specific java version and specific java vendor.

For each JEM, you can configure the JAVA_HOMEs installed on the machines, relating that to a tag.
This tag will be automatically added to the static affinities therefore a job which needs a specific JRE will be executed on the right node.

All `java` elements contains:

   * **name** is mandatory attribute which is the tag related to the JRE
   * **default** is optional attribute which indicates the JRE default.

The content of `java` elements is the absolute path of JAVA_HOME.

If `java-runtimes` definition is missing, JEM executes all jobs using the same JRE that JEM node is using.

PAY ATTENTION: because durign the job execution some JEM classes are used, be aware that JEM is compiled by JDK 1.7 and tested on JDK 1.6 and 1.7.
