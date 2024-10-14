This part of the wiki try to understand in deep how Path.cpp files works currently in rAthena.

# Introduction
The following file contains mainly all the logic to define if a path is valid or not and store it to have a record on the server of the location of all the stuffs that need a path calculation(npc, enemies, spells...), important, the calculations and movements are replicated and performed on the client, the server only synchronizes data.

So path needs to be similar to the client's logic to avoid a desync.

# Code
## path_search
This is probably the function more used in all the walk path stuff so is the more important thing to understand if we want to modify something related to pathfinding.

```C++
bool path_search(struct walkpath_data *wpd, int16 m, int16 x0, int16 y0, int16 x1, int16 y1, int flag, cell_chk cell)
```
The code receives a walkpathdata, a map, the initial coordinates, the goal, a flag, and what kind of cell to check.

In a normal pathfinding like with "unitwalkto" or "npcwalkto" the walkpathdata is empty, the flag is 0 (1 used to make a easy walkpath instead A* and 2 when we want to search a shootable path (usually)), and the cell checked usually is unwalkable cells.

With that the code is shorter.

```C++
int i, x, y, dx = 0, dy = 0;
struct map_data *mapdata = map_getmapdata(m);
struct walkpath_data s_wpd;
. . .
```
Firstly of all the code initialize some vairables and check that all the values are correct, after that we jump to the important stuff.

```c++
struct path_node tp[MAX_WALKPATH * MAX_WALKPATH];
struct path_node *current, *it;
int xs = mapdata->xs - 1;
int ys = mapdata->ys - 1;
int len = 0;
int j;
```

We define the path lenght and the values that we're going to search.
tp is the all possible nodes in a box of 32*32.

The nodes using the classic A* values.
A parente reference, the coordinates, the g cost, and f cost using mahattan, and the flag open or close (you can research on internet about A*).

Also is initialized two nodes the current and it, one is like the current defined node and the other is more like in which one we're iterating.

Also we get the map size -1.

```C++
BHEAP_RESET(g_open_set);

memset(tp, 0, sizeof(tp));

// Start node
i = calc_index(x0, y0);
tp[i].parent = nullptr;
tp[i].x      = x0;
tp[i].y      = y0;
tp[i].g_cost = 0;
tp[i].f_cost = heuristic(x0, y0, x1, y1);
tp[i].flag   = SET_OPEN;

heap_push_node(&g_open_set, &tp[i]);
```
After that is initialized all the values and we defined the value 0, also is stored in the heap the nodes so is very optimal this part.

```C++
current = BHEAP_PEEK(g_open_set); // Look for the lowest f_cost node in the 'open' set
BHEAP_POP2(g_open_set, NODE_MINTOPCMP); // Remove it from 'open' set
```
With all the things we enter in the classic loop of a A* algorithm, first we get the one with lower f cost in the open list, we use that node value as current and is changed as closed (also removed from open list), after continue is checked if the current node is the goal if true we can go out the loop.

```c++
if (y < ys && !map_getcellp(mapdata, x, y+1, cell)) allowed_dirs |= PATH_DIR_NORTH;
if (y >  0 && !map_getcellp(mapdata, x, y-1, cell)) allowed_dirs |= PATH_DIR_SOUTH;
if (x < xs && !map_getcellp(mapdata, x+1, y, cell)) allowed_dirs |= PATH_DIR_EAST;
if (x >  0 && !map_getcellp(mapdata, x-1, y, cell)) allowed_dirs |= PATH_DIR_WEST;
```
If not we add the following binaries deppending of the valid cells 0001 valid north cell, 0010 valid south cell, 0100 valid east cell, 1000 valid west cell (1111 all the cells are valid).

```c++
#define chk_dir(d) ((allowed_dirs & (d)) == (d))
	// Process neighbors of current node
	if (chk_dir(PATH_DIR_SOUTH|PATH_DIR_EAST) && !map_getcellp(mapdata, x+1, y-1, cell))
		e += add_path(&g_open_set, tp, x+1, y-1, g_cost + MOVE_DIAGONAL_COST, current, heuristic(x+1, y-1, x1, y1)); // (x+1, y-1) 5
	if (chk_dir(PATH_DIR_EAST))
		e += add_path(&g_open_set, tp, x+1, y, g_cost + MOVE_COST, current, heuristic(x+1, y, x1, y1)); // (x+1, y) 6
...
			
```
With that we can know if we can walk to that cell, and after that is calculated the node adding the parent, f cost, g cost... This loop only end if e have more one or more errors or we reach the goal.

```
enum directions : int8 {
	DIR_CENTER = -1,
	DIR_NORTH = 0,
	DIR_NORTHWEST = 1,
	DIR_WEST = 2,
	DIR_SOUTHWEST = 3,
	DIR_SOUTH = 4,
	DIR_SOUTHEAST = 5,
	DIR_EAST = 6,
	DIR_NORTHEAST = 7,
	DIR_MAX
};
```
If we reach the goal the wpd is update receiving as value the directions, so the player position is calculated adding and subtracting this values.

### Problems
Max_WALKPATH, Using a enum or constant value is fine when we want always the same behaviour, but If we want to calculate short and long paths make the tp of fixed size (32x32) directly is disabling a lot new paths.

WPD, the way is used is fine to have constantly the current position of a unit, can be in the original position -1 in the X coordinate, and after +1 in the Y coordinate, so at the end you work with smaller values, but if you want to make a more complex system with that values you hardly calc all the stuff, especially because you're storing a really big array, a map of 255x255 is an array of +60K vs 32x32 1024 (huge difference), work with really big array or list usually tends to give problems.

### Conclusions
We need a more dynamic method, maybe is not necessary remove the current methods but add more variants that allow more functionalities depending of the need.

## add_path
This method is used to update the A* algorithm, the logic inside is perfect but the true problem is the following code (used inside add_path).

```c++
int i = calc_index(x, y);
```

## calc_index
The following function is used to get the index of the current cell receiving the X and Y coordinate.

```c++
#define calc_index(x,y) (((x)+(y)*MAX_WALKPATH) & (MAX_WALKPATH*MAX_WALKPATH-1))
```

The code is really use to understand, we have the 32x32 size map we reduce her value to -1 (32x32 is a power of 2), so we can only get values between 1024 and 0 (excluding 1024 and 0), meanwhile the X+Y*32 is to get the index value.

This is bettwe with a example, we're going to use a simplified version with a map of 4x4.
```
4 = 100
4x4 = 16 = 1000
16 - 1 = 15 = 111

Map
0,8 1,8 2,8 3,8 4,8 5,8 6,8 7,8 8,8
0,7 1,7 2,7 3,7 4,7 5,7 6,7 7,7 8,7
0,6 1,6 2,6 3,6 4,6 5,6 6,6 7,6 8,6
0,5 1,5 2,5 3,5 4,5 5,5 6,5 7,5 8,5
0,4 1,4 2,4 3,4 4,4 5,4 6,4 7,4 8,4
0,3 1,3 2,3 3,3 4,3 5,3 6,3 7,3 8,3
0,2 1,2 2,2 3,2 4,2 5,2 6,2 7,2 8,2
0,1 1,1 2,1 3,1 4,1 5,1 6,1 7,1 8,1
0,0 1,0 2,0 3,0 4,0 5,0 6,0 7,0 8,0

If we convert this map as index 4x4 pathfinding this happen.

Index map 4x4
00 01 02 03 04 05 06 07 08
12 13 14 15 00 01 02 03 04
08 09 10 11 12 13 14 15 00
04 05 06 07 08 09 10 11 12
00 01 02 03 04 05 06 07 08
12 13 14 15 00 01 02 03 04
08 09 10 11 12 13 14 15 00
04 05 06 07 08 09 10 11 12
00 01 02 03 04 05 06 07 08

If we're in the coordinates 3,4 we have the following maps

Map
            3,8
        2,7 3,7 4,7
    1,6 2,6 3,6 4,6 5,6
0,5 1,5 2,5 3,5 4,5 5,5 6,5
0,4 1,4 2,4 3,4 4,4 5,4 6,4 7,4
0,3 1,3 2,3 3,3 4,3 5,3 6,3
    1,2 2,2 3,2 4,2 5,2
        2,1 3,1 4,1
            3,0

Index
         03
      14 15 00
   09 10 11 12 13
04 05 06 07 08 09 10
00 01 02 03 04 05 06 07
12 13 14 15 00 01 02
   09 10 11 12 13
      06 07 08
         03


With that we can see if we walk 4 cell starting from the center never is going to be repeated a index.
The math reason is easy, from left to right is easy have different number is +1 or -1, 
meanwhile up and down is +4 or -4, all with something similar to % 16 
so always the unit will walk 4 cell up or down to make a full cycle 4x4 = 16. 
```
### Problems
The biggest problem of this function is if we want a dynamic syze always need a power of 2.
|Decimal| Binary| Binary -1|
|---|---------|----------|
|02 |0000 0001| 0000 0000|
|04 |0000 0010| 0000 0001|
|08 |0000 0100| 0000 0011|
|16 |0000 1000| 0000 0111|
|32 |0001 0000| 0000 1111|
|64 |0010 0000| 0001 1111|

Also have the same problem of search path, is using a const or enum so we can make biggers walkpath than 32.

### Conclusions
We need a more dynamic value, that means the method calc_index and add_path need more parameters, could be also changed the method with something like 
`(x + y * XS) % (XS * YS)` XS and YS = map X and Y size, but probably is better have bigger numbers using bitwise insead of use module in terms of performance.

## walkpath_data
This struct is responsible for store all the information after doing a path_search, is the only data that store our unit (unit.hpp).
```C++
struct walkpath_data {
	unsigned char path_len,path_pos;
	enum directions path[MAX_WALKPATH];
};
```
### Problems
The biggest problem of this struct is that was thinking to have the less consume using the same behaviour of the client, by this I mean that we are limited to operating on 32 cells and not doing anything with custom or more complex paths that we calculate.
### Conclusions
We need to add more struct to have more custom paths with her own behaviour, someone could ask '¿why not all in a same struct?' and my answer about that is because is not optimal, we really want in the most cases the normal or client behaviour to avoid a big memory consume and just use customs paths in specific cases.