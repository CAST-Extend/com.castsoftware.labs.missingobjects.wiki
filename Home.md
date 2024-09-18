Welcome to the com.castsoftware.labs.missingobjects wiki!
> Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
> The extension is published under GNU Lesser General Public License v2.1.
# Table of Contents
- [Introduction](#introduction)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Analysis processing](#Analysis)
   - [Logs and intermediate files](#Checks)
- [What results can you expect?](#expect)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension provides support for creating missing objects based on reference patterns. It relies on a global configuration file named _com.castsoftware.labs.missingobjects.config.castxml_ and located at the root path of any source package (typically folder *main_sources* created by Console).

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with AIP versions 8.3.40 and above. 
It relies on Extension SDK.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

The configuration file is **com.castsoftware.labs.missingobjects.config.castxml**.
It is organized by object types. In this version, the object types must inherit metamodel category **CAST_SQL_MetricableQuery (139018)**.

Each object type has a set of Reference Patterns used to create the objects. Each reference pattern has a *unique* pattern_id. Each pair (parent, match) of the patterns will lead to the creation of a new object, whose parent is the object containing the match. The name of the object will be the pattern_id suffixed by a number. The text of the match will be stored in property **CAST_SQL_MetricableQuery.sqlQuery(138293)** of the object. For each pattern, an optional link type attribute also allows, if defined, to create a link from the parent to the object.

All patterns, including caller name filters and file filters, must be expressed as &lt;![CDATA[ .... ]]&gt; fields, and all backslashes must be doubled. For replacements, match groups are noted $0, $1, $2, ... (not \0, \1, ...)

File [Example Configuration File](https://github.com/CAST-Extend/com.castsoftware.labs.missingobjects/blob/main/EXAMPLE_com.castsoftware.labs.missingobjects.config.castxml) provides an example for the use of every possible field in the reference pattern configuration.

The configuration read in the file will be dumped into the main Application Extension log file.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Configure file **com.castsoftware.labs.missingobjects.config.castxml** as described above, then deliver it at the root path of one of the source file packages (typically folder *main_sources* for Console)

Then analyze your application

<a name="Analysis"></a>
## Analysis processing

At End of the analysis, the Extension Point "End Application" is launched.   

<a name="Checks"></a>
## Logs and intermediate files
The extension will create a Java property file in the LISA folder for each of the reference patterns. This property file is the input of the Smart Reference Finder. It can be found as *&lt;LISA_FOLDER&gt;/&lt;application_uuid&gt;/com.castsoftware.labs.missing.objects/ref_finder_&lt;PATTERN_ID&gt;.properties*.

The execution of the reference pattern will create a Smart Reference Finder log file. The log file can be found as *&lt;LISA_FOLDER&gt;/&lt;application_uuid&gt;/com.castsoftware.labs.missing.objects/logs/ref_finder_&lt;PATTERN_ID&gt;.log*. The configuration of the reference pattern as read from the property file will be dumped into this log file.


<a name="expect"></a>
# What results can you expect?
New objects will be created.
Optionnally new links will be created from the objects containing the matches to the new objects
![Results](https://github.com/CAST-Extend/com.castsoftware.labs.missingobjects/blob/main/MissingObjects-KBExplorer.png)
<a name="KnownIssues"></a>
# Known issues
none     

<a name="Limitations"></a>
# Limitations and potential enhancements
* Object types must inherit category **CAST_SQL_MetricableQuery(139018)**
* The text of the matches is stored in a specific property of this category (**CAST_SQL_MetricableQuery.sqlQuery(138293)**)
* Reference Patterns are run separately one after another : performance could be optimized by parsing files only once for multiple patterns
* The configuration file must be delivered within the source


<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* First published version.

## Version 1.0.1 Release Notes
*  Object types must inherit one of the following categories : 
  * **CAST_SQL_MetricableQuery(139018)** 
  * **CAST_ResourceService(141964)**
*  The text of the matches is stored **by default** in respective properties: 
  * **CAST_SQL_MetricableQuery.sqlQuery(138293)**
  * **CAST_ResourceService.uri(141964)**
  However, this property can be overriden in configuration file by attribute: ****<ObjectType property="">**** (property name should be inserted)
* The text of the matches can also be assigned to the names of the objects. **By default**, this feature is activated depending on the object category:
  * **CAST_SQL_MetricableQuery.sqlQuery(138293)** : not activated by default. In this case, the objects will have generic names (ex : _CAST_SQLNamedQuery<1>_)
  * **CAST_ResourceService.uri(141964)** : activated by default
  However, this behaviour can be overriden in configuration file by attribute: ****<ObjectType nameismatch="">**** (boolean)