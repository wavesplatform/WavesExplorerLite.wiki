Suppose we are working in ubuntu (in other systems should be similar)

```
sudo apt-get install nodejs npm git
git clone git@github.com:wavesplatform/WavesExplorerLite.git
cd WavesExplorerLite
npm install -g gulp gulp-cli bower
npm install gulp gulp-cli bower
npm install
```

Change the settings of any network (for example node address for testnet) in a file [src/js/config.testnet.js](https://github.com/wavesplatform/WavesExplorerLite/blob/master/src/js/config.testnet.js)

Then build a distribution with

```gulp distr```

the compiled distribution will be in the folder `./distr/testnet`. You can start local server using 

```node server.js```

then open `http://localhost:3000` in your browser and enjoy!