# Arguments
## Position
1: **Source Directory**: The directory the symbolic links would point to  
2: **Target**: The path to create symbolic link(s) in  

## Switches
- **No Choice**
    * [**Help**](Help): Print a reference manual about usage of the program
    * [**Verbose**](Verbose): Show more information ([#Environment](#Environment))
- [**Single-Choice**](Single-Choice): An argument is necessary
    * [**Resolution**](Resolution): Configure how the symbolic links are resolved
    * [**Overwrites**](Overwrites): Change whether the user should be prompted to confirm each overwrite
- [**Multi-Choice**](Multi-Choice): Multiple arguments are accepted
    * [**Blend**](Blend): Inherit access of the parent
    * [**Occurrence**](Occurrence): Filter files based on their appearance in the target

> [!TIP]
> The switch's argument (value) can also be the 1st character of the word

# Environment
*SymP* has 2 types of environment variables for each one it supports
1. **Generic**:
    - **True values**:  `true` `1` `yes`
    - **False values**: `false` `0` `no`
2. **`SYMP_` prepended**: The value is treated as true if this variable is set (with any value)

i.e., for a true value of the variable `VERBOSE`, you can either
1. Set `VERBOSE` to one of `true` `1` `yes`
2. Set `SYMP_VERBOSE` (value doesn't matter)
## Individual
The environment variables accepted are:
- **VERBOSE**: Show more information ([#Switch](#Switches))
- **INTERACTIVE**: Interactively confirm each overwrite ([#Switch](#Switches): *Overwrites*)
