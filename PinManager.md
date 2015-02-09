# PinList
- The PinList is a lua metatable.
- The PinList returns a lua table, where the value of each entry is an object of type <a href="Pin">PIN</a>.
- All list indices start at 1
- Global constants of the form X_Y_Z can be found at http://wiki.esoui.com/Constant_Values
---
### Pin Table Attributes
- Each Pin has 3 parameters which differ based on pin type
- For example, for Quest Pins the parameters are journalindex, stepindex, conditionindex
- Attributes will be added for params of each Pin type over the coming weeks/months

<dl>
  <dt>type</dt>
  <dd>Returns Pin type (number) corresponding to global constant MAP_PIN_TYPE_ </dd>

  <dt>pos</dt>
  <dd>Returns a (table) containing the (x,y,z) position of the Pin.</dd>

  <dt>journalindex</dt>
  <dd>Returns Pin journal index (number) for Quest Pins.</dd>

  <dt>stepindex</dt>
  <dd>Returns Pin step index (number) for Quest Pins.</dd>

  <dt>conditionindex</dt>
  <dd>Returns Pin condition index (number) for Quest Pins.</dd>
</dl>
---


## Accessing the PinList
- The PinList can be called with several **filters**, seperated by comma, which can be combined to get the entity(-ies) wanted. Make sure you use a combination of filters which can logically combined.
- Example:
```lua
local pl = PinList("nearest,onmesh,type="..tostring(g("MAP_PIN_TYPE_QUEST_OFFER")))
if ( pl ) then
   local p = pl[1]
   if(ValidTable(p)) then
      -- the 'd' command is a global command for printing out information into the console
      local pinpos = p.pos
      d("Nearest quest offer at ("..tostring(pinpos.x)..","..tostring(pinpos.y)..","..tostring(pinpos.z)..")")  
   end  
end
```

---

### PinList Filters
<dl>
  <dt>maxdistance=number</dt>
  <dd>Returns Pins within a distance of "number".</dd>

  <dt>mindistance=number</dt>
  <dd>Returns Pins beyond a distance of "number".</dd>

  <dt>nearest</dt>
  <dd>Returns the closest Pin.</dd>

  <dt>onmesh</dt>
  <dd>Returns Pins which are on the navigation mesh.</dd>

  <dt>type=number</dt>
  <dd>Returns Pins with the global constant MAP_PIN_TYPE_</a> "number"</dd>

  <dt>journalindex=number</dt>
  <dd>Returns Quest pins with journal index "number".</dd>

  <dt>stepindex=number</dt>
  <dd>Returns Quest pins with step index "number".</dd>

  <dt>conditionindex=number</dt>
  <dd>Returns Quest pins with condition index "number".</dd>
</dl>


### PinList Functions
<dl>
  <dt>:GetByIndex(number)</dt>
  <dd>Returns Pin from the global PinList at index "number".</dd>
</dl>

<dl>
  <dt>:HasPin(type,param1,param2,param3)</dt>
  <dd>Scans the global PinList for a Pin of MAP_PIN_TYPE type with param values matching param1, param2, and param3. Returns true if a matching Pin is found and false otherwise.</dd>
</dl>

<dl>
  <dt>:FindPin(type,param1,param2,param3)</dt>
  <dd>Scans the global PinList for a Pin of MAP_PIN_TYPE type with param values matching param1, param2, and param3. Returns the Pin table if the matching Pin is found and nil otherwise.</dd>
</dl>

<dl>
  <dt>:GetPinCount()</dt>
  <dd>Returns the global Pin count (number)</dd>
</dl>
</dl>
