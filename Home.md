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
CTMSchedule


<a name="situation"></a>
# In what situation should you install this extension?
When your  application use Control-M scheduler.
 

<a name="usecases"></a>
## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits. Imaging is supported.
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with **all AIP versions 8.3.x**  


<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  

CSS 4

<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated into a manual process of a Universal Analysis.  

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Source code should be delivered into separate folders for each type.

The source code need to be delivered in ASCII or UTF-8 encoding.
Each program / panel / report should come into a separate source files* with the following file extensions (they will be set by the preprocessor):   

| Source Type         | Required Extension|  Mandatory/Optional |  
| ------------------- | ----------------- |  ------------------ |
| CTMJob    | *.XML             |                     | 
| CTMSchedule      | *.XML            |  |

<a name="preprocessing "></a>
## Preprocessing  
Preprocessing with start_appl.py is required to get correct results.   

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
![AU content](https://github.com/CAST-Extend/com.castsoftware.labs.aps.generator/blob/main/APS_generator_AU_Content.JPG) 


- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.   

<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | Custom object type    | 
| ------------|----------------------|
| 3806005     | CTMSchedule|
| 3806006     | CTMJob       |


<a name="links"></a>
## List of links between custom objects
| link type| Caller type     | Callee type     | Detection pattern (as of v1.1.0)    | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| callLink | APS_APPL_DEFN   |  CallTo_APS_PROG_DEFN  | Call from Application definition file to APS Program|
| callLink | APS_APPL_DEFN	 |  CallTo_APS_SCREEN  | Call from Application definition file to APS Screen|

BEGIN_PROGRAM and END_PROGRAM : these are the tags inserted by CAST preprocessor  to help the UA engine.       

<a name="graphical"></a>
## Sample graphical view in Enlighten
![Complete_Flow](https://github.com/CAST-Extend/com.castsoftware.labs.aps.generator/blob/main/APS%20Generator%20complete%20flow.JPG)


<a name="rules"></a>
## List of quality rules 

None


<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>
None
<a name="rn"></a>
# Release Notes
## Version 1.0.0
Initial version created by Labs Community.
