## Append
Appending to a list can be done in one command using native constructs. In the following example, we'll be appending Path.To.Element to the list Path.To.List in storage:

`data modify storage namespace:identifier Path.To.List append from <storage|block|entity> <identifier> Path.To.Element`

Note that appending an element to a list will fail if the element is not of the same type as all other elements in the list.