
# Configuration #

The config folder contains all configuration files necessary to start JEM.

The files are the following:

  * _jem-node.xml_ is JEM configuration file
  * _jem-node-hazelcast.xml_ is [Hazelcast](http://www.hazelcast.com/) configuration file
  * _log4j.xml_ is [Apache Log4J](http://logging.apache.org/log4j/) XML configuration file

See the details for configuration files.

# Apache Log4j #
JEM uses [Apache Log4J](http://logging.apache.org/log4j/) as logging engine. The (optional) configuration file must be an XML file (not a properties file).

A custom appender (`org.pepstock.jem.log.InMemoryAppender`) is defined and it's used to show in web user interface last 100 rows of log. The amount of rows is configurable by `MaxRows` attribute.

The default configuration (shown below) provides a console appender and file appender:

```
<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/" debug="false">   
    <appender name="consoleAppender" class="org.apache.log4j.ConsoleAppender">
        <param name="Threshold" value="INFO">
        <layout class="org.apache.log4j.PatternLayout">
            <param name="ConversionPattern" value="%d{yyyy MM dd HH:mm:ss} %-6p [%t] %m%n">
        </layout>
    </appender>
 
    <appender name="fileAppender" class="org.apache.log4j.DailyRollingFileAppender">
        <param name="File" value="${jem.node}/logs/jem">
        <param name="DatePattern" value="'.'yyyy-MM-dd">
        <param name="Append" value="true">
        <param name="Threshold" value="INFO">
        <layout class="org.apache.log4j.PatternLayout">
            <param name="ConversionPattern" value="%d{yyyy MM dd HH:mm:ss} %-6p [%t] %m%n">
        </layout>
    </appender>

    <appender name="inMemoryAppender" class="org.pepstock.jem.log.InMemoryAppender">
	<param name="Threshold" value="INFO" />
	<param name="MaxRows" value="100" />
	<layout class="org.apache.log4j.PatternLayout">
		<param name="ConversionPattern" value="%d{yyyy MM dd HH:mm:ss} %-6p [%t] %m%n" />
	</layout>
    </appender>
	
    <root>
	<priority value="info" />
	<appender-ref ref="consoleAppender" />
	<appender-ref ref="fileAppender" />		
	<appender-ref ref="inMemoryAppender" />		
    </root>
	
</log4j:configuration> 

```