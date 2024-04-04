Welcome to the com.castsoftware.labs.missingobjects wiki!
> Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
> The extension is published under GNU Lesser General Public License v2.1.
# Table of Contents

<a name="introduction"></a>
# Introduction 
This extension helps track the flow of data in a Cobol program by creating links between Cobol Data items involved in specific statements: MOVE, ADD, SUBTRACT, MULTIPLY, DIVIDE, COMPUTE, SET, STRING, UNSTRING.
It will create Aw (Access-write) links between the source(s) and target(s) Cobol Data items involved in those statments.

<a name="situation"></a>
# In what situation should you install this extension?
When you need to track the flow of data resulting from those statements inside a COBOL program.

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with AIP versions 8.3.52 and above. 
It requires com.castsoftware.mainframe extension version 1.2.2-funcrel or later.

It relies on Extension SDK.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST Analysis.  

Configuration requirements: 
- One of the "Save data..." option has to be selected in the Mainframe Analysis Configuration as highlighted in yellow on the drop-down list below

![Required analysis option "Data to generate"](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.linkmovedata/blob/0531c5513d524c7a0d88bce92628292fda5e90d7/MainframeAnalysisOptions.png)

- Furthermore, the extension will also consider COBOL Literal or COBOL Conditional Test artifacts for the creation of links, only if the corresponding "Save cobol literal" and/or "Save cobol conditional test" options are selected:

![Additional option to consider](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.linkmovedata/blob/f2de47d8db25d4c98c0b2588c8ce67a247a1b845/MainframeAnalysisOptions2.png)

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Perform a normal Mainframe Analyzers analysis.   

<a name="Analysis"></a>
## Analysis processing

At End of the analysis, the Extension Point "End Application" is launched.   

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:   
Application Extension log : check for any syntax error (Python Traceback) and report on number of links created.

![Sample log with correct execution and links found](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.linkmovedata/blob/0531c5513d524c7a0d88bce92628292fda5e90d7/LogFileSample.png)

<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| Aw              | Cobol Data      | Cobol Data      |  Access-write link(s) between the source and the target Cobol Data item(s) involved in MOVE, ADD, SUBTRACT, MULTIPLY, DIVIDE, COMPUTE, SET, STRING, UNSTRING statements. |

<a name="graphical"></a>
## Sample graphical view in Imaging

![Sample graphical view showing the referencing and referenced data](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.linkmovedata/blob/0531c5513d524c7a0d88bce92628292fda5e90d7/LinkCreatedView.png)


<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues
none     

<a name="Limitations"></a>
# Limitations and potential enhancements
none


<a name="RN"></a>
# Release Notes

## Version 1.0.3 Release Notes
* First published version.
* Covers MOVE statements and creates links between COBOL Data artifacts.
