# This page lists changes in input/output for SNOWPACK.



### 2020-11-09:  
Field 0505 in the output file now contains layer age in fractional days.  
_(commit ddb01d15f4348fd398bceb9e60cdb7a08f18e95d)_  


### 2020-11-07:  
Syntax change for ini files. A new section InputEditing is required for modifications to the input editing commands:  
_(commit e132c02548182094bbe881a00a76dba36df01127)_  

Example old syntax:  
    `VW_DRIFT::COPY  = VW`

Example new syntax:  
`    [InputEditing]  `  
    `*::edit1 = COPY  `  
    `*::arg1::dest = VW_DRIFT  `  
    `*::arg1::src = VW  `  

Another example of new syntax:  
    `[INPUTEDITING]`  
    `PEA::edit2		=	EXCLUDE`  
    `PEA::arg2::exclude	=	VW VW_DRIFT`  
    `PEA::edit3		=	MERGE`  
    `PEA::arg3::merge	=	PEA_WIND`  
    `PEA::arg3::params	=	VW VW_DRIFT`  
    `PEA::arg3::merge_strategy =	EXPAND_MERGE`  

### 2020-06-10:
A new key controls the writing of output *haz files now:  
    `[OUTPUT]`  
    `HAZ_WRITE		=	TRUE`  
_(commit 5ff3838ab6c78a1402dc85ba44dc9b24e63426aa)_  

### 2020-06-05:  
Syntax change for ini files. BACKUP_DAYS_BETWEEN changed to **SNOW_DAYS_BETWEEN**  
_(commit 3c1b24245d752dbc04ee437355f0fa98002e94ff)_  