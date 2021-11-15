## LOCAL PATRIOTNODE SETUP GUIDE


**Static public IP and open Firewall ports are essential to run a Patriotnode!**


**Run the TrumpCoin wallet and let it fully sync.** 

Go to Tools -> Debug Console.

In the Console window enter `getaccountaddress PN` and copy the result.

This is your PATRIOTNODE DEPOSIT ADDRESS, where you will deposit 5000 coins to create a patriotnode.

Send 5000 TRUMP exactly to this address. No more, no less.

In the Console Debug window enter `patriotnode genkey` - this is your PATRIOTNODE PRIVKEY.

Go to Tools -> Open Wallet Configuration File. Open the file in Notepad or similar application.
(for Windows configuration file is located in C:\Users\Username\AppData\Roaming\TrumpCoin, for Linux in ~/.trumpcoin, for Mac in /Users/YOURUSERNAME/Library/Application Support/TrumpCoin)

Then paste in the following lines. 

`patriotnode=1`

`patriotnodeprivkey=PATRIOTNODE PRIVKEY`

`externalip=yourpublicIP`

`server=1`

`rpcuser=yourrandomusername`

`rpcpassword=yourrandompassword`

`rpcallowip=127.0.0.1`

`patriotnodeaddr=127.0.0.1:15110`


**Now save and close the file.**

In the Console Debug window enter `patriotnode outputs` these are your PATRIOTNODE OUTPUT txhash and outputidx.

Go to Tools -> Open Patriotnode Configuration File. Open the file in Notepad. Then paste:

`patriotnodename yourpublicip:15110 yourprivatekeygeneratedearlier txhash outputidx` and replace patriotname, yourpublicip, yourprivatekeygeneratedearlier, txhash and outputidx.

**It should look like:**

`PN 40.214.115.106:15110 88TqnWpr53JfkxubvZtQZNkFVWpZ5KHewHNtXzQNwh1pzMpt84t 31e9733f33cc1e370957a6845bf013bd016c896907a9d6f7b97ee32c072ca182 0` . 


**Now save and close the file.**

Restart wallet.

Go to Patriotnodes tab, select patriotnode named PN and press Start.

You should see the response:

`Alias: PN`

`Successfully started patriotnode`

Congratulations, your patriotnode is now running.

All patriotnodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards. 
