1. Stop your patriotnode:
* `cd ~/TrumpCoin && ./trumpcoin-cli stop`
* Wait few minutes for complete V4 wallet shutdown. You can check running processes with `top` (Ctrl-C to exit `top`).
2. Remove V4 wallet/binaries:
* `cd && rm -r TrumpCoin.Linux.zip TrumpCoin.Ubuntu18.04.zip TrumpCoin`
3. Remove V4 blockchain data and download V5 blockchain data:
* `cd ~/.trumpcoin && rm -r !(trumpcoin.conf|wallet.dat) && wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.bootstrap.zip && unzip TrumpCoin.bootstrap.zip`
4. Download V5 wallet:
* `cd && wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.Linux.zip && unzip TrumpCoin.Linux.zip`
5. Start V5 patriotnode:
* `cd ~/TrumpCoin && ./trumpcoind`
6. Check patriotnode status:
* `./trumpcoin-cli getpatriotnodestatus`


***
**One line commands - it will take up to 10 minutes:**
* `cd ~/TrumpCoin ; ./trumpcoin-cli stop ; sleep 180 ; cd ; rm -r TrumpCoin.Linux.zip TrumpCoin.Ubuntu18.04.zip TrumpCoin ; cd ~/.trumpcoin && rm -r !(trumpcoin.conf|wallet.dat) ; wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.bootstrap.zip && unzip TrumpCoin.bootstrap.zip && cd && wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.Linux.zip && unzip TrumpCoin.Linux.zip && cd ~/TrumpCoin && ./trumpcoind && sleep 180 ; ./trumpcoin-cli getpatriotnodestatus`