Content groups with the `fragment` type are unique in that they do not correspond to an actual RTF group. Instead, they represent a selection of body text that is not contained within a text group.

This may seem contradictory. It is! But it's also technically a valid way to write RTF (Scrivener for Mac does this, for example).

A fragment is created when the instruction to add body text to the current group is passed to the large subunit, but the current group is a type that is not meant to contain text directly. This is done to maintain consistency with the typical group structure. 

Consider the following typical structure:

    RTFDoc -> Paragraph -> Text -> Body Text

Fragments allow us to maintain this structure if body text exists within a paragraph, but not within a text group:

    RTFDoc -> Paragraph -> Fragment -> Body Text

This allows us to parse the RTFDoc in a more consistent manner.

In all ways but name, the `fragment` content group is identical to the `text` content group. The type difference exists only because some applications may wish to handle fragments differently.