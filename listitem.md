Content groups with the `listitem` type represent items in a list. They are roughly similar to `paragraph` groups in that they are groups which contain collections of other groups. 

Listitems have the following specific properties:
### content [Array]
The listitem group's `content` property contains an array of other content group objects. One of these objects will typically be of the `listtext` type.
### style
Listitems have several style properties specific to them. These are listed below.
* **ls [Integer]**

    The `ls` style property contains an integer which is a reference to an entry in the RTFDoc's `listtable` and `listoverridetable`. The listtable entry contains further styling information for the listitem.

* **ilvl [Integer]**

    The `ilvl` style property contains an integer which indicates the level of this item in a nested list. The first level in a list is given as 0.
