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