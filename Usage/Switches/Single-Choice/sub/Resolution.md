## Flags
**Short**: `-r`  
**Long**:  `--resolution`

## Details
**Description**: Configure how symbolic links are resolved  
**Type**: [Single-Choice](Single-Choice "Information common to all switches of type: Single-Choice")

## Individual Values
1. **`relative`**: Point to the **relative** path of the source file (default)
2. **`absolute`**: Point to the **absolute** path of the source file

## Demonstration
Trees of `link-dir/` when executed on the [demo](https://github.com/Dracape/SymP/blob/main/README.md#demonstration "File-hierarchy used in demonstration below (Repository's README)") file-hierarchy:
#### Relative
```tree
📁 common
├── 🔗 same → 📁 ../../original/common/same
└── 📁 unique
	 ├── 🔗 same → 📄 ../../../original/common/unique/same
	 ├── 🔗 unique-d → 📄 ../../../original/common/unique/unique-d
	 └── 📄 unique-l
🔗 same → 📄 ../original/same
📁 uniqued-l
└── 📄 sub
🔗 uniqued-o → 📁 ../original/uniqued-o
📄 uniquef-l
🔗 uniquef-o → 📄 ../original/uniquef-o
```
#### Absolute
```tree
📁 common
├── 🔗 same → 📁 /…/SymP/test-hierarchy/original/common/same
└── 📁 unique
	 ├── 🔗 same → 📄 /…/SymP/test-hierarchy/original/common/unique/same
	 ├── 🔗 unique-d → 📄 /…/SymP/test-hierarchy/original/common/unique/unique-d
	 └── 📄 unique-l
🔗 same → 📄 /…/SymP/test-hierarchy/original/same
📁 uniqued-l
└── 📄 sub
🔗 uniqued-o → 📁 /…/SymP/test-hierarchy/original/uniqued-o
📄 uniquef-l
🔗 uniquef-o → 📄 /…/SymP/test-hierarchy/original/uniquef-o
```
