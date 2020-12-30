# Create Item:

1. New Script for Scripable Object (like InventoryArmor)

2. In Inventory.cs
* create public InventroryXXX currentXXX field
* add new case to public void equip
* add itemType to calcDefense()/calcCritChance()/CalcSpellDmg()

3. Create new Scriptable Object InventoryXXX
* Add an free ID in the right range (See it und Item System -> Open Item Editor)
* Add OnClickEvent SwapITEM to the Scriptable Object
* Drag the Scriptable Object into the OnClick

4. New InventorySlot (duplicate one in InventoryCanvas->InventoryPanel)
* bring to right position
* set new InventoryImage

5. In InventoryManager.cs
* new InventorySlot xxxSlot
* new Sprite xxxSlotSprit -> When no Item is on that slot yet
* add new ItemType to MakeGearSlots()
* add new ItemType to ClearInventorySlots()


6. in ScriptableObjectPersistence.cs
* resetInventory() set ItemType to null

7. Give InventoryPanel new Slot (in Unity)
* ItemSprite -> Select the prefered SlotSprite
* ItemSlot -> Drag the new created slot into it

8. Override InventoryCanvas to all scenes

9. Add to DefenseValueTextManager.cs / DamageValueTextManager.cs / RangeDamageValueTextManager.cs / SpellDamageValueTextManager.cs

* Incase of SpellDMG to SpellDamageValueTextManager.cs



Optional:
Create Chest with new item + bool-Safe-value(Scriptable Object)

