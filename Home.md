Welcome to the com.castsoftware.labs.tools.smartreffinder wiki!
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
This extension provides support for creating missing links based on reference patterns. It relies on a tool called **Smart Reference Finder** that users must configure for their case. The configuration file should be named smart_ref_finder.properties and located in subfolder SmartRefFinder of the extension.   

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

The configuration file is **smart_ref_finder.properties**.
If user is not familiar with the syntax of Smart Reference Finder property files, they can generate one by:
1. launching the GUI application (double-click on CAST-SmartReferenceFinder.jar in subfolder SmartRefFinder)
2. configuring the tool graphically
3. testing the configuration by running the tool and checking the results
4. fixing the configuration until results are satisfying
5. saving the configuration to file smart_ref_finder.properties

The configuration read in the file will be dumped into the main Application Extension log file.

NB: If several patterns need to be searched for, then you need to create more property files in subfolder SmartRefFinder (for example : smart_ref_pattern_2.properties). In this case, be sure to edit the global configuration file **tools.xml** located in the extension main folder and add these files like below (please note that the XML attribute "order", which means execution order, must be updated for each subsequent script : 
`<ReferencePatterns slice="0">`
	`<RefPattern id="findMatches" order = "1" file="SmartRefFinder\smart_ref_finder.properties"/>`
	`<RefPattern id="findOtherMatches" order = "2" file="SmartRefFinder\smart_ref_finder2.properties"/>`
`</ReferencePatterns>`
<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

<a name="Analysis"></a>
## Analysis processing

At End of the analysis, the Extension Point "End Application" is launched.   

<a name="Checks"></a>
## Logs 

The execution of the reference pattern will create a Smart Reference Finder log file. The log file can be found as *&lt;LISA_FOLDER&gt;/&lt;application_uuid&gt;/com.castsoftware.labs.missing.objects/logs/ref_finder_&lt;PATTERN_ID&gt;.log*. The configuration of the reference pattern as read from the property file will be dumped into this log file.

<a name="expect"></a>
# What results can you expect?
New links with bookmarks will be created.
<a name="KnownIssues"></a>
# Known issues
none     

<a name="Limitations"></a>
# Limitations and potential enhancements
* Reference Patterns are run separately one after another : performance could be optimized by parsing files only once for multiple patterns


<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* First published version.

