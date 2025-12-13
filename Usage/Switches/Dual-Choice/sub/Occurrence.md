## Flags
**Short**: `-o`  
**Long**:  `--occurrence`

## Details
**Description**: Filter files based on their appearance in the target  
**Type**: Required [Dual-Choice](Dual-Choice "Information common to all the switches of type: Dual-Choice")

## Individual Values
1. **`common`**: Present in the target (overwrite only)
2. **`unique`**: Absent in the target (avoid overwrites)

## Demonstration
Trees of `link-dir/` when executed on the [demo](https://github.com/Dracape/SymP/blob/main/README.md#demonstration "File-hierarchy used in demonstration below (Repository's README)") file-hierarchy:
#### Common
```tree
🔗 same-dir → ../dir/same-dir
🔗 same-file → ../dir/same-file
📁 udir-l
└── 📄 subfile
📄 ufile-l
```
#### Unique
```tree
📁 same-dir
├── 📁 a
│   ├── 📄 afile-1
│   └── 📄 afile-2
└── 📁 b
    ├── 📄 bfile-1
    └── 📄 bfile-2
📄 same-file
🔗 udir-d → ../dir/udir-d
📁 udir-l
└── 📄 subfile
🔗 ufile-d → ../dir/ufile-d
📄 ufile-l
```
