This page lists changes in input/output of SNOWPACK.



2020-11-09:
(commit ddb01d15f4348fd398bceb9e60cdb7a08f18e95d)
Field 0505 in the output file now contains layer age in fractional days.



2020-11-08:
(commit e132c02548182094bbe881a00a76dba36df01127)

Syntax change for ini files. A new section InputEditing is required for modifications to the input editing commands:

Example old syntax:
`VW_DRIFT::COPY  = VW`

Example new syntax:
`[InputEditing]`
`*::edit1 = COPY`
`*::arg1::dest = VW_DRIFT`
`*::arg1::src = VW`
