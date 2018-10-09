Content groups with the `paragraph` type represent paragraphs in the document. They typically make up the first level of a document's contents, and are containers for other content groups.

Paragraphs have the following specific properties:
### content [Array]
The paragraph group's `content` property contains an array of other content group objects. A paragraph's contents should never contain another paragraph, as this would be invalid RTF. 