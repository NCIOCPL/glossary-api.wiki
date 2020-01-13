# Autosuggest
[[/images/diagrams/dictionaries/autosuggest-models.png|Autosuggest]]

Instances of the `AutosuggestResults` are returned from `AutosuggestController` methods.
The key feature of the clas is an array of `Suggestion` objects, each containing a
name-value pair of a string Term and its matching ID.