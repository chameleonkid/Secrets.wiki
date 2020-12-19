# How should the vendor work?

When "Interact" with an Vendor you should be able to see both inventorys. (The Vendor right / The player left).
depending on in which inventory the selected slot is it has to to something different.

Maybe there might be a base class which contains the basics, since a stash would also be a nice idea and it could have almost the same logic,
except it wouldnt need money to take something out and you wouldnt get money if you put something in.

The vendor concept could work just like the dialogue and got a trigger, which could be attached to any NPC.

## In PlayerInv:
* When an item is select the description + sellprice should be displayed
* Sell Item TO Vendor
     * Either reduce Numbeberheld by 1 or drop the whole item if its unique in the playerInventory
     * Add the itemcount in the VendorInventory or just add the unique Item
* Refresh both Inventorys
* Add Coins of "itemSellPrice" to Inventory
* Refresh UI Coins
* You cant buy Items if the playerInventory is Full

## In VendorInv:
* When an item is select the description + buyprice should be displayed
* VendorInventory needs to a lot larger, since it should be cappable to hold "all items"
* Buy Item FROM Vendor
     * Either reduce Numbeberheld by 1 or drop the whole item if its unique in the vendorInventory
     * Add the itemcount in the playerInventory or just add the unique Item
* Refresh both Inventorys
* Reduce Coins in playerInventory by "itemBuyPrice"
* Refresh UI Coins
