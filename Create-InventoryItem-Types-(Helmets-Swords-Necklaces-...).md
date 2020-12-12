# Create Item:

1. New Script for Scripable Object (like InventoryArmor)

2. In PlayerInventory.cs
2. 1.           create public InventroryXXX currentXXX field
2. 2.           add new case to public void equip
2. 3.    	add itemType to calcDefense()/calcCritChance()/CalcSpellDmg()

3. Create new Scriptable Object InventoryXXX

4. New InventorySlot (duplicate one in InventoryCanvas->InventoryPanel)
4. 1.         bring to right position
4. 2.         set new InventoryImage

5. In InventoryManager.cs
5. 1. 	new InventorySlot xxxSlot
5. 2.         new Sprite xxxSlotSprit -> When no Item is on that slot yet
5. 3. 	add new ItemType to MakeGearSlots()
5. 4.         add new ItemType to ClearInventorySlots()
5. 5. 	add new ItemType to SetupDescriptionAndButton

6. in GameSaveManager.cs
6. 1. 	resetInventory() set ItemType to null

7. Give InventoryPanel new Slot (in Unity)
7. 1. 	EmtpyItemSprite
7. 2. 	ItemSlot

8. Override InventoryCanvas to all scenes

9. Add OnClickEvent SwapITEM to the Scriptable Object
        Drag the Scriptable Object into the OnClick

Optional:
Create Chest with new item + bool-Safe-value(Scriptable Object)

