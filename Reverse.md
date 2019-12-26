# Description
The `dynalist:reverse` function reverses the order of the elements in a list.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that should be reversed. |

After defining the input, run the function `dynalist:reverse`.

# Errors
Errors that display when executing the `dynalist:reverse` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise. This operation is always successful if it is not run in debug mode.

### Result
The result of the operation is stored in the `List` field in the `dynalist:out` storage and contains the reversed list.

# Example
Take the example list `ExampleList: ["foo", "Hello World!", "foo", "bar"]` in the `dynalist:examples` storage. We want to reverse the list:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Call the function.
function dynalist:reverse
```
This returns the list `["bar", "foo", "Hello World!", "foo"]`.