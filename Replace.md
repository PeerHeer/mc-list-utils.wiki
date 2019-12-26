# Description
The `Replace` operation finds the index of a data element. In Dynamic Lists, there are 4 functions for `Replace`:
* The `dynalist:replace_index` function replaces an element at an index.
* The `dynalist:replace_last` function replaces the **last** matching element. This function is recommended, as it has the most efficient implementation. Of course, the ideal function depends on your use case.
* The `dynalist:replace_first` function replaces the **first** matching element.
* The `dynalist:replace_all` function replaces **all** matching elements.

# Usage
### Input
#### Using `dynalist:replace_last`, `dynalist:replace_first` and `dynalist:replace_all`
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that contains the element. |
| `Data` | The element to replace. |
| `ReplaceData` | The element to replace the `Data` element with. |

#### Using `dynalist:replace_index`
When using the `dynalist:replace_index` function, `Data` is not used. Instead, the `$dynalist.index dynalist.in` score should be used to pass the index to be replaced to the function. `List` should still be used as a list that contains the index to replace.

After defining the input, run one of the `dynalist:replace` functions.

### Comparison functions
Various comparison functions can be used to match elements. For more about comparison functions, see the [Comparison Functions](https://github.com/PeerHeer/dynamic-nbt-lists/wiki/Comparison%20Functions) page.

# Errors
Errors that display when executing the `dynalist:replace` functions as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored in the `List` field in the `dynalist:out` storage. This result contains the list with matching element(s) replaced.

Additionally, the `$dynalist.result dynalist.out` score contains the amount of elements replacedd when using `replace_all`.

When using `replace_index`, the replaced element is stored inside the `Data` field in the `dynalist:out` storage.

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to replace all occurrences of `"abc"` with `"hihixd"`:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add Data to the input.
data modify storage dynalist:in Data set value "abc"
# Add ReplaceData to the input.
data modify storage dynalist:in ReplaceData set value "hihixd"
# Call the function.
function dynalist:replace_all
```
This would return `2` as the result in `$dynalist.result dynalist.out` (replacedd 2 elements) and would yield the list `["hihixd", "Hello World!", "hihixd", "def"]`.