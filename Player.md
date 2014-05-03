# Player
- The Player object is in its core a normal [[Entity]], but it has additional attributes as well as several functions you can call. This means all attributes an [[Entity]] has, the Player has also.

---
## Accessing the Player object attributes
- Example:
```lua
-- To print out the playername
d(Player.name)
-- print out the player position table
d(Player.pos)
```


---
## Player Object Functions
- Calling a function of the player object, example:
```lua
-- To get the current Target Entity and print out its name
local mytarget = Player:GetTarget()
if ( mytarget ) then d(mytarget.name) end

-- Using the build in navigation to move towards the mytarget we just got
if ( mytarget) then
   local pos = mytarget.pos
   Player:MoveTo(pos.x,pos.y,pos.z)
end
```

### Player Functions
<dl>
  <dt>Player:GetTarget()</dt>
  <dd>Returns an [[Entity]] of your target, returns 0 if you dont have one.</dd>

  <dt>Player:SetTarget(EntityID)</dt>
  <dd>Selects the Entity by its ID. Returns (boolean).</dd>

  <dt>Player:Interact(EntityID)</dt>
  <dd>Interacts with the Entity. Returns (boolean).</dd>

  <dt>Player:SetFacing(X,Y,Z)</dt>
  <dd>Turns your Player towards the position X,Y,Z. Returns (boolean).</dd>

  <dt>Player:MoveTo(X,Y,Z,stoppingdistance)</dt>
  <dd>Intelligently navigates the Player towards the position X,Y,Z and stops before reaching that position at **stoppingdistance**. This stoppingdistance argument is optional. This Function uses the navigation mesh to find its path towards the goal.</dd>

```lua
-- Returned Values:
Positive Values:
0 to 9999999: Successfully created a navigation path on the Navmesh towards the goal.
The number returned represents the remaining points along the path.

Negative Values:
-1 to -10: Different errorcodes, a path could not be created towards the goal.
-7: Distance to Goal is smaller than the passed stoppingdistance
-8: No Navmesh loaded / Navmesh is beeing build or not ready yet 
-10: The passed MoveTo coordinates are invalid
```
  
  <dt>Player:Move(MOVEMENTSTATE)</dt>
  <dd>Moves the Player into the direction of <a href="Enumerations#movementstate">MOVEMENTSTATE</a>. This function does NOT use any mesh navigation. Returns (boolean).</dd>
  
  <dt>Player:Jump()</dt>
  <dd>Jump baby!</dd>
 
  <dt>Player:SetMovement(int)</dt>
  <dd>Moves the character in a direction indicated by the arg.</dd>

  <dt>Player:GetMovement()</dt>
  <dd>Returns a lua table with 4 entries: left , right, forward, backward. Each having a value(bool).</dd> 

  <dt>Player:GetMovementState()</dt>
  <dd>Returns movementstate.</dd> 

  <dt>Player:Stop()</dt>
  <dd>Stops the Player from any active movement or navigation. Returns (boolean).</dd>

  <dt>Player:Stop()</dt>
  <dd>Stops the Player from any active movement or navigation. Returns (boolean).</dd>

  <dt>Player:IsMoving()</dt>
  <dd>If the Player is currently moving in any direction. Returns (boolean).</dd>

</dl>