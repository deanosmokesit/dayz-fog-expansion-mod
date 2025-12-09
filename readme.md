\*All items have been set up with variants to save clutter and scrolling when opening trader catalogues



\\\*Prices will need manually set by yourself as I can't predict the price you want



\\\*This guide is assuming you have already installed both expansion and forward operator gear to your server and just need to link it up







\*\*How to add items to the games economy:\*\*







1\\. Head over to your root missions folder: 







C:\\\\Program Files (x86)\\\\Steam\\\\steamapps\\\\common\\\\DayZServer\\\\mpmissions\\\\dayzOfflineExpansion.chernarusplus (local example, very similar anyways for server hosts)







2\\. Create a new folder called 'fog_ce'







3\\. Add the 'FOG\_types.xml' and 'FOG\_spawnabletypes.xml' file to this folder







4\\. Go to 'cfgeconomycore.xml', which lives inside the root missions folder







5\\. At the very bottom, above '</economycore>', add the following code:







&nbsp;	<ce folder="fog\_ce">

&nbsp;		<file name="FOG\_Types.xml" type="types" />

&nbsp;		<file name="FOG\_spawnabletypes.xml" type="spawnabletypes" />

&nbsp;	</ce>





\\\*The way this works is by creating the fog\_ce folder and adding the FOG\_types.xml and FOG\_spawnabletypes.xml it introduces a new section of the loot economy which the game can look at and integrate it into the existing loot economy, naturally managed by the vanilla types.xml. In lamens terms, you are just adding a new loot section that the game can acknowledge and communicate with. We allow this communication by updating the cfgeconomycore.xml with the code mentioned above. This way is possible with other mods too that have types.xml files - this is a bulletproof way of preserving your games vanilla loot economy core and makes future additions, removals and updates a whole lot easier.







\*\*How to add items to the trader:\*\*







1\\. Copy and paste the 'FOG\_X' files into the markets folder:





'C:\\\\Program Files (x86)\\\\Steam\\\\steamapps\\\\common\\\\DayZServer\\\\config\\\\ExpansionMod\\\\Market'







2\\. Add the categories into your existing trader .json files:







'C:\\\\Program Files (x86)\\\\Steam\\\\steamapps\\\\common\\\\DayZServer\\\\config\\\\ExpansionMod\\\\Traders'







Do this specifically by opening the 'clothing.json' and 'clothing\_accessories.json' and then looking for the \*\*"Categories": \\\[\*\* snippet on line 15, this is where the categories will be inserted.







Now, add the categories! If it's easier to copy and paste mine or use them as a reference, here they are:







\*\*CLOTHING:\*\*







"Categories": \[

&nbsp;       "Blouses\_And\_Suits",

&nbsp;       "Coats\_And\_Jackets",

&nbsp;       "Shirts\_And\_TShirts",

&nbsp;       "Skirts\_And\_Dresses",

&nbsp;       "Pants\_And\_Shorts",

&nbsp;       "Boots\_And\_Shoes",

&nbsp;		"FOG\_Boots\_and\_Shoes",

&nbsp;		"FOG\_Coats\_and\_Jackets",

&nbsp;		"FOG\_Shirts\_and\_TShirts",

&nbsp;		"FOG\_Pants\_and\_Shorts",

&nbsp;		"FOG\_Vests"

&nbsp;   ],



\*\*CLOTHING ACCESSORIES:\*\*







"Categories": \[

&nbsp;       "Helmets",

&nbsp;       "Caps",

&nbsp;       "Hats\_And\_Hoods",

&nbsp;       "Armbands",

&nbsp;       "Backpacks",

&nbsp;       "Eyewear",

&nbsp;       "Gloves",

&nbsp;       "Bandanas",

&nbsp;       "Masks",

&nbsp;       "Vests",

&nbsp;       "Holsters\_And\_Pouches",

&nbsp;       "Ghillies",

&nbsp;       "Belts",

&nbsp;		"FOG\_Backpacks",

&nbsp;		"FOG\_Belts",

&nbsp;		"FOG\_Eyewear",

&nbsp;		"FOG\_Ghillies",

&nbsp;		"FOG\_Gloves",

&nbsp;		"FOG\_Head\_Accessories",

&nbsp;		"FOG\_Helmets",

&nbsp;		"FOG\_Holsters\_and\_Pouches",

&nbsp;		"FOG\_Masks",

&nbsp;		"FOG\_NVG",

&nbsp;		"FOG\_NVG\_Attachments",

&nbsp;		"FOG\_Vest\_Attachments"

&nbsp;   ],



\*\*WEAPONS\*\*:



"Categories": \[

&nbsp;       "Assault\_Rifles",

&nbsp;       "Submachine\_Guns",

&nbsp;       "Rifles",

&nbsp;       "Pistols",

&nbsp;       "Sniper\_Rifles",

&nbsp;       "Shotguns",

&nbsp;       "Launchers",

&nbsp;       "Crossbows",

&nbsp;       "Melee\_Weapons",

&nbsp;       "Ammo",

&nbsp;       "Ammo\_Boxes",

&nbsp;       "Knifes",

&nbsp;       "Magazines:3",

&nbsp;       "Muzzles:3",

&nbsp;       "Bayonets:3",

&nbsp;       "Optics:3",

&nbsp;       "Buttstocks:3",

&nbsp;       "Handguards:3",

&nbsp;		"FOG\_Weapons"

&nbsp;   ],



Once all this is done, restart your server and head to one of the traders. You should now see the clothing items at the clothing trader, and the accessories at the clothing accessories trader. It is important to mention again that the prices must need revisited and set accordingly to your own specifications.





