This repository contains different maps that can be used. It also contains maps from the patrolling_sim package that have not been adapted to work on this package.

This is the list of working maps:
* `grid`
* `icelab`
* `icelab_black`
* `icelab_room`
* `model5`
* `ice_full_20201005`

Maps can be found in the `maps` directory.

In addition to this, in the `params` directory, there is an `initial_poses.txt` file that
contains the initial position of the robots on the map, for each possible configuration.

## Directory structure

Each map has its own subdirectory

* `maps`
  * `grid`
  * `icelab`
  * `...`

For each map, these files must be present:

* `<map_name>.graph`
* `<map_name>.pgm`
* `<map_name>.world`
* `<map_name>.yaml`
* `points.inc`
* `vertex.yaml`

## Detailed explanation
### `.graph`

This file contains the graph structure. Each vertex is defined by its position and by its neighbours.

Example:
```
25    # number of vertices
344   # width of the .pgm file in pixels
344   # height of the .pgm file in pixels
0.04  # resolution (m/px) - same as in .yaml file
0     # x offset (m) - same as in .yaml file
0     # y offset (m) - same as in .yaml file

# then follow the vertices definitions

0     # vertex id
19    # x coordinate of the vertex (px)
325   # y coordinate of the vertex (px)
2     # number of neighbours
# follow neighbours
1     # neighbour 1 id
S     # approximate cardinal direction in respect of the vertex (from patrolling_sim)
76    # weight of the edge (usually the distance in pixels)
5     # neighbour 2 id
E
76

...
```

Pixel coordinates of the vertices are converted in meters by the task planner using
the following formula:

```
METERS_X = PX_X * RESOLUTION + OFFSET_X
METERS_Y = PX_Y * RESOLUTION + OFFSET_Y
```

### `.pgm and .yaml`
These files are used by the `map_server` node.

The .pgm file is a grayscale image where each pixel represents either an obstacle or free space.
The .yaml file contains the resolution and origin parameters and other parameters needed by the
simulator to understand the map.

Check out the `map_server` documentation to know more.

### `.world`
This file is used by the Stage simulator to know how to place robots on the map.

Check out the Stage documentation to know more.

Example:
```
# robot and sensor definitions
include "../hokuyo.inc"
include "../crobot.inc"
include "../floorplan.inc"
include "../cpoint.inc"

window( 
  size [ 500 500 1]         # window size in pixels
  rotate [ 0.000 0.000 ]    # map rotation (only visual)
  center [12.0 12.0 ]       # window center point (meters)
  scale 15                  # zoom level
  show_data 0
)

# load an environment bitmap
floorplan (
  size [13.76 13.76  1]   # meters
  pose [6.88 6.88 0 0]    # position of the floorplan origin (the origin is the center of the floorplan)
  bitmap "grid.pgm"
)

include "robots.inc"      # robots initial position
include "points.inc"      # positions of the graph vertices
```

### `points.inc`
This file contains the vertices position expressed in meters.
It's used by the Stage simulator only for display purpose.

The agents and the task planner automatically print on standard output 
the position of the vertices in a format suitable for this file, you only
need to copy and paste from there.

Each line in the file describe a vertex. Example: `cpoint( pose [12.920000 0.840000 0 0] name "point24" color "black")`

### `vertex.yaml`
This file is read by the agents and the task planner and defines which are the pickup and delivery vertices
Example:
```
src_vertex: [7]
dst_vertex: [16,17,18]
```
Currently, only a single pickup vertex is supported.

### `params/initial_poses.txt`
Each row contains the robot's position for a specific configuration, defined by the map name and the number of robots.
Example:
```
[InitialPoses]
...
grid_1: [0.76, 6.92]
grid_2: [0.76, 6.92, 12.92, 6.92]
grid_4: [0.76, 9.96, 0.76, 3.88, 12.92, 9.96, 12.92, 3.88]
grid_6: [0.76, 9.96, 0.76, 6.92, 0.76, 3.88, 12.92, 9.96, 12.92, 6.92, 12.92, 3.88]
```
In this example, there are initial positions for the grid map with 1, 2, 4 or 6 robots.
the positions are defined in this fashion: `[x_1, y_1, x_2, y_2, ..., x_n, y_n]`.
The values are the coordinates of the robots in respect of the origin and are expressed in meters.