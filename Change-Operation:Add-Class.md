The user wants to create a new metaclass using a dialog, triggered by a menu item in the context menu. Once all parameters are valid, the class is created and the diagram is updated.

### Required Information
* String **name**: name of the class, must be a [[Valid Identifier]]
* Integer **level**: level of the class, must not be negative
* List of ids **parents** (inheritance): a list of ids of parent classes, any number including none, only offer [[Valid Parents]]
* boolean **abstract**

### Behaviour of OK Button
* name is checked, valid and unique
* level is checked >=1