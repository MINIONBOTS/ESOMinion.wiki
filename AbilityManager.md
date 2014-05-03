# AbilityManager
- The AbilityManager is a lua metatable.
- The AbilityManager returns a lua table, where the index of each entry represents the **ActionID** (aka. SpellID or SkillID) and the value is an object of type <a href="Ability">Ability</a>.

---
## Accessing the AbilityManager
```lua
local al = AbilityList("")
if ( al ) then
   local i,action = next(al)
   while (i~=nil and action ~=nil) do
      -- the 'd' command is a global command for printing out information into the console
      d("ActionID: ".. tostring(action.id).. " ActionName: "..tostring(action.name))  
      local i,e = next(al,i)  
   end  
end
```

---
### ActionList Functions
- The ActionList has several functions that can be used to make your life easier ;).
- Example usage:
```lua
local action = ActionList:Get(ActionID)
if ( action ) then   
   d("ActionID: ".. tostring(action.id).. " ActionName : "..tostring(action.name))  
end
```

<dl>
  <dt>:Get(abilityid)</dt>
  <dd>Returns the Ability from the ActionList with the abilityid.</dd>
  
  <dt>:GetByIndex(number)</dt>
  <dd>Returns the Ability from the ActionList which is at index "number".</dd>

  <dt>:Cast(abilityID,TargetID)</dt>
  <dd>Casts the Action which has the abilityID onto the Entity with the TargetID.</dd>

  <dt>:CanCast(abilityID,TargetID)</dt>
  <dd>Checks if the Action with the abilityID can be Cast onto the Entity with TargetID. returns bool</dd>
</dl>