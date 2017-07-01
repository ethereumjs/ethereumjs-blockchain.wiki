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

// More to come...