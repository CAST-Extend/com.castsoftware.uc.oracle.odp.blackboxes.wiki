Welcome to the com.castsoftware.uc.oracle.odp.blackboxes wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license


# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file used for C/S link resolution inside the .NET analyzer, as well as User Input Data Flow Security Analyzer.     
This must be used even when the Dataflow Analyzer is not enabled, since .NET Analyzer uses CASTIL for accurate C/S links resolution (dataflow mode).      

<a name="situation"></a>
# In what situation should you install this extension?
When your .NET application uses Oracle ODP.NET for the persistence layer.    
This can be detected with both a reference to a NuGet package in .csproj file:   
`<PackageReference Include="Oracle.ManagedDataAccess.Core" Version="2.19.50" />`  
and/or   
`<Reference Include="Oracle.ManagedDataAccess, Version=4.121.2.0, Culture=neutral, PublicKeyToken=89b483f429c47342, processorArchitecture=MSIL">`  
and/or   
`<Reference Include="Oracle.DataAccess.Client" />`  

and with the using clause in .cs code file :   
`Oracle.DataAccess.Client;`  
`Oracle.ManagedDataAccess.Client;`  

   
How can one notice such a configuration is required ?   
When a Oracle ODP.NET persistence method is listed in the SecurityAnalysis log in the paragraph `'Method without neither implementation nor definition for the current flaw search:'`:     
  [Oracle.ManagedDataAccess]Oracle.ManagedDataAccess.Client.OracleCommand.set_BindByName([mscorlib]System.Boolean)   
  [Oracle.ManagedDataAccess]Oracle.ManagedDataAccess.Client.OracleParameter.+ctor([mscorlib]System.String,[Oracle.ManagedDataAccess]Oracle.ManagedDataAccess.Client.OracleDbType)    
  [Oracle.ManagedDataAccess]Oracle.ManagedDataAccess.Client.OracleParameter.set_Value([mscorlib]System.Object)    
(and more...) 


It means the methods are external (no implementation = no .cs files) and no definition exist for the method's semantic.   
These persistence / data access methods need a definition for the security analyzer to start a flaw search: this a Database.write type of method, access the database.     

   

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |promoted in .Net Analyzer since V. |
| -------------------------|:-------------------------------- |:------------------------ |:--------------------------------- |
| Oracle ODP.NET (Managed)   | Oracle.ManagedDataAccess.Client.OracleCommand, OracleParameterCollection | 8.3.31 | 1.4.10-funcrel  |
| Oracle ODP.NET (UnManaged) | Oracle.DataAccess.Client.OracleCommand, OracleDataAdapter                | Not yet| Not yet         |


**Upside** (not yet supported) :  
| Library name             | namespace or class               | support                           |
| -------------------------|:-------------------------------- |:--------------------------------- |
|                          |                                  |                                   |  


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)    
You should define all methods encountered in the dataflow search, unless they will stop the search.    

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the 2 custom blackbox files named **`Oracle.ManagedDataAccess.2.1.0`** and **`Oracle.UnManagedDataAccess.2.2.1`** (version will vary) has been loaded correctly as follow:              

2020-09-03 08:56:56,403 [1] INFO  Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.oracle.odp.blackboxes.2.2.1\configuration\blackboxes\Oracle.ODP.ManagedDataAccess.blackbox.xml    
2020-09-03 08:56:56,403 [1] INFO  Validating Oracle.ManagedDataAccess.2.1.0    
C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.oracle.odp.blackboxes.2.2.1\configuration\blackboxes\Oracle.ODP.UnManagedDataAccess.blackbox.xml    
2020-09-03 08:56:56,403 [1] INFO  Validating Oracle.UnManagedDataAccess.2.2.1        

Please note that the .Net Analyzer (as of 1.4.10-funcrel) still produces a WARN message for this loading each target method definition (while DataflowRunner does not) :    
2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0), several times.      


2) Check that the search **!!!Process flaw 7 of 25: SQL injection & Second order SQL injection & SQL injection through API requests (target=Database.write)** has couple of entrypoints (the number of calls to database target methods (sqlexecute, queryXYZ,...). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     (or very low number of targets) would be the sign that either the application does not use Orale ODP.NET directly, or that the blackbox did not apply correctly.    



<a name="expect"></a>
# What results can you expect?

Flaw searches for following QRs will be enabled for .NET applications using Oracle ODP.NET library.     
"Avoid SQL injection vulnerabilities"     
"Avoid second order SQL injection"     
"Avoid SQL injection vulnerabilities through API requests"     

Less unsure links submitted to ALV (Automatic Link Validator) and DLM (if ALV fails to ignore them, and thus skip them) thanks to the `useLink` param (Database target is the same as useLink param).
       

Starting from these newly defined targets, the searches will try to resolve the parameters and eventually find a tainted input.      

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- define additional methods (see comments in blackbox files)
- especially sanitization for the methods of classes Oracle.DataAccess.Client.OracleParameter and/or Oracle.DataAccess.Client.OracleParameterCollection, not yet defined. See [SECANA-66](https://jira.castsoftware.com/browse/SECANA-66). 
- define also CRUD methods for `Network.readDatabase`, to favor Second order injection set of QRs.   
- methods other than data access should be defined as collection, in order to favor DF engine not to stop on undefined methods (DF inside .NET Analyzer does not use pass-through mode).    
- Study the support of the different driver types : ODP.NET Core; ODP.NET, Managed Driver and ODP.NET, Unmanaged Driver.
   
<a name="RNs"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial extension, used on first application in Security PoC   

## Version 2.2.0 Release Notes
* Addition of CRUD methods of 3 classes : Oracle.DataAccess.Client.OracleCommand, Oracle.DataAccess.Client.OracleDataAdapter and Oracle.DataAccess.Client.OracleDataReader. Previous release was limited to Oracle.ManagedDataAccess.Client.OracleCommand   

## Version 2.2.1 Release Notes
* Removal of class Oracle.DataAccess.Client.OracleDataReader   

## Version 2.2.2 Release Notes
*  Fix issue introduced in version 2.2.1:   
2022-08-19 17:26:08,939 [1] WARN  Exception while loading blackbox:      
System.Xml.XmlException: The 'BlackBox' start tag on line 2 position 2 does not match the end tag of 'Methods'. Line 136, position 5.    

