### What is testnet?
It is an alternative Bitcoin blockchain for testing. Testnet coins are distinct from actual bitcoins, and are never supposed to have any value. This allows developers and bitcoin testers to experiment.

### How to run testnet server
Running it with the '-t' flag will start the server in testnet mode. 
```
(env) TaisukeMinos-MacBook-Pro:blockchain-project-server tai$ python openbazaard.py start -t
(...)
2017-04-10 16:24:46+0900 [-] [INFO] Switching to tcp://libbitcoin2.openbazaar.org:9091
2017-04-10 16:24:54+0900 [-] [INFO] Libbitcoin server online at tcp://libbitcoin2.openbazaar.org:9091
```

*The libbitcoin servers it connects to are specified in /ob.cfg -> [LIBBITCOIN_SERVERS_TESTNET].*


### Get testnet coins
You can receive testnet coins from this [faucet](https://tpfaucet.appspot.com/).
