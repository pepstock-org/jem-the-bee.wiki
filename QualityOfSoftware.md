
# Introduction #

To improve the software quality of JEM, we decided to use [SonarQube](http://www.sonarqube.org/) and [FindBugs](http://findbugs.sourceforge.net/) to check which part of JEM had to be improved.

In this page we've published the results of this analysis (for JEM last version) and explain the reason of presence of specific issues.

# `FindBugs` analysis #

JEM-gwt (web user interface), JEM plugin (Eclipse plugin) and JEM JBPM (JBoss JBPM addon) projects don't have any issue.

JEM (core project) has got the following [FindBugs](http://findbugs.sourceforge.net/) issues situation:

![http://www.pepstock.org/wiki/webui/FindBugs-JEM.png](http://www.pepstock.org/wiki/webui/FindBugs-JEM.png)

## Method invokes System.exit(...) ##

There is this issue because we call ` System.exit() ` static method to close the JVM and then ShutDownHandler, necesary to close quietly all internal connections and pools.
We are aware about that's not really a bug.

## May expose internal representation by returning reference to mutable object ##

There is this issue because in JEM beans we are using the `java.util.Date` and its _get_ method return the object itself. One of the suggestion is to clone the object in _get_ method. But this way, we are creating a lot of objects and this is not good for the performance perspective.

Creating a immutable date object, there is the problem that a custom serialization is mandatory and Hazelcast (in the version 2.6.6 that we are using) doesn't support custom serialization for `java.util.Date`. In the Hazelcast version 3, there is this feature.

## May expose internal representation by incorporating reference to mutable object ##

There is this issue because in JEM beans we are using the `java.util.Date` and its _get_ method return the object itself. One of the suggestion is to clone the object in _get_ method. But this way, we are creating a lot of objects and this is not good for the performance perspective.

Creating a immutable date object, there is the problem that a custom serialization is mandatory and Hazelcast (in the version 2.6.6 that we are using) doesn't support custom serialization for `java.util.Date`. In the Hazelcast version 3, there is this feature.

# `SonarQube` analysis #

Using [SonarQube](http://www.sonarqube.org/), we  have improved a lot the software quality, mainly its reading.
The following tree graph will show the rules compliance of JEM projects (see below about the percentage of compliance).

![http://www.pepstock.org/wiki/webui/Sonar-TreeGraph.png](http://www.pepstock.org/wiki/webui/Sonar-TreeGraph.png)

[Here](http://docs.sonarqube.org/display/SONAR/Metric+definitions) you could find the details about metrics collected by [SonarQube](http://www.sonarqube.org/) and showed below, applied on JEM.

## SQALE ##

(quoted from [SQALE models](http://www.sonarqube.org/tag/sqale/) in SonarQube)

The most important thing about SQALE is that it changes the paradigm for analysis and quality management of source code. Traditional approaches use complex formulas that make indicators difficult to understand and utilize. This is slowing down adoption.

SQALE has a different approach which is much simpler to understand: it is built around the [technical debt](http://en.wikipedia.org/wiki/Technical_debt) concept.

Here are the SQALE for all JEM projects:

![http://www.pepstock.org/wiki/webui/SQALE-core.png](http://www.pepstock.org/wiki/webui/SQALE-core.png)

![http://www.pepstock.org/wiki/webui/SQALE-gwt.png](http://www.pepstock.org/wiki/webui/SQALE-gwt.png)

![http://www.pepstock.org/wiki/webui/SQALE-plugin.png](http://www.pepstock.org/wiki/webui/SQALE-plugin.png)

![http://www.pepstock.org/wiki/webui/SQALE-jbpm.png](http://www.pepstock.org/wiki/webui/SQALE-jbpm.png)

## Source code statistics ##

These are the source code statistics and the percentage of documentation, produced in sources.

| **Project**    | **LOCs** | **Classes** | **Pub. doc. API (%)** | **Comments (%)** |
|:---------------|:---------|:------------|:----------------------|:-----------------|
| **JEM**        |38,921  |751        |99.5%                |35.7% |
| **JEM-gwt**    |32,014  |663        |89,8%                |22.2% |
| **JEM-plugin** |4,841   |105        |93.5%                |31.2% |
| **JEM-JBPM**   |3,157   |45         |98.8%                |33.7% |

## Issues ##

These are the rules compliance and the amount of open issues on different severity. The rule compliance index (RCI) is calculated by the following formula:

**100 - (Weighted issues / Lines of code `*` 100)**, where _Weighted issues_ is sum of the issues weighted by the coefficient associated to each severity _((Blocker\_violatons `*` 10) + (Critical\_violations `*` 5) + (Major\_violations `*` 3) + Minor\_violations)_.

| **Project**    | **Rules Compliance** | **Blocker issues** | **Critical issues** | **Major issues** | **Minor issues** | **Info issues** |
|:---------------|:---------------------|:-------------------|:--------------------|:-----------------|:-----------------|:----------------|
| **JEM**        |98.0%               |0                 |4                  |195             |163             |0 |
| **JEM-gwt**    |95.3%               |0                 |0                  |461 `*`         |111             |0 |
| **JEM-plugin** |98.4%               |0                 |0                  |22              |11              |0 |
| **JEM-JBPM**   |97.5%               |0                 |0                  |18              |26              |0 |

`*` 268 of 461 issues are "Insufficient comment density"

## Duplications & Complexity ##

These are the percentage of duplicated lines and the complexity rates. [SonarQube](http://www.sonarqube.org/) calculates the cyclomatic complexity, also known as [McCabe metric](http://en.wikipedia.org/wiki/Cyclomatic_complexity). Whenever the control flow of a function splits, the complexity counter gets incremented by one. Each function has a minimum complexity of 1.

| **Project**    | **Dup. lines(%)** | **Complexity/function** | **Complexity/class** | **Complexity/file** |
|:---------------|:------------------|:------------------------|:---------------------|:--------------------|
| **JEM**        |2.4%             |2.8                    |9.8                 |10.2 |
| **JEM-gwt**    |8.0%             |2.3                    |8.1                 |10.9 |
| **JEM-plugin** |2.4%             |2.5                    |8.5                 |11.2 |
| **JEM-JBPM**   |0.0%             |4.3                    |16.4                |17.5 |