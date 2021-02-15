This tool saves location of blocks to a file and mines them. Developed for servers with AntiXray
# Step 1: Seed
Get the World's Seed [for example you could use this mod](https://github.com/KaptainWutax/SeedCracker)
# Step 2: Preperation
Create the World in Single Player (or on a Server, does not matter. Just has to be without AntiXray)
# Step 3: AutoDiamond
Set the mode to _"Search for Blocks"_
In the Section __"Fin Diamonds"__ you can change the settings
* Min Height:       Min height which is scanned
* Max Height:       Max height which is scanned
* Radius:           The Radius in which blocks are being scanned
* Blocks:           Choose all blocks that you want to mine afterwards
* Smart:            Makes mining faster (a tiny bit slower, but turn this on!)
* Max Cluster Size: Why is this even a thing (Unused Setting, from and older version)
* Output:           The Location of the generated info File
# Step 4: Scanning
Turn AutoDiamond on and wait untils it has finished
AutoDiamond is going to generate two Files:
* info.txt               : Tells AutoDiamond which File to load (first row) and the position of the last mined ore (second row = offset)
* AutoDiamond_[Date].txt: Contains the positions of the scanned blocks that should be mined
# Step 5: Go onto the other server
Go onto the server with AntiXray
Set AutoDiamond to __"Break Blocks"__
Settings:
* Location:         The Location of the Info File
* Walk Home:        Will walk to the position you started at afterwads
* Log Out:          Will log out afterwads
#Step 6: Turn on AutoDiamond
Now Baritone is going to mine all blocks.