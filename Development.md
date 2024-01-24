
Round 1:
|px_keyword|seen in output|comment|
|---------|---------|---------|
|CHARSET|Y||
|AXIS-VERSION|Y||
|CODEPAGE|Y||
|LANGUAGE|Y||
|LANGUAGES|Y||
|CREATION-DATE|Y|  May be turned off for easy file vs file in tests|
|FIRST-PUBLISHED|Y|Big pdf:The date when the data cube was first published in the format CCYYMMDD hh:mm. Me: The first time a cube with this id was published or is this for revisions:The first time data for 2023 was pulished  |
|NEXT-UPDATE|Y||
|TABLEID|Y||
|DECIMALS|Y||
|SHOWDECIMALS|Y||
|MATRIX|Y||
|AGGREGALLOWED|Y||
|SUBJECT-CODE|Y||
|SUBJECT-AREA|Y||
|COPYRIGHT|Y||
|TITLE|Y||
|DESCRIPTIONDEFAULT|Y||
|CONTENTS|Y||
|STUB|Y||
|HEADING|Y||
|CONTVARIABLE|Y||
|VALUES|Y||
|CODES|Y||
|UNITS|Y||
|DOUBLECOLUMN|Y||
|PRESTEXT|Y||
|DOMAIN|Y||
|VARIABLE-TYPE|Y||
|ELIMINATION|Y||
|PRECISION|Y||
|LAST-UPDATED|Y||
|CFPRICES|Y||
|DAYADJ|Y||
|SEASADJ|Y||
|CONTACT|Y||
|REFPERIOD|Y||
|BASEPERIOD|Y||
|SOURCE|Y||
|OFFICIAL-STATISTICS|Y||
|NOTEX|Y|On table and on a coded dimention|
|NOTE|Y|On table and on a coded dimention|
|VALUENOTEX|Y|on value a coded dimention and on a measure |
|VALUENOTE|Y|on value a coded dimention and on a measure |
|DATANOTE|||
|CELLNOTEX|||
|CELLNOTE|||
|DATASYMBOL1|Y||
|DATASYMBOL2|Y||
|DATASYMBOL3|Y||
|DATASYMBOL4|Y||
|DATASYMBOL5|Y||
|DATASYMBOL6|Y||
|DATASYMBOLNIL|Y||
|DATASYMBOLSUM|Y||
|DATANOTECELL|||
|DATANOTESUM|||
|VARIABLECODE|Y||
|META-ID|Y|on table, coded dimentions and a specific measure|
|DATA|Y||


Keyword that are not really implemented:
(remember output validation)
|px_keyword|comment||
|----|--|--|
|KEYS||There must be as many KEYSs as there are values in stub|
|ATTRIBUTE-ID|||
|ATTRIBUTE-TEXT|||
|ATTRIBUTES|||
|AUTOPEN||obsolete?|
|PX-SERVER||obsolete?|
|DIRECTORY-PATH||obsolete?|
|HIERARCHIES|||
|HIERARCHYLEVELS|||
|HIERARCHYLEVELSOPEN|||
|HIERARCHYNAMES|||
|DEFAULT-GRAPH||obsolete?|
|CONFIDENTIAL||obsolete?|
|PARTITIONED||obsolete?|
|ROUNDING||obsolete?|
|STOCKFA|| S (stock), F(flow) and A (average), examples?|
|MAP|||
|SURVEY|||
|LINK|||
|DATABASE|||
|INFOFILE|||
|INFO|||
|UPDATE-FREQUENCY||1)Do we need this if we have NEXT-UPDATE. 2) In big pdf this is languageless (indicates a codelist) and 256 chars (indicates not a codelist) .|
|SYNONYMS||issues/45|
|DESCRIPTION||Needed?|
|TIMEVAL||Needed?|


