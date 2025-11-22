## Flags
**Short**: `-r`  
**Long**:  `--resolution`

## Details
**Description**: Configure how symbolic links are resolved  
**Type**: [Single-Choice](Single-Choice "Information common to all switches of type: Single-Choice")

## Individual Values
1. **`relative`**: Point to the **relative** path of the source file (default)
2. **`absolute`**: Point to the **absolute** path of the source file

> [!TIP]
> This switch can be particularly useful even for usual whole-directory symlink operations (performed with  `ln --symbolic`)

## Demonstration
Trees of `link-dir/` when executed on the [demo](https://github.com/Dracape/SymP/blob/main/README.md#demonstration "File-hierarchy used in demonstration below (Repository's README)") file-hierarchy:
#### Relative
```tree
📁 same-dir → ../dir/same-dir
📄 same-file → ../dir/same-file
📁 udir-d → ../dir/udir-d
📁 udir-l
└── 📄 subfile
📄 ufile-d → ../dir/ufile-d
📄 ufile-l
```
#### Absolute
```tree
📁 same-dir → /…/dir/same-dir
📄 same-file → /…/dir/same-file
📁 udir-d → /…/dir/udir-d
📁 udir-l
└── 📄 subfile
📄 ufile-d → /…/dir/ufile-d
📄 ufile-l
```
