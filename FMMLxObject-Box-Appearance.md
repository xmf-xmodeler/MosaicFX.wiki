### Appearance

A rectangular box comprised of five sub-boxes (compartments).
The sub-boxes all have the same width, which is also the width of the box overall.

| Compartment | Content |
| ----------- | ------- |
| 1st | Contains the name, of, parents and the level |
| 2nd | Contains the Attributes (An attribute has a level, name, type. The level is shown in inverted colors) |
| 3rd | Operations|
| 4th | Slot Values |
| 5th | Operation Values (only if monitor, colours for min/max...)|





The level numbers above 9 have not been accounted for. It looks hilarious. There is no rational reason to prohibit levels > 9, it has nevertheless very low priority to implement it properly

If inherited: the text is gray and also the owner is shown.



All boxes except for the first may be hidden. Empty boxes are also invisible. In that cases the lower boxes are moved up (no gap)
alternative: a box always has a minimum of three pixels, if empty.

### Mouse Interaction

A double click on a given line opens a specific dialog if available. (usually rename)

On a right click anywhere, the(?) context menu opens