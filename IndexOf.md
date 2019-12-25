# Description
The `IndexOf` operation finds the index of a data element. In Dynamic Lists, there are 3 functions for `IndexOf`:
* The `dynalist:index_of_last` function finds the **last** index where an element occurs. This function is recommended, as it has the most efficient implementation. Of course, the ideal function depends on your use case.
* The `dynalist:index_of_first` function finds the **first** index where an element occurs.
* The `dynalist:index_of_all` function finds **all** indices where an element occurs.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that contains the element. |
| `Data` | The element to find the index of. |

After defining the input, run one of the `dynalist:index_of` functions.

### Comparison functions
Various comparison functions can be used to match elements. For more about comparison functions, see the [Comparison Functions](https://github.com/PeerHeer/dynamic-nbt-lists/wiki/Comparison%20Functions) page.

# Errors
Errors that display when executing the `dynalist:index_of` functions as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
#### Using `index_of_last` and `index_of_first`
The result of the operation is stored in the `$dynalist.result dynalist.out` score. The result is equal to the amount of times the element occurred in the list.

#### Using `index_of_all`
The result of this operation is stored in the `List` field in the `dynalist:out` storage. This list contains all indices that the element occurred at, ordered from large to small. Additionally, the `$dynalist.result dynalist.out` score contains the length of this list.

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to find the index of the element that is equal to `"abc"`:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add Data to the input.
data modify storage dynalist:in Data set value "abc"
# Call the function.
function dynalist:index_of_last
```
This would return `2` as the result in `$dynalist.result dynalist.out`, because the last index of `"abc"` is 2.