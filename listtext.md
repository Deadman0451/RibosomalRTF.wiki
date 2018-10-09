Content groups with the `listtext` type represent a special content type exclusive to listitems which contain textual representations of an item's label. These are included in RTF as a comparability feature and are only a textual approximation; it is better to use the `nfc` style property of the listitem's entry in the listtable when possible. However, treating these as text items allows lists to degrade cleanly when support is not available.

Listtexts have the following specific properties:
### content [String]
The listtext group's `content` property contains a textual representation of the listitem's label. For example, in a bulleted list, the contents of a listtext could be `\t●\t`.