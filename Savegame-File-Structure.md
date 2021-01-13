First of all we need to open our save game in a hex editor  
I'd recommend working with Hex Workshop since it supports bookmarks, which make the life a lot easier.  
You will get something like this. 

![hex](https://returnnull.de/images/wiki/hex.png)

The first 4 bytes are not known yet what the stand for also the byte at 0x000C seems like to have no function   
at the moment since it has always the value of 0x42. Looking for 0x42 at 0x000C is probaby a good method to   
verify if a file is a proper save game file.  

![not known](https://returnnull.de/images/wiki/hex2.png)  

The structure:  
>//The first 17 Bytes also change the apperance on the loading screen 

Position	| 	Length (in bytes)	| 	Type	| 	Name	| 	Comment
------------ 	| 	------------ 	| 	------------ 	| 	------------ 	| 	------------ 
0x00000000	| 	00000004	| 	???	| 	idk	| 	 
0x00000004	| 	00000004	| 	Int32	| 	hat	| 	 
0x00000008	| 	00000004	| 	Int32	| 	facegear	| 	 
0x0000000C	| 	00000001	| 	???	| 	???	| 	 
0x0000000D	| 	00000004	| 	Int32	| 	hair	| 	 
0x00000011	| 	00000004	| 	Int32	| 	weapon	| 	 
0x00000015	| 	00000004	| 	Int32	| 	shield	| 	 
0x00000019	| 	00000004	| 	Int32	| 	armor	| 	 
0x0000001D	| 	00000004	| 	Int32	| 	shoes	| 	 
0x00000021	| 	00000004	| 	Int32	| 	accessory1	| 	 
0x00000025	| 	00000004	| 	Int32	| 	accessory2	| 	 
0x00000029	| 	00000004	| 	Int32	| 	stylehat	| 	 
0x0000002D	| 	00000004	| 	Int32	| 	stylefacegear	| 	 
0x00000031	| 	00000004	| 	Int32	| 	styleweapon	| 	 
0x00000035	| 	00000004	| 	Int32	| 	styleshield	| 	 
0x00000039	| 	00000001	| 	bool	| 	HatHidden?	| 	 
0x0000003A	| 	00000001	| 	bool	| 	FacegearHidden?	| 	 
0x0000003B	| 	00000004	| 	Int32	| 	lastOneHander	| 	 
0x0000003F	| 	00000004	| 	Int32	| 	LastTwoHander	| 	 
0x00000043	| 	00000004	| 	Int32	| 	LastBow	| 	 
0x00000047	| 	00000001	| 	byte	| 	Quickslot0Type	| 	If 1{length 4} else if 2 {length 2} else length 0 
0x00000048	| 	00000002	| 	Int32/Int16	| 	QuickSlot0	| 	We have 10 Quickslots
Offset	| 	  	| 	  	| 	 	| 	 
0x00000000	| 	00000001	| 	byte	| 	HairColor	| 	 
0x00000001	| 	00000001	| 	byte	| 	SkinColor	| 	 
0x00000002	| 	00000001	| 	byte	| 	PonchoColor	| 	 
0x00000003	| 	00000001	| 	byte	| 	ShirtColor	| 	 
0x00000067	| 	00000001	| 	byte	| 	PantsColor	| 	 
0x00000004	| 	00000001	| 	byte	| 	male?	| 	 
0x00000005	| 	00000001	| 	byte	| 	name_length	| 	 
0x00000006	| 	name_length	| 	Char[]	| 	Nickname	| 	 
Offset	| 	 	| 	 	| 		| 	 
0x00000000	| 	00000004	| 	Int32	| 	inventory_length	| 	Doesnt seem to be the same as number of items in the game
0x00000002	| 	00000004	| 	Int32	| 	Item	| 	 
0x00000006	| 	00000004	| 	Int32	| 	Count	| 	 
0x0000000A	| 	00000004	| 	Int32	| 	Position	| 	 


How to read the rest of the file is not known yet, but we know that gold, pets and skills are stored there