This package support a simple text format in order to provide a set of MAPD tasks to be scheduled and executed.
Some sets (the one used for the actual experiments) are provided in the `missions` directory.
Each file contains a set of tasks. Example:
```
30    # number of tasks

0     # task id
2     # destination index
2     # demand value

1
1
2

...
```
The destination index is the index inside the vector of delivery vertices defined in the `vertex.yaml` file
of the map you're currently using (check out the `Maps` page on the wiki).
This number goes from `0` to `n-1`, where `n` is the number of delivery vertices.

In this way, it's easy to share the same task set among different maps, provided that they have the same number
of delivery vertices.