Welcome to the com.castsoftware.labs.templates.for.report.generator wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
- [What results can you expect?](#expect)
  - [List of Templates](#templates)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release notes](#ReleaseNotes)

<a name="introduction"></a>
# Introduction 
This extension provides updated Word templates for Report Generator 1.7.0, for OWASP Top Ten reports.     
This extension updates 7 of the templates listed at [Officially supported templates](https://doc.castsoftware.com/display/DOCCOM/CAST+Report+Generator+-+Templates+and+output+options#CASTReportGenerator-Templatesandoutputoptions-Officiallysupportedtemplates). 

<a name="situation"></a>
# In what situation should you install this extension?
When you want to generate one of the standard reports, brought by Report Generator 1.7.0      

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions **8.3.x**.      
It is compatible with Report Generator 1.7.0        


<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 2.0 | CSS 3.0 |
| -----------------------|:-------:|:-------:|
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 


<a name="Configuration"></a>
# Configuration instructions

This extension is not seen as a plugin, the Word files must be **copied manually**     
from the extension's templates folder: C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs.templates.for.report.generator.1.0.0\templates    
to the Report Generator Template folder, in order to be visible by the Report Generator GUI.         
Usually this folder is set to C:\Users\<Windows user>\AppData\Local\CAST\ReportGenerator\1.7.0\Templates     

<a name="expect"></a>
# What results can you expect?

Enhanced reports, with all Top Ten categories from A1 to A10, provided there are contributors.   

<a name="templates"></a>
## List of templates

| File name                            | Description |
| -------------------------------------|-------------|
| CISQ Security - Summary.docx         | Summary |
| CISQ - Top 22 - Summary.docx         | Summary |
| CWE - Top 25 - Summary.docx          | Summary |
| OWASP-2013-Top10 - Detailed.docx     | 2013 |
| OWASP-2013-Top10 - Summary.docx      | 2013 |
| **OWASP-2017-Top10 - Detailed.docx** | summary + detailed violations with bookmarks, limited to 5 violations per QR |
| **OWASP-2017-Top10 - Detailed (COUNT=-1).docx**  | same as above, but no limit in number of violations per QR |
| OWASP-2017-Top10 - Summary.docx       | Summary of OWASP 2017 top 10 violations  |

<a name="KnownIssues"></a>
# Known issues

none   

<a name="Limitations"></a>
# Limitations and potential enhancements

- Only focus is Report Generator 1.7.0 Word reports 


<a name="ReleaseNotes"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial release
* Provides 8 templates, especially OWASP Top Ten Word reports, in several flavors.

## Version 1.1.0 Release Notes
* Next release

