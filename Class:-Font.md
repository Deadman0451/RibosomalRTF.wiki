Objects of the `Font` class represent font listings in an RTF document's font table.

## Properties

### fontname [String]
The `fontname` property contains the name of the font as a string.

### attributes [Object]
The `attributes` property contains additional information about the font.
* `font` [Integer] - The font id number, equivalent to its index in the list.
* `family` [String] - A font family.
* `charset` [Integer] - The font's character set.
* `alternate` [String] - An alternate font to use if the specified font is not available.
* `panose` [String] - A 10-byte Panose 1 number corresponding to the font's properties.
* `taggedname` [String] - Defines the nontagged name of a font.
* `pitch` [Integer] - The font's pitch.
* `bias` [Integer] - The font's bias, used to differentiate between two fonts when a character can exist in either a non-East Asian or East Asian font.