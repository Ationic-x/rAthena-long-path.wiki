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

### Problems
Here we have in truth 2 problems, the mos obvious is we're always calling the path_search method with the same values when we're using unitwalk or npcwalk the method is used with flag 0 and CELL_CHKNOPASS so the behaviour is always the same.

The other problems is more related with this function 'unit_walktoxy_sub(bl)', this function is really similar to this one so at the end we're doing a A* search 2 times, an unnecessary waste of resources.

### Conclusions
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

```c++
unit_walktoxy_sub(struct block_list *bl)
```
This function receive a block_list, is the struct with all the values stored of the unit (where to walk, walkpath_data...).

```c++
if( !path_search(&wpd,bl->m,bl->x,bl->y,ud->to_x,ud->to_y,ud->state.walk_easy,CELL_CHKNOPASS) )
	return 0;
```
Firstly is checked if have a valid path

```c++
#ifdef OFFICIAL_WALKPATH
	if( bl->type != BL_NPC // If type is a NPC, please disregard.
		&& wpd.path_len > 14 // Official number of walkable cells is 14 if and only if there is an obstacle between. [malufett]
		&& !path_search_long(nullptr, bl->m, bl->x, bl->y, ud->to_x, ud->to_y, CELL_CHKNOPASS) ) // Check if there is an obstacle between
			return 0;
#endif
```
If isn't a npc can't walk more than 14 cells with obstacles, you need to manually avoid the obstacle with close steps.

```c++
if (ud->target_to && ud->chaserange>1) {
	// Generally speaking, the walk path is already to an adjacent tile
	// so we only need to shorten the path if the range is greater than 1.
	// Trim the last part of the path to account for range,
	// but always move at least one cell when requested to move.
	for (i = (ud->chaserange*10)-10; i > 0 && ud->walkpath.path_len>1;) {
		ud->walkpath.path_len--;
		enum directions dir = ud->walkpath.path[ud->walkpath.path_len];
		if (direction_diagonal(dir) && bl->type != BL_MOB)
			i -= MOVE_COST * 2; //When chasing, units will target a diamond-shaped area in range [Playtester]
		else
			i -= MOVE_COST;
		ud->to_x -= dirx[dir];
		ud->to_y -= diry[dir];
	}
}
```
This method is only used to calculate the end coordinates if is chasing a target, so currently we're not going to explain how works.

```c++
if (bl->type == BL_PC) {
	map_session_data *sd = BL_CAST(BL_PC, bl);

	sd->head_dir = DIR_NORTH;
	clif_walkok(*sd);
}
```
Notify client side that the unit is walking or is going to walk.

```c++
#if PACKETVER >= 20170726
	// If this is a walking NPC and it will use a player sprite
	else if( bl->type == BL_NPC && pcdb_checkid( status_get_viewdata( bl )->class_ ) ){
		// Respawn the NPC as player unit
		unit_refresh( bl, true );
	}
#endif
```
Last versions to notify client when you're using a NPC with a player sprite needs to do refresh her values.

```c++
clif_move( *ud );

if(ud->walkpath.path_pos>=ud->walkpath.path_len)
	i = -1;
else if( direction_diagonal( ud->walkpath.path[ud->walkpath.path_pos] ) )
	i = status_get_speed(bl)*MOVE_DIAGONAL_COST/MOVE_COST;
else
	i = status_get_speed(bl);
if( i > 0 ){
	if( ud->walktimer != INVALID_TIMER ){
		delete_timer( ud->walktimer, unit_walktoxy_timer );
		ud->walktimer = INVALID_TIMER;
	}
	ud->walktimer = add_timer(gettick()+i,unit_walktoxy_timer,bl->id,i);
}
```
This code is used to update the walk of the character.
At the beggining is checked if the index of the walkpath is bigger than the size of the path, if this is true 'i' is changed to -1.

If not the 'i' get the speed of the character, varies if it is diagonal or not.

After that if the character have speed '> 0', her timer is change to 'INVALID_TIMMER', if have yet a 'INVALID_TIMER' (the common case) is added a 'unit_walktoxy_timer'.

### Problems
The only problem is the same as the method above, is using functions and methodologies that was already used in 'unit_walktoxy'.

### Conclusions
We need to make this method the more general possible, and only make modular stuff that can truly change the behaviour of this code without repeating functions.

This could be a bit hard because modify or delete things that have a really important impact like walk make it very sensitive (add things is easier but worse in long terms).

## TIMER_FUNC(unit_walktoxy_timer)
This function is a static method used to check the timer, is one of the few methods that is update with the server, in this case is reading a timer specifically called 'unit_walktoxy_timer' so the behaviour is a bit obvious, every tick is checking the walk of the unit.

The beggining of the code is just checking that all is working correctly, avoid enter the method if the method don't fitch, change the timer of the unit, reset value, and avoid walk to impossible directions.

The most interesting methods would be the following.

```c++
switch(bl->type) { // avoid useless cast, we can only be 1 type
	case BL_PC: sd = BL_CAST(BL_PC, bl); break;
	case BL_MOB:
		md = BL_CAST(BL_MOB, bl);

		if (status_has_mode(&md->status,MD_STATUSIMMUNE))
			icewall_walk_block = battle_config.boss_icewall_walk_block;
		else
			icewall_walk_block = battle_config.mob_icewall_walk_block;
		break;
	case BL_NPC: nd = BL_CAST(BL_NPC, bl); break;
}
```
This method check the following.
If the unit is a player is updated the map session data.
If the unit is a monster is updated the mob data, also checks if her walk is blocked by a icewall.
If the unit is a npc is updated npc data.

```c++
//Monsters will walk into an icewall from the west and south if they already started walking
if(map_getcell(bl->m,x+dx,y+dy,CELL_CHKNOPASS) 
	&& (icewall_walk_block == 0 || dx < 0 || dy < 0 || !map_getcell(bl->m,x+dx,y+dy,CELL_CHKICEWALL)))
	return unit_walktoxy_sub(bl);

//Monsters can only leave icewalls to the west and south
//But if movement fails more than icewall_walk_block times, they can ignore this rule
if(md && !ud->state.force_walk && md->walktoxy_fail_count < icewall_walk_block && map_getcell(bl->m,x,y,CELL_CHKICEWALL) && (dx > 0 || dy > 0)) {
	//Needs to be done here so that rudeattack skills are invoked
	md->walktoxy_fail_count++;
	clif_fixpos( *bl );
	// Monsters in this situation will unlock target and then attempt an idle skill
	// When they start chasing again, they will check for a chase skill before returning here
	mob_unlocktarget(md, tick);
	if (DIFF_TICK(tick, md->last_skillcheck) >= MOB_SKILL_INTERVAL)
		mobskill_use(md, tick, -1);
	return 0;
}
```
This method is used to make the behaviour and calculations when the monster is inside a Ice Wall, currently we're not focusing in this, but could be interesting to take in consideration for futures mods.

```c++
if (bl->x == ud->to_x && bl->y == ud->to_y) {
```
All the methods below is used when character reach her goal.

```c++
#if PACKETVER >= 20170726
	// If this was a walking NPC and it used a player sprite
	if( bl->type == BL_NPC && pcdb_checkid( status_get_viewdata( bl )->class_ ) ){
		// Respawn the NPC as NPC unit
		unit_refresh( bl, false );
	}
#endif
```
Same at unit_walktoxy_sub, is needed to refresh value when you're using a NPC with a player sprite.

```c++
// Remove any possible escape states present for mobs once they stopped moving.
if (md != nullptr) {
	md->state.can_escape = 0;
}

ud->state.force_walk = false;

if (ud->walk_done_event[0]){
	char walk_done_event[EVENT_NAME_LENGTH];

	// Copying is required in case someone uses unitwalkto inside the event code
	safestrncpy(walk_done_event, ud->walk_done_event, EVENT_NAME_LENGTH);

	//Clear the event
	ud->walk_done_event[0] = 0;

	ud->state.walk_script = true;

	// Execute the event
	npc_event_do_id(walk_done_event,bl->id);

	ud->state.walk_script = false;

	// Check if the unit was killed
	if( status_isdead(bl) ){
		struct mob_data* md = BL_CAST(BL_MOB, bl);

		if( md && !md->spawn ){
			unit_free(bl, CLR_OUTSIGHT);
		}

		return 0;
	}

}
```
The first part is used to remove all the walk values.
Meanwhile the second part is used to trigger a event when the walk is done, like a message or other stuff.


At this point the code don't trigger when you reach the goal.
```c++
switch(bl->type) {
	case BL_PC:
		if( !sd->npc_ontouch_.empty() )
			npc_touchnext_areanpc(sd,false);
		if(map_getcell(bl->m,x,y,CELL_CHKNPC)) {
			npc_touch_area_allnpc(sd,bl->m,x,y);
			if (bl->prev == nullptr) // Script could have warped char, abort remaining of the function.
				return 0;
		} else
			sd->areanpc.clear();
		pc_cell_basilica(sd);
		break;
```
This method check if you're a player, and check if you're touching a npc, that allow trigger OnTouch events of npc scripts.
Also between steps is remove or added the basilisca effect, if step on it.

```c++
switch(bl->type) {
	case BL_MOB:
		//Movement was successful, reset walktoxy_fail_count
		md->walktoxy_fail_count = 0;
		if( map_getcell(bl->m,x,y,CELL_CHKNPC) ) {
			if( npc_touch_areanpc2(md) )
				return 0; // Warped
		} else
			md->areanpc_id = 0;
		if (md->min_chase > md->db->range3)
			md->min_chase--;
		// Walk skills are triggered regardless of target due to the idle-walk mob state.
		// But avoid triggering on stop-walk calls.
		// Monsters use walk/chase skills every second, but we only get here every "speed" ms
		// To make sure we check one skill per second on average, we substract half the speed as ms
		if(!ud->state.force_walk && tid != INVALID_TIMER &&
			DIFF_TICK(tick, md->last_skillcheck) > MOB_SKILL_INTERVAL - md->status.speed / 2 &&
			DIFF_TICK(tick, md->last_thinktime) > 0 &&
			map[bl->m].users > 0 &&
			mobskill_use(md, tick, -1)) {
			if (!(ud->skill_id == NPC_SELFDESTRUCTION && ud->skilltimer != INVALID_TIMER)
				&& ud->skill_id != NPC_EMOTION && ud->skill_id != NPC_EMOTION_ON //NPC_EMOTION doesn't make the monster stop
				&& md->state.skillstate != MSS_WALK) //Walk skills are supposed to be used while walking
			{ // Skill used, abort walking
				// Fix position as walk has been cancelled.
				clif_fixpos( *bl );
				return 0;
			}
			// Resend walk packet for proper Self Destruction display.
			clif_move( *ud );
		}
		break;
```
If the unit is a mob is checked if the mob are in a OnTouch area or warp area to moves.
If not the area npc is reset to 0, after that if is chasing is calculated the distance.

The last part is used to reset the walk of the mob or make still walking, depending if is using specific skills, emojis or have some kind of timer.

```c++
switch(bl->type) {
	case BL_NPC:
		if (nd->is_invisible)
			break;

		int xs = -1, ys = -1;
		switch (nd->subtype) {
		case NPCTYPE_SCRIPT:
			xs = nd->u.scr.xs;
			ys = nd->u.scr.ys;
			break;
		case NPCTYPE_WARP:
			xs = nd->u.warp.xs;
			ys = nd->u.warp.ys;
			break;
		}
		if (xs > -1 && ys > -1)
			map_foreachinmap(unit_walktoxy_ontouch, nd->bl.m, BL_PC, nd);
		break;
}
```
And the last case if unit is npc, this just avoid enter if the npc is invisible, also if is a script or a warp don't walk is teleported or moved, meanwhile the last part just reset the ontouch area every steps to be updated with the position of the npc.

```c++
//If stepaction is set then we remembered a client request that should be executed on the next step
if (ud->stepaction && ud->target_to) {
	//Delete old stepaction even if not executed yet, the latest command is what counts
	if(ud->steptimer != INVALID_TIMER) {
		delete_timer(ud->steptimer, unit_step_timer);
		ud->steptimer = INVALID_TIMER;
	}
	//Delay stepactions by half a step (so they are executed at full step)
	if( direction_diagonal( ud->walkpath.path[ud->walkpath.path_pos] ) )
		speed = status_get_speed(bl)*MOVE_DIAGONAL_COST/MOVE_COST/2;
	else
		speed = status_get_speed(bl)/2;
	ud->steptimer = add_timer(tick+speed, unit_step_timer, bl->id, 0);
}

if(ud->state.change_walk_target) {
	if(unit_walktoxy_sub(bl)) {
		return 1;	
	} else {
		clif_fixpos( *bl );
		return 0;
	}
}
```
This code is mainly used to recalculated the movement or to chain a action after the walk.

```c++
ud->walkpath.path_pos++;

if(ud->walkpath.path_pos >= ud->walkpath.path_len)
	speed = -1;
```
This parts is used to calculate step by step, if you reach the end of the path is forced to stop the unit.

```c++
else if( direction_diagonal( ud->walkpath.path[ud->walkpath.path_pos] ) )
	speed = status_get_speed(bl)*MOVE_DIAGONAL_COST/MOVE_COST;
else
	speed = status_get_speed(bl);

if(speed > 0) {
	// For some reason sometimes the walk timer is not empty here
	// TODO: Need to check why (e.g. when the monster spams NPC_RUN)
	if (ud->walktimer != INVALID_TIMER) {
		delete_timer(ud->walktimer, unit_walktoxy_timer);
		ud->walktimer = INVALID_TIMER;
	}
	ud->walktimer = add_timer(tick+speed,unit_walktoxy_timer,id,speed);
	if( md && DIFF_TICK(tick,md->dmgtick) < 3000 ) // Not required not damaged recently
		clif_move( *ud );
}
```
If the character can move her speed is raised to the distance between the cells (diagonal have higher speed), if the speed is greater than 0 the walk values are updated.

```c++
else if(ud->state.running) { // Keep trying to run.
	if (!(unit_run(bl, nullptr, SC_RUN) || unit_run(bl, sd, SC_WUGDASH)) )
		ud->state.running = 0;
} else if (!ud->stepaction && ud->target_to) {
	// Update target trajectory.
	struct block_list *tbl = map_id2bl(ud->target_to);
	if (!tbl || !status_check_visibility(bl, tbl)) { // Cancel chase.
		ud->to_x = bl->x;
		ud->to_y = bl->y;

		if (tbl && bl->type == BL_MOB && mob_warpchase((TBL_MOB*)bl, tbl) )
			return 0;

		ud->target_to = 0;

		return 0;
	}
	if (tbl->m == bl->m && check_distance_bl(bl, tbl, ud->chaserange)) { // Reached destination.
		if (ud->state.attack_continue) {
			// Aegis uses one before every attack, we should
			// only need this one for syncing purposes. [Skotlex]
			ud->target_to = 0;
			clif_fixpos( *bl );
			unit_attack(bl, tbl->id, ud->state.attack_continue);
		}
	} else { // Update chase-path
		unit_walktobl(bl, tbl, ud->chaserange, ud->state.walk_easy|(ud->state.attack_continue?2:0));

		return 0;
	}
}
```
This two methods are used when speed is not greater than 0 but the first one is when the unit is running (taekwon skill runn or ranger skill warg dash) check if still running and updated her values.

Meanwhile the second one is used in chase cases, including attack chase and other stuff.

```c++
else { // Stopped walking. Update to_x and to_y to current location [Skotlex]
	ud->to_x = bl->x;
	ud->to_y = bl->y;

	if (bl->type != BL_NPC	// walking npc ignores cell stack limit
		&& !ud->state.ignore_cell_stack_limit
		&& battle_config.official_cell_stack_limit > 0
		&& map_count_oncell(bl->m, x, y, BL_CHAR|BL_NPC, 1) > battle_config.official_cell_stack_limit) {
		//Walked on occupied cell, call unit_walktoxy again
		if(ud->steptimer != INVALID_TIMER) {
			//Execute step timer on next step instead
			delete_timer(ud->steptimer, unit_step_timer);
			ud->steptimer = INVALID_TIMER;
		}
		return unit_walktoxy(bl, x, y, 8);
	}
```
The last part is used when the unit reach the goal, update goal coordinates as unit position, also is redefined the last position that take the unit (if isn't a npc) moving to a close cell of an occupied cell, avoiding stack player or mobs in the same cell.

### Problems
The truth is that the timer is a bit long and complex so need a better research from my side, welp more than complex is more like that do a lot small stuff, so need a better research to improve possible errors, time update and other stuff.
### Conclusions
This timer can be used to update the server side and also client, if we wan't to do complex walks, so is very helpful in things like long walk path.