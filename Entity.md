# Entity
- The Entity is the central game-object (often called UNIT too). Entities are returned by the EntityList or by some functions like Player:GetTarget().
- The Entity object is a lua table itself and has several entries itself.

---
## Accessing an Entity
- Here we are calling the [[EntityList]] to give us the nearest object on the mesh within a maxdistance of 20 which we can attack. The 'd' - debug print into the console the ID of that Entity as well as the whole table with all attributes. 
- Example:
```lua
local el = EntityList("nearest,onmesh,attackable,maxdistance=20")
if ( el ) then
   local i,e = next(el)
   if (i~=nil and e~=nil) then
      -- the 'd' command is a global command for printing out information into the console
      d("EntityID: ".. tostring(i).. " Entity : "..tostring(e))
   end  
end
```
- The returned Entity **e** is a lua table and the **i** is the EntityID.
- The Entity attributes can be accessed like this:
```lua
-- the 'd' command is a global command for printing out information into the console
d(e.hp.percent)
-- returns the health percentage value of this entity 'e'
d(e.targetid)
-- returns the targetID of this 'e'
d(e.distance)
-- returns the distance to this entity 'e'
```

---

### Entity Attributes
<dl>
  <dt>name</dt>
  <dd>Returns Entity Name (string).</dd>

  <dt>id</dt>
  <dd>Returns Entity ID (number).</dd>

  <dt>serverid</dt>
  <dd>Returns Entity serverID (number).</dd>

  <dt>type</dt>
  <dd>Returns Entity <a href="Enumerations#unittype">UNIT_TYPE</a>(number).</dd>

  <dt>targetid</dt>
  <dd>Returns the current targetID of the Entity.</dd>

  <dt>contentid</dt>
  <dd>Returns an unique ID for that type of Entity (number).</dd>

  <dt>hp</dt>
  <dd>Returns a lua table which holds health values (table).</dd>
```lua
-- the 'd' command is a global command for printing out information into the console
local hptable = Player.hp
d(hptable.current) -- current Health 
d(hptable.max) -- max Health 
d(hptable.percent) -- Health percent
```
  
  <dt>pos</dt>
  <dd>Returns a lua table which holds the position of that Entity (table).</dd>

```lua
-- the 'd' command is a global command for printing out information into the console
local postable = Player.pos
d(postable.x) -- x position
d(postable.y) -- y position
d(postable.z) -- z position
d(postable.height) -- height of the unit
d(postable.facingangle) -- facing angle of the unit
```
  <dt>distance</dt>
  <dd>Returns (3D) distance to that Entity (number).</dd>

  <dt>pathdistance</dt>
  <dd>Returns path distance measured with the navigationsystem towards that Entity (number).</dd>

  <dt>onmesh</dt>
  <dd>Returns if this Entity is on the currently loaded navmesh (boolean).</dd>

  <dt>onmeshexact</dt>
  <dd>Returns if this Entity is on the currently loaded navmesh (boolean). This is a slightly more precise check</dd>

  <dt>radius</dt>
  <dd>Returns the size / radius of that Entity. (number).</dd>

  <dt>aggro</dt>
  <dd>Returns if Entity is aggro towards the player. (boolean).</dd>

  <dt>aggropercentage</dt>
  <dd>Returns a numeric value 0-100 which represents the amount of aggro the Entity has towards the player. (number).</dd>

  <dt>attackable</dt>
  <dd>Returns if the player can attack this Entity (includes a targetable check already) (boolean).</dd>

  <dt>targetable</dt>
  <dd>Returns if the player can target this Entity (boolean).</dd>

  <dt>killable</dt>
  <dd>Returns if the entity is killable</dd>

  <dt>alive</dt>
  <dd>Returns if the health of that Entity is larger 0 (boolean).</dd>

  <dt>dead</dt>
  <dd>Returns if the health of that Entity is 0 (boolean).</dd>

  <dt>hostile</dt>
  <dd>Returns if the Entity is hostile(boolean).</dd>

  <dt>friendly</dt>
  <dd>Returns if the Entity is friendly(boolean).</dd>

  <dt>incombat</dt>
  <dd>Returns if the Entity is incombat(boolean).</dd>

  <dt>lineofsight</dt>
  <dd>Returns if that Entity is in line of sight to the player (boolean).</dd>

  <dt>class</dt>
  <dd>Returns the classname</dd>

  <dt>interacttype</dt>
  <dd>Returns the interacttype</dd>

  <dt>interactname</dt>
  <dd>Returns the interact name</dd>

  <dt>attitude</dt>
  <dd>Returns the attitude towards the player</dd>

  <dt>isvendor</dt>
  <dd>Returns if the entity is a vendor</dd>

-- I'm too lazy, most are self explaining:
  <dt>isswimming</dt>
  <dt>isghost</dt>
  <dt>isnpc</dt>
  <dt>isswimming</dt>
  <dt>iscritter<dt>
  <dt>isstealthed<dt>
  <dt>iswerewolf<dt>
  <dt>isbossmonster<dt>
  <dt>isfalling<dt>
  <dt>stealthstate<dt>
  <dt>iscasting<dt>
  <dt>ischanneling<dt>

  <dt>castinfo<dt>
  <dd>Returns a lua table containing the current cast information.</dd>
    .starttime
    .endtime
    .abilityid
    .ischanneling
    .name

</dl>