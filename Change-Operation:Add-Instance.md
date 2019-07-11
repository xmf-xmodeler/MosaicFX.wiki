### Required Information
* String **name**: name of the object, must be a [[Valid Identifier]]
* id **of**: id of the class to be instantiated from
* List of ids **parents**: a list of ids of parent classes, any number including none. if level zero: no parent allowed, offer only [[Valid Parents]]
* boolean **abstract**: not allowed on level zero

Al list of classes is shown in a drop down box by their name. All objects are included in that list, excluding the abstract ones and those with level zero.

If the level of the class is one, then the list of parents is set to zero selections and editing disabled. The abstract checkbox is set to false and editing disabled. If possibe, both should appear as disabled in contrast to just non-editable. In Windows non editable looks normal, while disabled looks gray.

Selecting the same class as **of** and as **parent** must be prevented or checked on OK