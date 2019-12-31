# Description
The `IndexOf` operation finds the index of a data element. In List Utils, there are 3 functions for `IndexOf`:
* The `listutils:index_of_last` function finds the **last** index where an element occurs.
* The `listutils:index_of_first` function finds the **first** index where an element occurs.
* The `listutils:index_of_all` function finds **all** indices where an element occurs.
It is recommended to use the `listutils:index_of_last` function instead of the `listutils:index_of_first` function, because the former has a more efficient implementation.

# Usage
Input is given using the `listutils:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that contains the element. |
| `Data` | The element to find the index of. |

After defining the input, run one of the `listutils:index_of` functions.

### Comparison functions
Various comparison functions can be used to match elements. For more about comparison functions, see the [Comparison Functions](https://github.com/PeerHeer/dynamic-nbt-lists/wiki/Comparison%20Functions) page.

# Errors
Errors that display when executing the `listutils:index_of` functions as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$listutils.success listutils.out` score. This score is `1` on success and `0` otherwise. Success will be `0` when the list does not contain the element.

### Result
#### Using `index_of_last` and `index_of_first`
The result of the operation is stored in the `$listutils.result listutils.out` score. The result is equal to the amount of times the element occurred in the list.

#### Using `index_of_all`
The result of this operation is stored in the `List` field in the `listutils:out` storage. This list contains all indices that the element occurred at, ordered from large to small. Additionally, the `$listutils.result listutils.out` score contains the length of this list.

# Example
Take the example list `ExampleList: ["foo", "Hello World!", "foo", "bar"]` in the `listutils:examples` storage. We want to find the index of the element that is equal to `"foo"`:

```mcfunction
# Add List to the input.
data modify storage listutils:in List set from storage listutils:examples ExampleList
# Add Data to the input.
data modify storage listutils:in Data set value "foo"
# Call the function.
function listutils:index_of_last
```
This would return `2` as the result in `$listutils.result listutils.out`, because the last index of `"foo"` is 2.