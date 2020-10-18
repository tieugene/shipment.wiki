# Class diagram

## File:
File as is

&numero; | Field | Type | Constraints | Desc
--- | --- | --- | --- | ---
1 | id | ID | Uniq | subj
2 | cdate | datetime | NotNull | Created
3 | itime | datetime | NotNull | Imported
4 | name | str | NotNull | Original filename
5 | size | uint32 | NotNull | File size
6 | mime | str | NotNull | MIME type
7 | crc | uint64 | NotNull | CRC64

## DirTree
File hierarchy

&numero; | Field | Type | Desc
--- | --- | --- | ---
1 | id | ID | Uniq | subj
2 | parent | IDREF | Null | subj
3 | name | str | NotNull | subj

## DocType
&numero; | Field | Type | Desc
--- | --- | --- | ---
1 | id | ID | subj
2 | name | str | subj

## Document
File as document

&numero; | Field | Type | Desc
--- | --- | --- | ---
1 | id | ID | subj
2 | date | date | date of doc
3 | type | IDREF:DocType | 
4 | owner | IDREF:Owner
5 | partner | IDREF:Org

## Owner

&numero; | Field | Type | Desc
--- | --- | --- | ---
1 | id | ID | subj
2 | name | str | subj

## Org

&numero; | Field | Type | Desc
--- | --- | --- | ---
1 | id | ID | subj
2 | name | str | subj
