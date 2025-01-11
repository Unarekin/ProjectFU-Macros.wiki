Several macros in this module use a standardized "adjustment" style that can cover several different operations.
### General-Use Formats
- `#` - Add `#`
- `-#` - Subtract `#`
- `max` - Set the value to its maximum
- `crisis` Will set the value to 1/2 its maximum, rounded down.
- `0` - Set the value to 0

### Clock and Resource Formats
As above, but also:
- `step` Will add the item's step value to its current.  This is usually 1.
- `-step` Will subtract the item's step value.