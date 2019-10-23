Front end

In search, when search term is used in elastic search query, they need to be in lower case and ascii folded.

Search related data requirement.

* Auto-complete respects word boundary.
* Search button doesn't respect word boundary.
* A-Z listing, for drug, only alias type US brand name is included.
* dictionary, language, audience and alias type is case sensitive.
* term name, alias name when matching is not case sensitive and is not accent sensitive