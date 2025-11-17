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
Logs when executed on the [demo](https://github.com/Dracape/SymP/blob/main/README.md#demonstration "File-hierarchy used in demonstration below (Repository's README)") file-hierarchy:
```symp
symp: Verified directory: dir
symp: Unique file: link-dir/udir-l/
symp: Processing item: same-dir
symp: Re-operating on directory in Super-set "dir": dir/same-dir
Recursing with source: dir/same-dirtarget: link-dir/same-dir
symp: Processing item: same-file
removed 'link-dir/same-file'
'link-dir/same-file' → '../dir/same-file'
symp: Processing item: udir-d
symp: Re-operating on directory in Super-set "dir": dir/udir-d
Recursing with source: dir/udir-dtarget: link-dir/udir-d
symp: Processing item: ufile-d
'link-dir/ufile-d' → '../dir/ufile-d'
symp: Verified directory: dir/udir-d
symp: Verified directory: dir/same-dir
symp: testing for parent directory of non-directory file "link-dir/udir-d": link-dir
Non-existant target: link-dir/udir-dlinking entire source
symp: Target Does not exist: "link-dir/udir-d"
'link-dir/udir-d' → '../dir/udir-d'
symp: Pure subset directory: link-dir/same-dir
removed 'link-dir/same-dir/a/afile-1'
removed 'link-dir/same-dir/a/afile-2'
removed directory 'link-dir/same-dir/a'
removed 'link-dir/same-dir/b/bfile-2'
removed 'link-dir/same-dir/b/bfile-1'
removed directory 'link-dir/same-dir/b'
removed directory 'link-dir/same-dir'
'link-dir/same-dir' → '../dir/same-dir'
```
