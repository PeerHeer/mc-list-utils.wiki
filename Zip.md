# Description
The `listutils:zip2` function zips two lists.

# Usage
Input is given using the `listutils:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The first list to zip. |
| `ZipList` | The second list to zip. |

After defining the input, run the function `listutils:zip2`.

# Errors
Errors that display when executing the `listutils:zip2` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$listutils.success listutils.out` score. This score is `1` on success and `0` otherwise. The success is `0` when the types of the elements in both lists are different.

### Result
The result of the operation is stored in the `List` field in the `listutils:out` storage and contains the zipped list. The result always has the same length as the smallest input list and the first element of a sublist is always a member of the input list in the `List` field in the storage `listutils:in`.

# Example
Take the example list `ExampleList: ["foo", "Hello World!", "foo", "bar"]` and `ZipExampleList: ["baz", "foo", "bar"]` in the `listutils:examples` storage:

```mcfunction
# Add Lists to the input.
data modify storage listutils:in List set from storage listutils:examples ExampleList
data modify storage listutils:in ZipList set from storage listutils:examples ZipExampleList
# Call the function.
function listutils:zip2
```
This would return the list `[["foo", "baz"],["Hello World!", "foo"],["foo", "bar"]]` in the `List` field in the `listutils:out` storage.