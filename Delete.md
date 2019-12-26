# Description
The `Delete` operation finds the index of a data element. In Dynamic Lists, there are 4 functions for `Delete`:
* The `dynalist:delete_index` function deletes an element at an index.
* The `dynalist:delete_last` function deletes the **last** matching element. This function is recommended, as it has the most efficient implementation. Of course, the ideal function depends on your use case.
* The `dynalist:delete_first` function deletes the **first** matching element.
* The `dynalist:delete_all` function deletes **all** matching elements.

# Usage
### Input
#### Using `dynalist:delete_last`, `dynalist:delete_first` and `dynalist:delete_all`
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that contains the element. |
| `Data` | The element to delete. |

#### Using `dynalist:delete_index`
When using the `dynalist:delete_index` function, `Data` is not used. Instead, the `$dynalist.index dynalist.in` score should be used to pass the index to be deleted to the function. `List` should still be used as a list that contains the index to delete.

After defining the input, run one of the `dynalist:delete` functions.

### Comparison functions
Various comparison functions can be used to match elements. For more about comparison functions, see the [Comparison Functions](https://github.com/PeerHeer/dynamic-nbt-lists/wiki/Comparison%20Functions) page.

# Errors
Errors that display when executing the `dynalist:delete` functions as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored in the `List` field in the `dynalist:out` storage. This result contains the list with matching element(s) deleted.

Additionally, the `$dynalist.result dynalist.out` score contains the amount of elements deleted when using `delete_all`.

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to delete all occurrences of `"abc"`:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add Data to the input.
data modify storage dynalist:in Data set value "abc"
# Call the function.
function dynalist:delete_all
```
This would return `2` as the result in `$dynalist.result dynalist.out` (deleted 2 elements) and would yield the list `["Hello World!", "def"]`.