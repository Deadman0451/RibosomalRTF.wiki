Objects of the `Font` class represent font listings in an RTF document's font table.

## Properties

### fontname [String]
The `fontname` property contains the name of the font as a string.

### attributes [Object]
The `attributes` property contains additional information about the font.

| Property | RTF Equivalent | Value | Definition | 
|:----------:|:----------------:|:-------:|------------|
| `font` | | Int | The font id number, equivalent to its index in the list. |
| `family` | | Str | A font family. |
| `charset` | | Int | The font's character set. |
| `alternate` | | Str | An alternate font to use if the specified font is not available. |
| `panose` | | Str | A 10-byte Panose 1 number corresponding to the font's properties. |
| `taggedName` | | Str | Defines the nontagged name of a font. |
| `pitch` | | Int | The font's pitch. |
| `bias` | | Int | The font's bias, used to differentiate between two fonts when a character can exist in either a non-East Asian or East Asian font. |