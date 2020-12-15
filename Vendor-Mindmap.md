
# Vendor:
## Option 1: BUY -> SwapItemToPlayer() in InventorySlot

1. -> If in Range and "Interactionbutton" is clicked - DONE
	* ->Set Pause (Timescale 0) - DONE
	->Open NEW Playerinventory						OPEN
		-Create Slots + Items						OPEN
	->Open VendorInventory							DONE
		-Create Slots + Items (No CurrentItems/Itemsslots needed)	DONE
		-Create Discription in Windows					OpenIssue -> NullRef I dont know how to set the Manager...
	->OnClick && Item in Vendorinventory && Numbercounts > 0		DONE
		->Add item to playerinventory					DONE
		->decreaseAmount in VendorInventory				DONE?
		->Reduce Coins in playerInventory				Done
		->Refresh both Inventorys					Vendor DONE / Player OPEN				


THOUGHT: Items might be a problem... Since when i buy them from the Vendor i need to decrease the number held to make them 0 which makes them 0 in the playerinventory as well...
Solution: Need Method to remove specific item from inventory. ----> Done.
New Method in Inventory: public void RemoveItem(InventoryItem thisItem)

What if the Vendor has more than 1 item? Like Potions? Cant remove the whole item and need to reduce the amount, but only for vendor...
Solution1: New Variable NumberHeldByVendor??? 
Soultion2: InventoryItems !=Unique will be infinite? You could just buy pots as long as you got money. (Need to make the Slots dont show the numberheld...)




## Option 2: SELL -> SwapItemToVendor() in InventorySlot

