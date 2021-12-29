1. Prepare V5 wallet and bootstrap for patriotnodes:
* `cd ; rm -r TrumpCoin.Linux.zip TrumpCoin.Ubuntu16.04.zip TrumpCoin TrumpCoin.bootstrap.zip ; wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.bootstrap.zip ; wget https://github.com/trumpcoinsupport/TrumpCoin/releases/download/5.0.0.0/TrumpCoin.Ubuntu16.zip ; unzip TrumpCoin.Ubuntu16.zip ; sudo apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libboost-all-dev libnatpmp-dev libevent-dev libzmq3-dev -y`
2. Stop 1st patriotnode and replace wallet and blockchain data:
* `cd ~/trump1 && ./trumpcoin-cli -datadir=./ stop ; sleep 30 ; rm -r !(trumpcoin.conf|wallet.dat) ; cp ~/TrumpCoin/trumpcoind ~/TrumpCoin/trumpcoin-cli ./ ; unzip ~/TrumpCoin.bootstrap.zip -d ./`
3. Remove bind and maxconnections commands from trumpcoin.conf config file:
* `sed -i '/bind/d' ./trumpcoin.conf ; sed -i '/maxconnections/d' ./trumpcoin.conf`
4. Start V5 patriotnode and check patriotnode status:
* `./trumpcoind -datadir=./ ; sleep 30 ; ./trumpcoin-cli -datadir=./ getpatriotnodestatus`


***
**Repeat step 2-4 for next patriotnodes - change `trump1` directory name to next one**
