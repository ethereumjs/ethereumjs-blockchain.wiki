**Welcome to the ethereumjs-blockchain wiki!****

How to quickly get started with ethereumjs-blockchain methods:


1). Create a new directory  
2). Go to the directory from your terminal   
  

$ npm init -y  
$ npm install ethereumjs-blockchain --save   

3). Create a new index.js file  
// Code and create your first blockchain object to access all methods 

var jsBlockchain = require('ethereumjs-blockchain');

var blockchain = new jsBlockchain();

console.log(blockchain);



**If you use nodejs console, some of the following useful methods will also be available for interacting with the blockchain:**

* blockchain.delBlock    
* blockchain.getBlock  
* blockchain.getBlocks                  
* blockchain.getDetails
* blockchain.getHead                    
* blockchain.iterator                   
* blockchain.putBlock                   
* blockchain.putBlocks
* blockchain.putDetails                 
* blockchain.putGenesis                 
* blockchain.selectNeededHashes         
* blockchain._initDone                  
* blockchain._initLock                  
* blockchain._putSemaphore              
* blockchain.blockDb
* blockchain.detailsDb                  
* blockchain.ethash                     
* blockchain.meta                       
* blockchain.validate


// More to come...