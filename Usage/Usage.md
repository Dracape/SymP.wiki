# Arguments
## Positional
1: **Source Directory**: The directory the symbolic links would point to  
2: **Target**: The path to create symbolic link(s) in  

## Switches
- **No Choice**
    * [**Help**](Help): Print a reference manual
    * [**Verbose**](Verbose): Show more information ([#Environment](#Environment))
- [**Single-Choice**](Single-Choice "Information common to all the switches of the type: Single-Choice"): A value is necessary
    * [**Resolution**](Resolution): Configure how the symbolic links are resolved
    * [**Overwrites**](Overwrites): Change overwrite behavior
- [**Dual-Choice**](Dual-Choice "Information common to all the switches of the type: Dual-Choice"): 2 individual values are accepted
    * [**Blend**](Blend): Inherit access attributes of the parent
    * [**Occurrence**](Occurrence): Filter files based on their appearance in the target

> [!TIP]
> The switch's value can also be the 1st character of the word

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
- **VERBOSE**: Show more information ([#Switch](#Switches "Section above"): [*Verbose*](Verbose))
- **INTERACTIVE**: Interactively confirm each overwrite ([#Switch](#Switches "Section above"): [*Overwrites*](Overwrites "Change overwrite behavior"))
