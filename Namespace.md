My current approach to metadata is highly prone to namespace conflicts. One way to resolve this is to rethink metadata and then use the concept of local environments to pass them to a mustache template.


### Idea 1

One advantage of namespacing is that I can use `{{deck.content}}` in the main layout which in turn is the result of combining individually rendered slides. This will help layouts inherit from each other.
