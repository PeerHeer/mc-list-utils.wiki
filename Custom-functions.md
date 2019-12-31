Custom functions can be created by users to be used in various operations.

Custom functions can be created anywhere, inside any datapack in your world. These custom functions **must** adhere to the return values specified in the documentation, or the result will be undefined.

To make custom functions usable by the Lists Util datapack, you need to put them inside the appropriate function.
- For [comparison functions](https://github.com/PeerHeer/mc-list-utils/wiki/Comparison%20functions), call them from the `listutils.custom/functions/compare/main.mcfunction` file.
- For [filter functions](https://github.com/PeerHeer/mc-list-utils/wiki/Filter%20functions), call them from the `listutils.custom/functions/filter/main.mcfunction` file.
- For [map functions](https://github.com/PeerHeer/mc-list-utils/wiki/Map%20functions), call them from the `listutils.custom/functions/map/main.mcfunction` file.
- For [fold functions](https://github.com/PeerHeer/mc-list-utils/wiki/Fold%20functions), call them from the `listutils.custom/functions/fold/main.mcfunction` file.
The default functions show you in which format the function should be called.