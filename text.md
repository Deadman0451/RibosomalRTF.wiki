Content groups with the `text` type represent sections of text in the document. Body text in RTF is divided into groups based on styling. For example: a sentence like this which contains words that are _italicized_ would be broken into three text groups: `a sentence like this which contains words that are `, `italicized`, and `would be broken into three text groups:`, where the italicized group would have an italics style property.

Texts have the following specific properties:
### content [String]
The text group's `content` property contains the text it represents as a string.

### style [Object]
| Property | RTF Equivalent | Value | Definition | 
|:----------:|:----------------:|:-------:|------------|
| `italics` | `\i` | Bool | Text is italicized. |
| `bold` | `\b` | Bool | Text is bolded. |
| `strikethrough` | `\strike` | Bool | Text is struck through. |
| `smallcaps` | `\scaps` | Bool | Text is in smallcaps. |
| `underline` | `\ul` `\ulnone` | Bool | Text is underlined. |
| `subscript` | `\sub` `\nosupersub` | Bool | Text is subscript. |
| `superscript` | `\super` `\nosupersub` | Bool | Text is superscript. |
| `foreground` | `\cf` | Object | Text is coloured. The colour is represented as an object containing `red`, `green`, and `blue` properties corresponding to RGB. This object is taken from the RTFDoc's colourTable. |
| `background` | `\cb` | Object | Text's background is coloured. The colour is represented as an object containing `red`, `green`, and `blue` properties corresponding to RGB. This object is taken from the RTFDoc's colourTable. |
| `font` | `\f` | Int | Text's font. This value is a reference to an entry in the RTFDoc's fontTable. |
| `sfontSize` | `\fs` | Int | Text's font size in half-points. |
