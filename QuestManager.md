# QuestManager
- The QuestManager is a lua metatable that exposes functions that return quest data from the client
- Quest data can be returned in the form of primitives or Quest, Step, and Condition metatables
- All list indices start at 1
- Global constants of the form X_Y_Z can be found at [Global Constant Values(http://wiki.esoui.com/Constant_Values)
---
### Quest Table Attributes
<dl>
  <dt>name</dt>
  <dd>Returns Quest Name (string).</dd>

  <dt>id</dt>
  <dd>Returns Quest ID (number).</dd>

  <dt>journalindex</dt>
  <dd>Returns Quest journal index (number).</dd>

  <dt>currentstep</dt>
  <dd>Returns the currently active Quest step index(number).</dd>
 
  <dt>stepcount</dt>
  <dd>Returns the total step count for the Quest (number).</dd>

  <dt>currentcondition</dt>
  <dd>Returns the currently active Quest condition index(number).</dd>
 
  <dt>stepcount</dt>
  <dd>Returns the total condition count for the Quest (number).</dd>
</dl>

---
### QuestStep Table Attributes
<dl>
  <dt>id</dt>
  <dd>Returns QuestStep ID (number).</dd>
</dl>

---
### QuestCondition Table Attributes
<dl>
  <dt>id</dt>
  <dd>Returns QuestCondition ID (number).</dd>

  <dt>type</dt>
  <dd>Returns QuestCondition type (number) corresponding to global constant QUEST_CONDITION_TYPE_ </dd>

  <dt>iscomplete</dt>
  <dd>Returns true if the QuestCondition has been completed and false otherwise (number).</dd>

  <dt>pos</dt>
  <dd>Returns a (table) containing the (x,y,z) position of the QuestCondition.</dd>
</dl>
---
### QuestManager Functions
- Example usage:
```lua
local quest = QuestManager:Get(questID)
if ( quest ) then   
   d("Quest journal index: ".. tostring(quest.journalindex).. " Quest name : "..tostring(quest.name))  
end
```

<dl>
  <dt>:Get(questid)</dt>
  <dd>Returns the Quest (table) matching the questid.</dd>
  
  <dt>:GetByIndex(number)</dt>
  <dd>Returns the Quest (table) which is at index "number" in the journal.</dd>

  <dt>:HasQuest(questid)</dt>
  <dd>Returns true if the Quest matching questid is in the journal and false otherwise.</dd>

  <dt>:HaCompletedQuest(questid)</dt>
  <dd>Returns true if the Quest matching questid has already been completed and false otherwise.</dd>

  <dt>:GetQuestId(journalindex)</dt>
  <dd>Returns the questid (number) for the Quest at "journalindex".</dd>

  <dt>:GetQuestJournalIndex(questid)</dt>
  <dd>Returns the journalindex (number) for the Quest matching "questid".</dd>

  <dt>:GetQuestStep(journalindex, stepindex)</dt>
  <dd>Returns the QuestStep (table) for QuestStep "stepindex" for the Quest at "journalindex" .</dd>

  <dt>:GetQuestCondition(journalindex, stepindex, conditionindex)</dt>
  <dd>Returns the QuestCondition (table) for QuestCondition "conditionindex" and QuestStep "stepindex" for the Quest at "journalindex" .</dd>

  <dt>:GetNearestQuestCondition()</dt>
  <dd>Returns a (table) containing journalindex, stepindex, conditionindex for the nearest incomplete quest condition .</dd>
</dl>