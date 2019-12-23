# Using a static index
## Usage
Inserting into a list can be done using the `data modify` command, which is built-in and **not** used by Dynamic NBT Lists. For dynamic uses, you can use `data modify <storage|block|entity> <idendifier> <path> insert <index> from <storage|block|entity> <identifier> <path>`. **Note that the index is _not_ dynamic in this case!** For dynamic indices, refer to the Insert operation in the Dynamic NBT Lists tab.

## Example
In the following example, we'll inserting the `CustomName` of the executing entity `@s` into a list of strings `List.String` in the examples:list storage at index 2:

`data modify storage examples:list List.String insert 2 from entity @s CustomName`

# Using a dynamic index
TBD

# Notes
* Inserting an element into a list will fail if the element is not of the same type as all other elements in the list.
* Inserting an element into a list will fail if the index provided is out of bounds.

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)