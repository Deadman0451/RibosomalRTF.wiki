All of RibosomalRTF's parse functions return an object of the `RTFDoc` class. This class represents an RTF document in its entirety.

## Properties

### type [String]
The `type` property of an RTFDoc object will always be set to "Document". This is for identification purposes.

### style [Object]
The `style` property contains an object in which any and all document-level styling properties are stored.

### contents [Array]
The `contents` property contains an array of `RTFGroup` objects representing the contents of an RTF document. For more information on `RTFGroup` objects and their various types, see the Class: RTFGroup page.

### tables [Object]
The `tables` property contains various tables and sheets referenced elsewhere in the RTF document.

* ### colourTable [Array]
    The `colourTable` property contains an array of objects representing RGB values in an RTF document's colour table. These objects are of the following format: `{red: 255, blue: 255, green: 255}`

* ### fontTable [Array]
    The `fontTable` property contains an array of `Font` objects representing fonts entries in an RTF document's font table. For more information on `Font` objects, see the Class: Font page.

* ### stylesheet [Object]

* ### listTable [Array]
    The `listTable` property contains an array of `List` objects representing list entries in an RTF document's list table. For more information on `List` objects and their `ListLevel` contents, see the Class: List page.

* ### listOverrideTable [Array]
    The `listOverrideTable` property contains an array of `ListOverride` objects representing list override entries in an RTF document's list override table. For more information on `ListOverride` objects, see the Class: ListOverride page.
