**Introduction**

This guide is for a multi Patriotnodes, on a **Ubuntu 64bit** server (VPS) and will be controlled from the wallet on your local computer (Control wallet). The wallets on the VPS will be referred to as the Remote wallets.

You will need your server details for progressing through this guide.

First the basic requirements:

    1. 5000 TRUMP for each Patriotnodes.
    2. The main computer (Your everyday computer) – This will run the control wallet, hold your collaterals of 5000 TRUMP and can be turned on and off without affecting the Patriotnodes.
    3. Server (VPS – The computer that will be on 24/7).
    4. A unique IP address for your VPS / Remote wallets.
    5. VPS server needs 1500 MB RAM memory for each Patriotnode.

The basic reasoning for these requirements is that you get to keep your TRUMP in your local wallet and host your Patriotnodes remotely, securely.


**Configuration**

1) Using the control wallet, enter the debug console (Tools > Debug console) and type the following command:
`createpatriotnodekey`. You need one Patriotnode private key for each Patriotnode (This will be the patriotnode’s privkey. We’ll use this later.).

2) Using the control wallet still, enter the following command: 

`getnewaddress chooseAnyNameForYourPatriotnode`

You can use same address for many Patriotnodes, but better create new address for each Patriotnode.

3) Still in the control wallet, send 5000 TRUMP to the address you generated in step 2. Use coin control feature to send those coins, to avoid using previous 5000 coins. (Be 100% sure that you entered the address correctly. You can verify this when you paste the address into the “Pay To:” field, the label will auto-populate with the name you chose”, also make sure this is exactly 5000 TRUMP; No less, no more.)

4) Still in the control wallet, enter the command into the console:
`getpatriotnodeoutputs` (This gets the proof of transaction of sending 5000 TRUMP)

5) Still on the main computer, open Patriotnode configuration file by Tools > Open Patriotnode Configuration File and add the following line to it:

 <Name of Patriotnode(Use the name you entered earlier for simplicity)> <Patriotnode IP address and port ":15110"> <The result of Step 1> <Result of Step 4> <The number after the long line in Step 4>

Example: `PN1 31.14.135.27:15110 112WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh aaf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1`

`PN2 31.14.135.27:15110 222WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh bbf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018712777 0`

`PN3 31.14.135.27:15110 332WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh ccf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018711555 1`

Substitute it with your own values and without the “<>”s


**VPS Remote wallet install**

6) Log in to your VPS console as root or sudo user and copy paste lines:

    `cd ~ && sudo apt-get update && sudo apt-get install unzip nano build-essential -y`

    `wget https://github.com/trumpcoinsupport/TrumpCoin/releases/latest/download/TrumpCoin.Linux.zip && unzip TrumpCoin.Linux.zip && mkdir trump1 && cp ./TrumpCoin/trumpcoind ./trump1 && cp ./TrumpCoin/trumpcoin-cli ./trump1 && wget https://github.com/trumpcoinsupport/TrumpCoin/releases/latest/download/TrumpCoin.bootstrap.zip && unzip TrumpCoin.bootstrap.zip -d ~/trump1`

 
Configuration Cont.

7) Now on the VPS, create configuration file:

    `nano ~/trump1/trumpcoin.conf`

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
 
`cd ~/trump1 && ./trumpcoind -datadir=./`

To check wallet info use:

`./trumpcoin-cli -datadir=./ getinfo`

When wallet is fully synced:

`./trumpcoin-cli -datadir=./ stop`

`rm debug.log wallet.dat`

9) Make copy of 1st Patriotnode directory. Copy that directory many times you need, just change number of directory (for example trump2, trump3, etc.)

`cd && cp -r trump1 trump2`

10) Start 1st Patriotnode wallet again

`cd ~/trump1 && ./trumpcoind -datadir=./`

11) Start 2nd and another Patriotnode wallet

First you have to edit 2nd and another config files with different rpcport and patriotnodeprivkey:

`cd ~/trump2 && nano trumpcoin.conf`

Then start it:

`./trumpcoind -datadir=./`

12) Start Patriotnodes in local wallet.
 
Now, restart Control wallet (local wallet), go to Patriotnode tab, select patriotnode and press "Start Inactive" (collateral transactions have to have minimum 15 confirmations to start Patriotnodes).


The following should appear:
“Alias: <yourpatriotnodename>“ 
“Successfully started patriotnode”,


– Back in the VPS (remote wallet) and check Patriotnode status (change trump1 to trump2 and another wallet directory for status of each Patriotnode)

`cd ~/trump1 && ./trumpcoin-cli -datadir=./ getpatriotnodestatus`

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