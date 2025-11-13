# Flags
**Short**: `-r`  
**Long**:  `--resolution`

# Details
**Description**: Configure how symbolic links are resolved  
**Type**: [Single-Choice](Single-Choice)

# Individual Values
1. **`relative`**: Point to the **relative** path of the source file (default)
2. **`absolute`**: Point to the **absolute** path of the source file

# Demonstration
Trees of `link-dir/` when executed on the [demo](https://github.com/Dracape/SymP/blob/main/README.md#demonstration) file-hierarchy:
### Relative
```tree
📁 same-dir → ../dir/same-dir
📄 same-file → ../dir/same-file
📁 udir-d → ../dir/udir-d
📁 udir-l
└── 📄 subfile
📄 ufile-d → ../dir/ufile-d
📄 ufile-l
```
### Absolute
```tree
📁 same-dir → /…/dir/same-dir
📄 same-file → /…/dir/same-file
📁 udir-d → /…/dir/udir-d
📁 udir-l
└── 📄 subfile
📄 ufile-d → /…/dir/ufile-d
📄 ufile-l
```
