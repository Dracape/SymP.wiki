## Flags
**Short**: `-v`  
**Long**: `--verbose`

## Details
Shows more information about everything
### [Help](Help "Switch: Help")
Further shows information about environment variables
### Operation
Outputs verbose logs about what is exactly being done
#### Preview
Logs when executed on the [demo](https://github.com/Drazape/SymP/blob/main/README.md#demonstration "File-hierarchy used in demonstration below (Repository's README)") file-hierarchy:
```log
symp: Verified directory: original
symp: Unique file: link/common/unique/unique-l
symp: Processing item: original/common
Recursing:	Source: original/common target: link/common
symp: Verified directory: original/common
symp: Unique file: link/common/unique/unique-l
symp: Processing item: original/common/same
Recursing:	Source: original/common/same target: link/common/same
symp: Verified directory: original/common/same
symp: Pure subset directory: link
removed 'link/common/same/1'
removed 'link/common/same/2'
removed directory 'link/common/same'
'link/common/same' → '../../original/common/same'
symp: Processing item: original/common/unique
Recursing:	Source: original/common/unique target: link/common/unique
symp: Verified directory: original/common/unique
symp: Unique file: link/common/unique/unique-l
symp: Processing item: original/common/unique/same
removed 'link/common/unique/same'
'link/common/unique/same' → '../../../original/common/unique/same'
symp: Processing item: original/common/unique/unique-d
'link/common/unique/unique-d' → '../../../original/common/unique/unique-d'
symp: Processing item: original/same
removed 'link/same'
'link/same' → '../original/same'
symp: Processing item: original/uniqued-o
Recursing:	Source: original/uniqued-o target: link/uniqued-o
symp: Verified directory: original/uniqued-o
symp: Testing for parent directory of non-directory file "link/uniqued-o": link
symp: Non-existant target: link	linking entire source
symp: Target does not exist: "link"
'link/uniqued-o' → '../original/uniqued-o'
symp: Processing item: original/uniquef-o
'link/uniquef-o' → '../original/uniquef-o'
```
