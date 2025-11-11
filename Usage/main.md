# Arguments
## Position
1: **Source Directory**: The directory the symbolic links would point to  
2: **Target**: The path to create symbolic link(s) in  

## Switches
1. **Help**: Print a reference manual about usage of the program
2. **Verbose**: Show more information ([Environment](#Environment))
3. **Blend**: Inherit access of the parent
4. **Occurrence**: Filter files based on whether the file in the source directory is also present in the target directory
5. **Resolution**: Configure how the symbolic links are resolved
6. **Overwrites**: Change whether the user should be prompted to confirm each overwrite

# Environment
## Individual
The environment variables accepted are:
- **VERBOSE**: Show more information ([Switch](#Switches))
- **INTERACTIVE**: Interactively confirm each overwrite ([Switch](#Switches): *Overwrites*)