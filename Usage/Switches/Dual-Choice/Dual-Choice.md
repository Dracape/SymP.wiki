## Description
Dual-choice type switches accept upto 2 individual values

## Types
### Individual
- Values to these types of switches may be provided as individual values, and a combination of the values is used
- These values are accepted with respect to each switch
### Implicit
These values are absolute, and follow the following order of precedence (regardless of position)
1. **None**: The flag is disregarded
    * `none`
    * `false`
    * `0`
    * `no`
2. **Both**: Both the individual values are used
    * `both`
    * `true`
    * `1`
    * `yes`

## Switches
- [Blend](Blend "Inherit access attributes of parent")
- [Occurrence](Occurrence "Filter files based on their occurrences")
