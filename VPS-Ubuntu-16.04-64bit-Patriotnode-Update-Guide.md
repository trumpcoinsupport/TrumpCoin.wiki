1. Stop your patriotnode:
* `cd ~/TrumpCoin && ./trumpcoin-cli stop`
* Wait few minutes for complete V4 wallet shutdown. You can check running processes with `top` (Ctrl-C to exit `top`).
2. Remove V4 wallet/binaries:
* `cd && rm -r TrumpCoin.Linux.zip TrumpCoin.Ubuntu16.04.zip TrumpCoin`
3. Remove V4 blockchain data and download V5 blockchain data:
* `cd ~/.trumpcoin && rm -r !(trumpcoin.conf|wallet.dat) && wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.bootstrap.zip && unzip TrumpCoin.bootstrap.zip`
4. Download V5 wallet and install missing dependencies:
* `cd && wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.Ubuntu16.zip && unzip TrumpCoin.Ubuntu16.zip && sudo add-apt-repository ppa:pivx/pivx -y && sudo apt-get update && sudo apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libboost-all-dev libnatpmp-dev libevent-dev libzmq3-dev -y`
5. Start V5 patriotnode:
* `cd ~/TrumpCoin && ./trumpcoind`
6. Check patriotnode status:
* `./trumpcoin-cli getpatriotnodestatus`


***
**One line commands - it will take up to 10 minutes:**
* `cd ~/TrumpCoin ; ./trumpcoin-cli stop ; sleep 180 ; cd ; rm -r TrumpCoin.Linux.zip TrumpCoin.Ubuntu16.04.zip TrumpCoin ; cd ~/.trumpcoin && rm -r !(trumpcoin.conf|wallet.dat) ; wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.bootstrap.zip && unzip TrumpCoin.bootstrap.zip && cd && wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.Ubuntu16.zip && unzip TrumpCoin.Ubuntu16.zip && sudo add-apt-repository ppa:pivx/pivx -y && sudo apt-get update && sudo apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libboost-all-dev libnatpmp-dev libevent-dev libzmq3-dev -y && cd ~/TrumpCoin && ./trumpcoind && sleep 180 ; ./trumpcoin-cli getpatriotnodestatus`