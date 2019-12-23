## Prepend
Prepending a list can be done in one command using native constructs. In the following example, we'll be prepending the list Path.To.List in storage with the element Path.To.Element:

`data modify storage namespace:identifier Path.To.List prepend from <storage|block|entity> <identifier> Path.To.Element`

Note that prepending a list with an element will fail if the element is not of the same type as all other elements in the list.