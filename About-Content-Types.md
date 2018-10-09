Content Groups (that is, the objects contained within the `RTFDoc.contents`) come in a variety of flavors. For convenience, every content object has a `type` property which designates what kind of group it represents. It is heavily recommended that groups be differentiated and handled according to their type property, rather than their actual class type or content. The various types are listed below this document in the sidebar.

All content types posses the following basic properties:
### style [Object]
The style property contains an object representing styling information for the group.
### attributes [Object]
The `attributes` property contains an object representing additional information about (or traits of) the group. Group-specific attributes will be included in their respective group type's documentation.
### type [String]
The `type` property identifies what type of group an `RTFGroup` object is.
    