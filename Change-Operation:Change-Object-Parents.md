There is a dialog with a multi-selection box, which allows the user to select and deselect the class's parents.

When OK is pressed, the proposed new list of parents will be checked against the constraints defined in [[Valid Parents]]

Basic behaviour: The connection to the parents is removed. All affected properties will be removed.

Advanced behaviour: The connection to the parents is removed. All affected properties will be offered to be duplicated locally and keep related properties, (E.g. duplicate attribute to keep slot) Also, new parents which disqualify for some reasons may be included by some kind of yet unspecified merge. (E.g. new parent has same attribute, then remove local attribute but keep the slots)