Objects of the `RTFGroup` class are the main building blocks of the RTF document object. They come in several flavors, denoted by their `type` property.

## General Properties

### style [Object]
The `style` property contains an object representing styling information for the group.

### attributes [Object]
The `attributes` property contains an object representing additional information about the group.

### contents [Array or String]
The `contents` property contains a representation of the contents of the group. The specific format of this property varies depending on the `type` property.

### type [String]
The `type` property identifies what type of group an `RTFGroup` object is.

## Types
`RTFGroup` objects come in a variety of flavors as designated by their `type` property. These identify what manner of group the group was in the original RTF document. Different types can be expected to have different properties, so it is important to check the type before performing any operations with a group. The types and their relevant differences are listed below.

### paragraph

### text

### listitem

### listtext

### field

### fragment
