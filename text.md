Content groups with the `text` type represent sections of text in the document. Body text in RTF is divided into groups based on styling. For example: a sentence like this which contains words that are _italicized_ would be broken into three text groups: `a sentence like this which contains words that are `, `italicized`, and `would be broken into three text groups:`, where the italicized group would have an italics style property.

Texts have the following specific properties:
### content [String]
The text group's `content` property contains the text it represents as a string.