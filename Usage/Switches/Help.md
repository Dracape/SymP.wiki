# Flags
**Short**: `-h`
**Long**:  `--help`

# Details
The program displays reference help text and exits, returning code: `0`

This [switch](Usage#Switches) can be combined with the [Verbose](Verbose) switch to further display information about [environment variables](Usage#Environment)

# Preview
## Main
Populate TARGET with the least amount of symbolic links as possible from SOURCE_DIR.

__**Usage:**__ symp [OPTION] SOURCE_DIR TARGET

__**Arguments:**__  
    \<paths\>…
    
__**Options:**__  
  **-h**, **--help**  
         Print help  
  **-v**, **--verbose**  
         Show more information  
         (Environment: *SYMP_VERBOSE VERBOSE=*)  
  **-b**, **--blend**  
         Inherit access of the new parent  
  **-o** [**c**|**u**], **--occurrence** [**common**|**unique**]  
         Filter files based on their occurrences  
  **-r** [**a**|**r**], **--resolution** [**absolute**|**relative** (default)]  
         Configure symlink resolution  
  **-O** [**i**|**f**], **--overwrites** [**interactive**|**force** (default)]  
         Change overwrite confirmation behavior  
         (Environment: *SYMP_INTERACTIVE INTERACTIVE=*)  
## [Verbose](Verbose)  
__**Variables:**__  
  **SYMP_VERBOSE**, **VERBOSE**=[**1**|**true**|**yes**]  
         Show more information  
         (Switch: *-v*, *--verbose*)  
  **SYMP_INTERACTIVE**, **INTERACTIVE**=[**1**|**true**|**yes**]  
         Confirm overwrites interactively  
         (Switch: --[*b*|*overwrites*]=[*i*|*interactive*])  
