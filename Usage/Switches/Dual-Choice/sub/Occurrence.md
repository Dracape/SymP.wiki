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
Trees of `link-dir/` when executed on the [demo](https://github.com/Drazape/SymP/blob/main/README.md#demonstration "File-hierarchy used in demonstration below (Repository's README)") file-hierarchy:
#### Common
```tree
📁 common
├── 🔗 same → 📁 original/common/same
└── 📁 unique
	 ├── 🔗 same → 📄 original/common/unique/same
	 └── 📄 unique-l
🔗 same → 📄 original/same
📁 uniqued-l
└── 📄 sub
📄 uniquef-l
```
#### Unique
```tree
📁 common
├── 📁 same
│	├── 📄 1
│	└── 📄 2
└── 📁 unique
	 ├── 📄 same
	 ├── 🔗 unique-d → 📄 original/common/unique/unique-d
	 └── 📄 unique-l
📄 same
📁 uniqued-l
└── 📄 sub
🔗 uniqued-o → 📁 original/uniqued-o
📄 uniquef-l
🔗 uniquef-o → 📄 original/uniquef-o
```
