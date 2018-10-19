Content groups with the `field` type represent RTF's field groups. These are typically used to represent pieces of text which have another value attributed to them, such as a hyperlink.

Paragraphs have the following specific properties:
### content [String]
The field group's `content` property contains the field's textual content as a string.

### attributes [object]
Fields have two special attributes, listed below.

| Property | RTF Equivalent | Value | Definition | 
|:----------:|:----------------:|:-------:|------------|
| `fieldtype` | | Str | A string designating the type of information the field represents. These are given in all caps, and a full list of values can be found in the RTF specification. As an example, a hyperlink will have a fieldtype of `HYPERLINK`. |
| `fieldvalue` | | Str | The value of a field as a string. For example, if the field is a hyperlink, this attribute will contain the URL. |