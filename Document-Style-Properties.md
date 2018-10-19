This page contains a listing of style properties unique to the RTFDoc itself.

| Property | RTF Equivalent | Value | Definition | 
|:----------:|:----------------:|:-------:|------------|
| `defaultTab` | `\deftab` | Int | Default tab width in twips. |
| `hyphenHotzone` | `\hyphhotz` | Int | Hyphenation hot zone in twips (amount of space at right margin in which words are hyphenated). |
| `hyphenConsecutive` | `\hyphconsec` | Int | Maximum number of consecutive lines that are allowed to end in a hyphen. 0 means no limit. |
| `hyphenCaps` | `\hyphcaps` | Bool | |
| `hyphenAuto` | `\hyphauto` | Bool | |
| `lineStart` | `\linestart` | Int | |
| `fractionalWidths` | `\fracwidth` | Bool | |
| `nextFile` | `\nextfile` | Str | |
| `template` | `\template` | Str | |
| `makeBackup` | `\makebackup` | Bool | |
| `compatability` | `\muser` | Bool | |
| `defFormat` | `\defformat` | Bool | |
| `psOver` | `\psover` | Bool | |
| `boilerplate` | `\doctemp` | Bool | |
| `caption` | `\windowcaption` | Str | |
| `doctype` | `\doctype` | Int | |
| `incompleteCleanup` | `\ilfomacatclnup` | Bool | Indicates that the last attempt made by the application to remove unused abstract numbering definitions from the document was incomplete. |
| `rendering` | `\horzdoc` `\vertdoc` | Str | |
| `justification` | `\compressing` `\expanding` | Str | |
| `lineOnGrid` | `\lnongrid` | Bool | |
| `grfDocEvents` | `\grfdocevents` | Int | |
| `themeLanguage` | `\themelang` | Int | |
| `themeLanguageFE` | `\themelangfe` | Int | |
| `themeLanguageCS` | `\themelangcs` | Int | |
| `lockTheme` | `\stylelocktheme` | Bool | |
| `lockQfSet` | `\stylelockqfSet` | Bool | |
| `useNormalListStyle` | `\usenormstyforlist` | Bool| |
| `styleFilters` | `\wgrffmtfilter` | Int | A four-digit hexadecimal string that specifies a set of suggested filters that should be applied to the list of document styles in the application. A list of values can be found on page 33 of the RTF spec. |
| `readOnlyReccomended` | `\readonlyreccomended` | Bool | |
| `styleSortMethod` | `\stylesortmethod` | Int | |
| `reserveHash` | `\writereservhash` | Str| |
| `reservation` | `\writereservation` | Str| |
| `savePrevPict` | `\saveprevpict` | Bool | |
| `viewKind` | `\viewkind` | Int | |
| `viewScale` | `\viewscale` | Int | |
| `viewZK` | `\viewzk` | Int | |
| `viewBksp` | `\viewbksp` | Int | |