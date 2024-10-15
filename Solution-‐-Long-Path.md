# Introduction
Sometimes when people try to make a npc walk long paths encounter the following problem, the npc directly don't walk still in the same spot and when try to modified "obvious" values like MAX_WALKPATH the way that work is not the expected, this code try to solve this problem.

One thing to have in mind is that the client only process 32 walk cells including the goal and the start cell (so is 30 cell far), so the solution is make an array with jumps of 30 cells, could be done with other methods but this in the half between calcs and memory use.

# Solution
## path.cpp & .hpp
In this file we're going to add all the logic related to create a long path.

### a_algorithm
This function is the same code inside the old "path_search" but in a new method to be more modular, so other functions can call this method.

```c++
static bool a_algorithm(struct path_node *&current, int16 m, int16 x0, int16 y0, int16 x1, int16 y1, int flag, cell_chk cell) {
```
This method receive the same parameters so don't need have very deep explanation about how works or what need.

```c++
// Dynamic size for walkpath
if(flag&16) {
	// Create a perfect square using bigger size
	int max_cell = xs > ys ? xs : ys;

	// Gets the power of 2 closest to the number of cells
	if ((max_cell & (max_cell - 1)) != 0) {
		max_cell--;
		max_cell |= max_cell >> 1;
		max_cell |= max_cell >> 2;
		max_cell |= max_cell >> 4;
		max_cell |= max_cell >> 8; 
		max_cell |= max_cell >> 16;
		max_cell |= max_cell >> 32;
		max_cell |= max_cell >> 64; 
		max_cell |= max_cell >> 128;
		max_cell++;
	}

	size_path = max_cell * max_cell;
	size_index = max_cell;

} else {
	// Classic or normal size of walkpath
	size_path = MAX_WALKPATH * MAX_WALKPATH;
	size_index = MAX_WALKPATH;
}
```
One of the biggest changes is if receive flag 16 is calculated a new size, they way that work is easy just get the map size and check it's power of two more near, that means 30 = 32 (2^5), 33 = 64 (2^6)...

This allow dynamic size for our longpath, but only uses the required size not something really big if the map is small.

```c++
i = calc_index(x0, y0, size_index);

e += add_path(&g_open_set, tp, x+1, y, g_cost + MOVE_COST, current, heuristic(x+1, y, x1, y1), size_index);
```
Also if you have noticed it not only creates the variable size path, but also size index, this is to allow dynamic sizes when you calc the index.

### calc_index & add_path
This two metdhos have been uptaded to be more dynamic, to get the index of flexible maps.

```c++
static int add_path(struct node_heap *heap, struct path_node *tp, int16 x, int16 y, int g_cost, struct path_node *parent, int h_cost, int size)
{
	int i = calc_index(x, y, size);
        . . .
}
```
add_path now need a new element called size, this is to calc the index deppending on the size map.

```c++
#define calc_index(x,y,size) (((x)+(y)*size) & (size*size-1))
```
And now calc_index instead of using MAX_WALKPATH (a const value) now may vary.

### long_path_search
This new method allow to calc long path

```c++
bool long_path_search(struct long_walkpath_data *lpd, int16 m, int16 x0, int16 y0, int16 x1, int16 y1, int flag, cell_chk cell)
```
The way that work is kind similar to search_path, but uses instead wpd (walk_path_data), lpd (long_path_data).

```c++
distance = MAX_WALKPATH;

...

for (it = current; it->parent != nullptr; it = it->parent, len++);
// FIXME: Need a more precise method to know the length of the path
if (current->g_cost / (MAX_WALKPATH - 2) > sizeof(lpd->x))
	return false;

// Recreate path
i = -1;
for (it = current, j = len-1; j >= 0; it = it->parent, j--) {
	// Calculate the Manhattan distance between consecutive path nodes
        distance += abs(it->x - it->parent->x);
        distance += abs(it->y - it->parent->y);

        // If the accumulated distance exceeds 28, store the position in lpd
	if (distance > 28) {
		i++;
		lpd->x[i] = it->x;
		lpd->y[i] = it->y;
		distance = 0;
	}
}

lpd->path_pos = i;
```
The main difference resided in this part.
First of all (need to be improved) is checked that the lenght of lpd is not lower than the current calculated path, the problem of this method is not accurated because we don't have acurrated jump method between cells, cuz diagonal have a higher cost than horizontal or vertical moves.


The second part store every 29 or 30 (to avoid the diagonals go over 31), also first time always enter so we store the goal and start to count from that point.


### .hpp
In the header we define most of the function, but probably one of the most important to explain is the size of the lpd.

```c++
struct long_walkpath_data {
	unsigned char path_pos;
	short x[1024];
	short y[1024];
};
```

Why is decided 1024 instead other number, this is because is calculated one of the worst scenario in a big map using jumps of 30 cells, below explain further.

```c++
^  -> ->
<- <- ^
-> -> ->

This is an example of worst scenario for some people, 3x3 = 9 cells array, but this scenario is an impossible because need obstacles, so the worst real scenario is this.

<- <- <-
XX XX ^
-> -> ->

To put this in numbers is, (Y / 2)[round] * X + (Y / 2)[truncated].
So if we have something even is like 4x4 -> (2) * 2 + (2) = 6 cells walkpath.
Meanwhile if is even 5x5 -> (3) * 2 + (2) = 8 cells walkpath.

So if we talk of a map of 256x256 (one really big map on RO terms (need to research for the biggest map)), the worst case is 128 * 256 + 128 =  32986 vs 65536, dividen by 30 cells jump 1100 vs 2185 a huge difference in size.
```

The rest of things don't need a deeply explanation.

## unit.cpp & .hpp
### unit_walktoxy
In this method we add a exception or if condition that only trigger when is send a flag 16 (1 0000), the rest of the code still as always just a lot parts aren't used if is used the flag 16.

```c++
if (flag&16) {

	long_walkpath_data lpd = { 0 };

	if (!long_path_search(&lpd, bl->m, bl->x, bl->y, x, y, flag&16, CELL_CHKNOPASS))
		return 0;

	// Remplace values with the nearest node of the list
	ud->longpath = lpd;

	x = ud->longpath.x[ud->longpath.path_pos];
	y = ud->longpath.y[ud->longpath.path_pos];
		
	ud->longpath.path_pos--;

	// All this code inside the else is only required if you're using flag
	// (specifically 4 and 2), but unit and npc walk always call this method
	// with flag 0, better avoid call more times the A* algorithm.
}
``` 
The way that works is kind similar to wpd, the difference is when you calculated lpd the x and y is changed for the value the nearest node (the next node in 30 cell from the start), alll the nodes are yet stored in the lpd.

### TIMER_FUNC(unit_walktoxy_timer)
In this function we just add a method that jump to the next node every time we reach the goal.

```c++
if (bl->x == ud->to_x && bl->y == ud->to_y) {
        . . .

	// Clean and return 0 if there aren't more nodes
	if(bl->x == ud->longpath.x[0] && bl->y == ud->longpath.y[0]) {
		ud->longpath = { 0 };
		return 0;
	}

	// Enter in the following block if long path is defined 
	short new_x = ud->longpath.x[ud->longpath.path_pos];
	short new_y = ud->longpath.y[ud->longpath.path_pos];
		
	if( new_x > 0 &&  new_y > 0){
		ud->longpath.path_pos--;	
		
		// Go to the next node
		ud->state.walk_easy = 0;
		ud->to_x = new_x;
		ud->to_y = new_y;
		unit_stop_attack(bl);

		return unit_walktoxy_sub(bl);
	}
}
```
Is really easy, this method just check if you reached the goal if is true first we check if the unit have more node inside the lpd, if is true we advance in the position and is calculated the new "unit_walktoxy_sub", so a new timer is added and the unit walk to the new node.

## script.inc
### npclongwalkto
This method is just a copy of npcwalkto, but only add the new flag 16.

```c++
unit_walktoxy(&nd->bl,x,y,16); // Special flag 16 = long walk
```

# Improves
This is a list of thinks to improve or even fix of the following code.
- Add more general method, we don't want to have 10 copies of the same script.
- Conisder using a new flag, if we're calculating long path we're not calculating normal path don't need reuse the same binary flag.
- Check if at some point this method could cause conflict or errors
- Improve recreate path of long path, currently work but is not 100% precise maybe need to modify a bit a* deppending of the case.