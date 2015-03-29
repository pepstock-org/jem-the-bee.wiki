# JEM, the BEE #

<p><img src='http://www.pepstock.org/resources/jem-home.png' align='right' />

<h2>Version 2.2 Bergamotto has been released! (January, 2015)</h2>

<b>Download from <a href='http://www.pepstock.org/download.htm'>here</a>!</b>

<b>Play with JEM version 2.1! Download the sandbox from <a href='http://www.pepstock.org/download/jem-v2.1-centos-x64-sandbox.ova'>here</a>, for both Virtual Box and VMWare player, and try it!</b>

<b>New release 2.2, will contain:</b>

<ul><li><b><a href='JBossJBPM_as_JCL.md'>JBoss JBPM</a></b> integration, using BPMN2 as JCL<br>
</li><li><b><a href='BASH_as_JCL.md'>BASH</a> and <a href='CMD_as_JCL.md'>Windows CMD</a></b> integration, as JCLs<br>
</li><li><b><a href='REST.md'>REST API</a></b> fully implemented<br>
</li><li><b><a href='Depolyment.md'>Deployer of JEM</a></b> by a JEM ANT task which can deploy artifacts on JEM by REST<br>
</li><li><b>Oracle and IBM DB2</b> compatibility to be used for the maps persistence<br>
</li><li><b>JEM <a href='Annotations.md'>Annotations</a></b> toset data descriptions and data sources on own fields, avoiding to write all JNDI calls<br>
</li><li><a href='Scripts#Submitting_jobs_by_NodeJS_script.md'>Submitting</a> jobs by <b>NodeJS</b>, to reduce the amount of needed memory</li></ul>

<br />
<b>JEM</b> is java and cloud application which implements a batch execution environment which is able to manage the execution of batches. You could consider it as an application server for batches and long running activities, with the following main features:<br>
<br>
<ul><li><b>Cloud-aware</b>: runs on cluster mode<br>
</li><li><b>Cross platform</b>: is a java application, so can run everywhere!<br>
</li><li><b>Swarm</b>: engine to join different JEM groups together, routing the execution of jobs on another group! Consider it like "the cloud of clouds"!<br>
</li><li><b>Multi job control languages</b>: is able to manage <a href='http://ant.apache.org/'>Apache ANT</a> and <a href='http://docs.spring.io/spring-batch/'>VMWare SpringBatch</a> application frameworks<br>
</li><li><b>Multi programming languages</b>: is able to manage, by <a href='http://ant.apache.org/'>Apache ANT</a>, many programming languages to use for business logic<br>
</li><li><b>Spring Batch improvements</b>: reduced the configuration related to JEM and custom tags to use in the better way JEM features, like datadescriptions, datasets, datasources and locks!<br>
</li><li><b>Big-Data enable</b>: first possible integration with <a href='http://hadoop.apache.org/'>Apache Hadoop</a> using <a href='http://projects.spring.io/spring-hadoop/'>Spring for Hadoop</a>
</li><li><b>Vertical scalability</b>: for users who have got big machines with many resources can use a unique node, changing dinamically the number of jobs which can be run.<br>
</li><li><b>Parallel Computing</b>: uses multiple processing elements simultaneously, breaking the business logic into independent parts so that each processing element can execute its part of the algorithm simultaneously with the others. JEM uses <a href='http://code.google.com/p/jem-the-bee/wiki/ParallelComputingJPPF'>JPPF integration</a> to perform parallel tasks<br>
</li><li><b>WEB User interface</b>: complete web interface to work on JEM cluster<br>
</li><li><b>Eclipse plugin</b>: a plugin for Eclipse which provides to developers the capability to connect to many JEM environments and work on them, testing own batch application<br>
</li><li><b>Job Monitoring</b>: by user interface, you can monitor all job executions<br>
</li><li><b>Output management</b>: is able to collect jcl output and to see by user interfaces<br>
</li><li><b>Security engine</b>: roles engine, both on user interfaces and during job executions<br>
</li><li><b>Common resources</b>: common repository of resources accessing by JNDI or environment variables<br>
</li><li><b>Resources template</b>: capabilities to create custom common resources which can be used inside JEM. With this feature you can connect all middleware, database and application that you want, maintaining a central configuration of them<br>
</li><li><b>GDG</b>: versioned files like mainframe ones<br>
</li><li><b>Multi data paths</b>: multiple moint points (and then file systems) could be configured to store business data. Using RegEx you can address files on different paths which can use file systems with different backup or performance policies.<br>
</li><li><b>GlusterFS and Apache HDFS</b>: used and configured to be used as global file systems for JEM<br>
</li><li><b>Global resources system</b>: engine to synchronize resources (mainly files) inside the cluster<br>
</li><li><b>License</b>: JEM, the BEE is under GPL version 3!! JEM, the BEE Eclipse plugin is under EPL version 1</li></ul>




</p>