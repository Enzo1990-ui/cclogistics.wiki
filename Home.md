# 🚂 Getting Started: Your First Logistics Network
Welcome to Create: Colony Logistics! Getting your high-tech Create factory to talk to your MineColonies citizens requires a bit of initial setup, but once it is running, you will have a fully automated supply chain.

Follow this step-by-step guide to bridge the gap between your factory and your town.

## 📋 Prerequisites: What You Need First
Before diving into the logistics network, make sure you have the foundations built:

The Factory: A functioning Create Storage System or Factory. (Note: If you are using AE2, you must have an AE2 Bridge mod installed, such as Create: Applied Kinetics or Create Stock Bridge).

The Town: A functional MineColonies town with, at minimum, a Town Hall and a Warehouse.

![alt](https://media.discordapp.net/attachments/300332156834807810/1491555812101984407/2026-04-08_22.41.48.png?ex=69d81f19&is=69d6cd99&hm=cdbb5618ffd595742cbb74e31f8f32cbc377746ccb643e07e853cc71eca84a23&=&format=webp&quality=lossless&width=1467&height=744)

### Phase 1: Building the Depot
Your logistics network needs a physical headquarters in your colony.

1. Choose Your Depot
Build either a Freight Depot or a Train Depot.

Which one do I choose? The "Train Depot" variant comes with a built-in Create train station platform for easy integration. The standard "Freight Depot" does not, giving you the freedom to build your own custom railway setup nearby.

![alt](https://cdn.discordapp.com/attachments/300332156834807810/1491554831029244175/Train_Depot.png?ex=69d81e2f&is=69d6ccaf&hm=941b9e47c6db8dca33206b36599c9f123d4094fd363ce3cad650c8b6bf8ed9bd&)

2. Configure the Network Names
Once your Depot is built, right-click the Hut Block to open the GUI. Here, you need to set up the communication by entering the exact names for your Colony and your Create Network. These names are for your reference, These are what the packages are going to be named for you route to destinations.

Colonists will only interact with Packages that have their colony name on.

![alt](https://media.discordapp.net/attachments/300332156834807810/1491555814052462783/2026-04-08_22.11.23.png?ex=69d81f19&is=69d6cd99&hm=dcc6c354f95b98ad959678d74448e073ed794ef3bd4eaca4f94d6dd97926a064&=&format=webp&quality=lossless&width=1467&height=744)

### Phase 2: The Digital Handshake
Now we need to physically link the Create Factory to the MineColonies Depot so they can share data.

3. Link the Systems
Take your Logistics Linker item in your hand.

Shift + Right-Click the Create Stock Ticker at your factory.

Shift + Right-Click the Freight Depot Hut Block at your colony.

If done correctly, the two systems are now digitally paired!

![alt](https://media.discordapp.net/attachments/300332156834807810/1491555815147176148/2026-04-08_22.12.53.png?ex=69d81f1a&is=69d6cd9a&hm=f5ba846f7f3cf0a6f284f000c51214d4ae14f920dfd755da01c4cce0e5cb9437&=&format=webp&quality=lossless&width=1467&height=744)

### Phase 3: Wiring the Factory (Create / AE2 Setup)
This is where you physically route the items onto and off of your trains.

4. Set Up the Exporter (Sending Items to the Colony)

Standard Create: Hook up a Create Packager with a Stock Link attached. Feed the output of this Packager onto your train (using belts, chutes, or mechanical arms—however you prefer!).

AE2 Bridge Users: Attach your Packager directly to your AE2 Bridge block, making sure a Stock Ticker is also attached. Route the output to your train.

![alt](https://media.discordapp.net/attachments/300332156834807810/1491555852212109372/2026-04-08_22.43.21.png?ex=69d81f22&is=69d6cda2&hm=a5d29b69001e3a219a3678ae0fd98b935c7891b029657aa05eb91f2ab65710a9&=&format=webp&quality=lossless&width=1467&height=744)

5. Set Up the Importer (Receiving Items from the Colony)

Standard Create: Hook up a Packager to your Create storage system. Run a belt that takes items off the train and feeds them into this Packager.

The Filter Rule: You MUST put a Package Filter on this extracting belt named after your Create Network. If you do not filter it, your packages will get stuck in an endless loop!

AE2 Bridge Users: Simply attach another Packager to a different side of your AE2 Bridge block (or build a second Bridge block) and feed the train's output into it.

![alt](https://media.discordapp.net/attachments/300332156834807810/1491555852904042608/2026-04-08_22.45.11.png?ex=69d81f23&is=69d6cda3&hm=fe4d320ab29b77b02c4a4362dcd63ac2f8d97cf814c8a6d98aadd76eb47104d0&=&format=webp&quality=lossless&width=1467&height=744)

### Phase 4: Hiring the Crew!
With the infrastructure built, it's time to hire your workers.

6. Staff the Depot
Go to your Freight Depot and hire a Logistics Coordinator and your Packager Agents.

7. The First Patrol
Once hired, your Logistics Coordinator will immediately begin their patrol route:
Freight Depot ➔ Town Hall ➔ Warehouse ➔ Freight Depot

When the Coordinator returns to the Freight Depot, they will officially process the colony's requests against your Create network's inventory. Note: They will only order items that you currently have in stock in your factory. If you are out of an item, they will wait until you manufacture more.

![alt](https://media.discordapp.net/attachments/300332156834807810/1491555853306826782/2026-04-08_22.47.04.png?ex=69d81f23&is=69d6cda3&hm=ea043feb369d780f8f8611fb85f7e751a4ff98b75ac89f71e51f7a28a814d7e9&=&format=webp&quality=lossless&width=1467&height=744)

### 💡Tip: The "Colony First" Crafting Rule
Your Logistics Coordinator is smart, and they won't steal jobs from your citizens!
If your colony's workers (like the Blacksmith or Carpenter) already know how to craft a requested item (like a Pickaxe or a Bed), the Coordinator will not import the finished item from your factory. Instead, they will only order the raw materials (Iron, Wood, etc.) so your colonists can do the work themselves!

### 📦Tip: Express Delivery Routing & Wildcards
Planning to use the Express Delivery feature? You need to prepare your Create factory to handle the special shipping labels! Because Express packages append exact coordinates to their address, you must use wildcards to ensure they don't get lost in transit:

If using FrogPorts: Make sure to set your FrogPort's name to YourColonyName* (include the asterisk!). This tells the port to catch any package heading to that colony, regardless of the extra express coordinates.

If using Trains: If you are physically sorting packages on your belts using Create Package Filters, set the filter to YourColonyName.* 

(Note: You only need to worry about wildcards on the Create side of your factory. Your Packager Agents working in the colony are already trained to read Express labels perfectly!)

### 🛑Tip: Railway Safety & The Track Clearance Item
MineColonies citizens and high-speed trains do not mix! To prevent tragic factory accidents, we've introduced the Track Clearance item.

When placed down, it creates a completely invisible "ghost block" next to your railways. Players, trains, and standard mobs will pass right through it as if it is empty air, but your colonists' AI is hard-coded to see it as a solid, impassable wall! Use this to create invisible safety barriers around your curved tracks and busy intersections without ruining the beautiful aesthetic of your train yards.

![alt](https://cdn.discordapp.com/attachments/300332156834807810/1491560418760462519/2026-04-08_23.07.36.png?ex=69d82363&is=69d6d1e3&hm=4d5d20c77e938d75c31cc651e25b8187733c3da9579baf192142a715a8c5499a&)

