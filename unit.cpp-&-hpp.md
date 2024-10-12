This part of the wiki try to understand in deep how Unit.cpp files works currently in rAthena.

# Introduction
This file have a lot functions that define the behaviour of a unit (npc, enemies, player...), we're going to focus mostly the walk functions used in the pathfinding specifically unitwalk functions and unitwalk timer functions.
# Code
## unit_walktoxy
This is the root of all walk commands like unitwalkto, unitwalk and npcwalkto. 

```C++
int unit_walktoxy( struct block_list *bl, short x, short y, unsigned char flag)
```
When we're using this commands the function receive a flag 0 so we can avoid a lot unnecessary methods.


```C++
walkpath_data wpd = { 0 };

if (!path_search(&wpd, bl->m, bl->x, bl->y, x, y, flag&1, CELL_CHKNOPASS)) // Count walk path cells
		return 0;

if( bl->type != BL_NPC ){
	if( wpd.path_len > battle_config.max_walk_path ){
		return 0;
	}

#ifdef OFFICIAL_WALKPATH
	// Official number of walkable cells is 14 if and only if there is an obstacle between.
	if( wpd.path_len > 14 && !path_search_long( nullptr, bl->m, bl->x, bl->y, x, y, CELL_CHKNOPASS ) ){
		return 0;
	}
#endif
}
```
One of the first thing done is calculate the walk path data and check if is a valid path at same if the you're not moving a NPC the length of the steps cant bet further than the battle_confing lenght, by default is 17 cells (probably this is to avoid walk further than vision range).

If the player are inside 17 cells, is checked if the path between is longer than 14 cell there is no obstacles between, this is a official behaviour you need to do close steps to avoid obstacles (usually the player avoid the obstacle), instead of being calculated how to avoid the obstacle.

```C++
if (flag&4) {
	unit_unattackable(bl);
	unit_stop_attack(bl);

	if(DIFF_TICK(ud->canmove_tick, gettick()) > 0 && DIFF_TICK(ud->canmove_tick, gettick()) < 2000) { // Delay walking command. [Skotlex]
		add_timer(ud->canmove_tick+1, unit_delay_walktoxy_timer, bl->id, (x<<16)|(y&0xFFFF));
		return 1;
	}
}

if(!(flag&2) && (!status_bl_has_mode(bl,MD_CANMOVE) || !unit_can_move(bl)))
		return 0;
```
This part just delay the walk if is used the flag 0010 = 4.<br>
Meanwhile the other checks if we're using the flag 0001 = 2, we can force the walk even if player can't move (like stone curse or freeze).<br>
We're not going to touch on this code so I won't go into it.<br>

```c++
ud->state.walk_easy = flag&1;
ud->to_x = x;
ud->to_y = y;
unit_stop_attack(bl); //Sets target to 0

status_change* sc = status_get_sc(bl);
if (sc && sc->getSCE(SC_CONFUSION)) // Randomize the target position
	map_random_dir(bl, &ud->to_x, &ud->to_y);

...
}
```
After that we can replace the values for new ones, and if we are a player with confunsion in radomized the walk.
The code below is just to change the walk target and teleport a summon to her master, so no need to be explained.

```c++
return unit_walktoxy_sub(bl);
```
Once finished the following function is called

## Problems
Here we have in truth 2 problems, the mos obvious is we're always calling the path_search method with the same values when we're using unitwalk or npcwalk the method is used with flag 0 and CELL_CHKNOPASS so the behaviour is always the same.

The other problems is more related with this function 'unit_walktoxy_sub(bl)', this function is really similar to this one so at the end we're doing a A* search 2 times, an unnecessary waste of resources.

## Conclusions
To the first problem is easy, add more flags or even a second flag that define the path search with that we can call the new methods of our mod.

Meanwhile the second one have two approachs, modify a bit 'unit_walktoxy_sub(bl)', check when is called by 'unit_walktoxy' and avoid doing the same methods like the A* or some checks if is a valid path; the other approach is merge both codes in one and just split the real important methods that we don't want have in the same block.

The main difference between the methods are the following:
```c++
Check closed valid cells
if ((flag&8) && !map_closest_freecell(bl->m, &x, &y, BL_CHAR|BL_NPC, 1)) //This might change x and y
	return 0;

Check if the player are inside 17 cells
if( wpd.path_len > battle_config.max_walk_path ){
	return 0;
}

The timer flag to delay movement and the force walk flag (0010 and 0001).

Randomize the destination coord if confused.
When the walk target is modified by a valid timer.
And the summon recall.
```
## unit_walktoxy_sub
If unit_walktoxy is the root of most walk commands, this function could be considered the root of the most of walk script, even used in others like unitwalktobl.

