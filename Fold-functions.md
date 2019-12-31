# Description
Fold functions can be used in the [FoldLeft](https://github.com/PeerHeer/mc-list-utils/wiki/FoldLeft) and [FoldRight](https://github.com/PeerHeer/mc-list-utils/wiki/FoldRight) operations to fold a list to a single value.

A fold function can be specified using the `$listutils.function listutils.in` score. This score corresponds to the ID of the function.

# Default functions
By default, there are a few fold functions already included in List Utils. These are located in the `listutils.custom/functions/fold/functions/built_in` directory:

| ID | Function | Description |
|----|----------|-------------|
|0  | `sum` | Returns the sum of all values in the list. |
|1  | `all` | Checks if all elements have a non-zero `data_get` value. |
|2  | `any` | Checks if any element has a non-zero `data get` value. |
|3  | `min` | Returns the minimum value in the list. |
|4  | `max` | Returns the maximum value in the list. |

**NOTE**: IDs 0 to 99 should be reserverd for fold functions native to the List Utils datapack, in case more functions are included in the future.

# Custom functions
Users can create custom fold functions for their own needs. These functions should adhere to the return values below. For more information, see the [Custom functions](https://github.com/PeerHeer/mc-list-utils/wiki/Custom%20functions) page.

# Parameters
Fold functions get the current element in the `In` field in the `listutils:fold` storage. The current index of the iteration is stored in the `$listutils.current_index listutils.in` score. The `$listutils.fold listutils.out` score contains any data that the function previously inserted into it. The `Result` field in the `listutils:fold` storage contains any data that was previously put in the `Out` field in the `listutils:fold` storage.

# Return values
The resulting data can be inserted into the `Out` field in the `listutils:fold` storage. The resulting score can be put into the `$listutils.fold listutils.out` score. If the user wants to break out of the loop before it has ended, the `$listutils.break listutils.out` score can be set to 1.