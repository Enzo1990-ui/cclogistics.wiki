🏗️ How to Create a Custom Freight Depot Blueprint
Want to design your own Freight Depot to match your colony's specific architectural style? You can absolutely do that using the standard Structurize Scan Tool!

Because the Freight Depot bridges the gap between MineColonies and Create, you have to use the tagging tool to tell the AI exactly which vaults to use for incoming and outgoing shipments.

🧱 1. Required Blocks (The Checklist)
Before you scan your custom building, ensure your design contains the following mandatory blocks:

1x Freight Depot Block: The heart of the building. Place it where it is easily accessible.

2x Create Item Vaults: One will be used for incoming deliveries from your Create network, and the other for outgoing exports.

A few Storage Racks: Your Packer Agent needs physical MineColonies racks to have excess items delivered that need to be packed!

The rest is up to you, How do you want to deliver your packages into the vault? Is it train, frogports, belts etc. you then need to do the same with how your sending your excess packages! 

🏷️ 2. Tagging the Builds (Crucial Step!)
Before you scan the building, you must link the Item Vaults to the Freight Depot so the mod knows which is which:

Shift + Right-Click the main Freight Depot block. This will activate the tagging mode.

Select only one of your vault blocks on your first Item Vault and tag it as freight_input (this is where the Packer Agent will check for delivered Packages).

Select only one of your vault blocks on your second Item Vault and tag it as freight_output (this is where your Packer Agent will place packaged excess goods).

Along your platform where your Train will stop tag along the very edge with freight_platform (this is where your packager will stand to unload or load the trains).

📐 3. Scan and Save
Place the Anchor: Grab the Scan Tool from the Structurize mod. Place the Anchor Block at the bottom, front, left corner of your custom building (ensure the arrows point inward to cover the entire building).

Select the Area: Highlight your entire building, making sure to include the Freight Depot block, both tagged Vaults, and your Racks.

Save It: Save the scan with a clear name (e.g., my_style_freight_depot1).

📁 4. Where to Put the File
Once you have scanned the building, the .blueprint file will be saved in your Minecraft instance folder under structurize/scans/.

To make it show up in the Build Tool for the Freight Depot, you need to move it into the correct folder path in your world or resource pack:
blueprints/cclogistics/freight_depot/your_style_name/your_style_freight_depot1.blueprint

(Note: Always make sure your blueprint name ends with a number, like depot1, depot2, so the builder knows how to upgrade it!)