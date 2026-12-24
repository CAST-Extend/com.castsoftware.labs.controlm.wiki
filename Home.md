Welcome to the com.castsoftware.labs.controlm wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Source Preprocessing](#preprocessing)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension adds support for **BMC Control-M** source code.  
It modelize the main artifacts as following.

CTMJob
CTMFoldername
CTMCondname



<a name="situation"></a>
# In what situation should you install this extension?
When your  application use Control-M scheduler. This extension creates Schedule and Job object. Use case of the extension is for Imaging. Has no impact on TCC.  

<a name="usecases"></a>
## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits. Imaging is supported.
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with **all AIP versions 8.3.x**  


<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  


This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated into a manual process of a Universal Analysis.  

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions

1.Use control M enterprise manager tool to export schedule definition in XML format.

2.If control M enterprise manager tool is not available, use the CTMTLB utility within a JCL job to generate an output file in DAXML format.
The input parameters required for the utility are documented in the following BMC documentation links.

[Sample JCL for Control M schedule export is available in this link](https://community.bmc.com/s/news/aA3cx0000002ErhCAE/zos-ctm-seamless-job-definition-export-import-between-environments) 


[Utility Definition1](https://documents.bmc.com/supportu/INC/9.0.22/en-US/INCONTROL_for_zOS_Utilities_Guide/Control-M_Utilities.htm#CTMTLBProduceXMLandCTMBLTUtilityFiles
)


[Utility Definition1](https://documents.bmc.com/supportu/INC/9.0.22/en-US/INCONTROL_for_zOS_Utilities_Guide/Control-M_Utilities.htm)



| Source Type         | Required Extension|  Mandatory/Optional |  
| ------------------- | ----------------- |  ------------------ |
| CTM Schedule Definition file    | *.XML_CONTROLM|                     | 

<a name="preprocessing "></a>
## Preprocessing  
N/A

Create manually a **single Analysis Unit** for all the languages and select the **root** of source code in **Deploy folder**.  
CAST-MS screen-shot:   
![CMS AU](https://github.com/CAST-Extend/com.castsoftware.labs.controlm/blob/main/Capture.JPG)

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The Universal Ananalyzer engine will run on the selected source code, and save objects in the Analysis Service.  
  * This task produces a log file, important to check.             

<a name="checks"></a>
## Checks to be performed upon analysis    

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed         
  * Sample potential Warning messages:   
  `GUID duplicate found  Warning can be ignored.   


* Check Analysis Unit content
  * Check at least that the **AU content** has a reasonable number of Control-M objects, in line with the source code delivered.    
![AU content](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.controlm/main/CMS%20Objects%20view.jpg) 


<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | Custom object type    | 
| ------------|----------------------|
| 3806005     | CTMSchedule|
| 3806006     | CTMJob       |
| 3806008     | CTMFoldername       |
| 3806010    | CTMCondname       |


<a name="links"></a>
## List of links between custom objects
| link type| Caller type     | Callee type     | Detection pattern (as of v1.1.0)    | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| callLink | CTMJob|  CTMCondname| |
| callLink | CTMCondname|  CTMJob| |
| matchLink | CTMJob|  JCL Job| |


<a name="graphical"></a>
## Sample graphical view in Enlighten
![Complete_Flow](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.controlm/main/snapshot%20(1).jpg)


<a name="rules"></a>
## List of quality rules 

None


<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>

<a name="rn"></a>
# Release Notes
## Version 1.0.0
Initial version created by Labs Community.

## Version 1.0.1
Extension updated to support Control M version 9.20

## Version 1.0.2
Uncommented AU active check.

## Version 1.0.3
Added Linux compatability

## Version 1.0.4
support MEMNANE parameter 
## Version 1.0.5
added new properties
## Version 1.0.6
added new properties
## Version 1.0.7
Fixed bug
## Version 1.0.8
Fixed issue in the object full name
## Version 1.0.9
Distributed Control-M support: command lines expanded from %%ZZZLONGCMD, new command kinds and a command target, and an placeholder file.
Nine extra job attributes and two command properties.
## Version 1.10.0
Fixed bug.