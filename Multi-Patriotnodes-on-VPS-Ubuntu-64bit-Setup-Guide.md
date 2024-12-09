**Introduction**

This guide is for a multi Patriotnodes, on a **Ubuntu 64bit** server (VPS) and will be controlled from the wallet on your local computer (Control wallet). The wallets on the VPS will be referred to as the Remote wallets.

You will need your server details for progressing through this guide.

First the basic requirements:

    1. 10000 FREED for each Patriotnodes.
    2. The main computer (Your everyday computer) – This will run the control wallet, hold your collaterals of 10000 FREED and can be turned on and off without affecting the Patriotnodes.
    3. Server (VPS – The computer that will be on 24/7).
    4. A unique IP address for your VPS / Remote wallets.
    5. VPS server needs 1500 MB RAM memory for each Patriotnode.

The basic reasoning for these requirements is that you get to keep your FREED in your local wallet and host your Patriotnodes remotely, securely.


**Configuration**

1) Using the control wallet, enter the debug console (Tools > Debug console) and type the following command:
`createpatriotnodekey`. You need one Patriotnode private key for each Patriotnode (This will be the patriotnode’s privkey. We’ll use this later.).

2) Using the control wallet still, enter the following command: 

`getnewaddress chooseAnyNameForYourPatriotnode`

You can use same address for many Patriotnodes, but better create new address for each Patriotnode.

3) Still in the control wallet, send 10000 FREED to the address you generated in step 2. Use coin control feature to send those coins, to avoid using previous 10000 coins. (Be 100% sure that you entered the address correctly. You can verify this when you paste the address into the “Pay To:” field, the label will auto-populate with the name you chose”, also make sure this is exactly 10000 FREED; No less, no more.)

4) Still in the control wallet, enter the command into the console:
`getpatriotnodeoutputs` (This gets the proof of transaction of sending 10000 FREED)

5) Still on the main computer, open Patriotnode configuration file by Tools > Open Patriotnode Configuration File and add the following line to it:

 <Name of Patriotnode(Use the name you entered earlier for simplicity)> <Patriotnode IP address and port ":15110"> <The result of Step 1> <Result of Step 4> <The number after the long line in Step 4>

Example: `PN1 31.14.135.27:15110 112WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh aaf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1`

`PN2 31.14.135.27:15110 222WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh bbf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018712777 0`

`PN3 31.14.135.27:15110 332WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh ccf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018711555 1`

Substitute it with your own values and without the “<>”s


**VPS Remote wallet install**

6) Log in to your VPS console as root or sudo user and copy paste lines:

    `cd ~ && sudo apt-get update && sudo apt-get install unzip nano build-essential -y`

    `wget https://github.com/FreedomCoin-Project/FreedomCoin-Core/releases/download/5.4.0.0/FreedomCoin-Core-Linux.zip && unzip FreedomCoin-Core-Linux.zip && mkdir freed1 && cp ./FreedomCoin-Core-Linux/freedomcoind ./freed1 && cp ./FreedomCoin-Core-Linux/freedomcoin-cli ./freed1 && wget https://freedomcoin.global/wallets/bootstrap.zip && unzip bootstrap.zip -d ~/freed1`

 
Configuration Cont.

7) Now on the VPS, create configuration file:

    `nano ~/freed1/freedomcoin.conf`

  Make the config look like this:


    rpcuser=YOURRANDOMUSERNAME
    rpcpassword=YOURRANDOMLONGPASSWORD
    rpcallowip=127.0.0.1
    server=1
    daemon=1
    patriotnode=1
    rpcport=10001
    patriotnodeprivkey=Result of Step 1
    patriotnodeaddr=YOURVPSIP:15110
    listen=0

Make sure to replace rpcuser, rpcpassword with your own. Change patriotnodeaddr and bind to your VPS IP.

Change rpcport to different for each next patriotnode, for example 10002 for 2nd patriotnode (do it later when editing config file for 2nd and another Patriotnode). 

Use different patriotnodeprivkey for each patriotnode, same as used in local Patriotnode Configuration File (one patriotnodeprivkey for each config file in VPS).

to exit the editor press 
Ctrl+o, enter and Ctrl+x
 

8) **Start first Patriotnode**

 Now, you need to start first patriotnode, let it sync to copy all files to 2nd Patriotnode directory to avoid fresh syncing of 2nd and another Patriotnode.
 
`cd ~/freed1 && ./freedomcoind -datadir=./`

To check wallet info use:

`./freedomcoin-cli -datadir=./ getinfo`

When wallet is fully synced:

`./freedomcoin-cli -datadir=./ stop`

`rm debug.log wallet.dat`

9) Make copy of 1st Patriotnode directory. Copy that directory many times you need, just change number of directory (for example freed2, freed3, etc.)

`cd && cp -r freed1 freed2`

10) Start 1st Patriotnode wallet again

`cd ~/freed1 && ./freedomcoind -datadir=./`

11) Start 2nd and another Patriotnode wallet

First you have to edit 2nd and another config files with different rpcport and patriotnodeprivkey:

`cd ~/freed2 && nano freedomcoin.conf`

Then start it:

`./freedomcoind -datadir=./`

12) Start Patriotnodes in local wallet.
 
Now, restart Control wallet (local wallet), go to Patriotnode tab, select patriotnode and press "Start Inactive" (collateral transactions have to have minimum 15 confirmations to start Patriotnodes).


The following should appear:
“Alias: <yourpatriotnodename>“ 
“Successfully started patriotnode”,


– Back in the VPS (remote wallet) and check Patriotnode status (change freed1 to freed2 and another wallet directory for status of each Patriotnode)

`cd ~/freed1 && ./freedomcoin-cli -datadir=./ getpatriotnodestatus`

You should see something like:

    {
    “txhash” : “334545645643534534324238908f36ff4456454dfffff51311”,
    “outputidx” : 0,
    “netaddr” : “45.11.111.111:15110”,
    “addr” : “G6fujc45645645445645R7TiCwexx1LA1”,
    “status” : 4,
    “message” : “Patriotnode successfully started”
    }

Congratulations! You have successfully created your Patriotnode!