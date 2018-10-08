# TronAPI Class
```php
$fullNode = new HttpProvider('https://api.trongrid.io:8090');
$solidityNode = new HttpProvider('https://api.trongrid.io:8091');
$privateKey = '....';

$tron - new Tron($fullNode, 
                 $solidityNode,
                 $privateKey);

$this->setAddress('..');
```

## setDefaultBlock
Sets the default block used as a reference for all future calls.
```php
$tron->setDefaultBlock('latest');
```

## setPrivateKey
Set a private key used with the TronWeb instance, used for obtaining the address, signing transactions, and getting balances.
```php
$tron->setPrivateKey('da146...f0d0');
```
## setAddress
Sets the address used with all TronWeb API's. Will not sign any transactions.
```php
$tron->setAddress('TVJ6njG5EpUwJt4N9xjTrqU5za78cgadS2');
```
## toHex
Helper function that will convert any value to hex.

```php
$tron->toHex("test");
// result 74657374
```
## fromHex
Helper function that will convert any value from hex.

```php
$tron->fromHex("74657374");
// result text
```
## fromTron
Helper function that will convert a value in SUN to TRX. (1 SUN = 0.000001 TRX)
```php
$tron->fromTron(1500000);
// result 1.5
```
## toTron
Helper function that will convert a value in TRX to SUN. (1 SUN = 0.000001 TRX)
```php
$tron->fromTron(1500000);
// result 1500000000000
```
## createAccount
Helper function that will generate a new private key + address combination. This account is not activated on the network.
```php
$tron->createAccount();
```

## isConnected
Checks if TronAPI is connected to the nodes and event server.

```php
$tron->isConnected();
```

## getCurrentBlock
Returns the current block on the FullNode.
```php
$tron->getCurrentBlock();
```

## getBlock
Gets a block by height/ID. If none is provided, it returns the default block.
```php
$tron->getBlock(12345);
```
## getBlockByHash
Gets a block by block hash.
```php
$tron->getBlockByHash("0000000000038809c59ee8409a3b6c051e369ef1096603c7ee723c16e2376c73");
```

## getBlockByNumber
Gets a block by height or ID.
```php
$tron->getBlockByNumber(12345);
```
## getBlockTransactionCount
Gets the count of transactions within a block.
```php
$tron->getBlockTransactionCount(12345);
```

## getTransaction
Gets a transaction by transaction ID.
```php
$tron->getTransaction("67af8c693f88146999ffa2748331aa0dae980a14bb553f4798ef37d7bed799ee");
```

## getTransactionInfo
Gets the details for a transaction, including the fees and virtual machine events for a transaction.
```php
$tron->getTransactionInfo("0ab16c340e85d52c1179aceca5133e711a5850f4ea42d5bac2e8929a3330551d");
```

## getTransactionsToAddress
Gets all the confirmed transactions sent to an address. This will not return any unconfirmed transactions.
```php
$tron->getTransactionsToAddress("TNDFkUNA2TukukC1Moeqj61pAS53NFchGF", 30, 0);;
```

## getBalance
```php
$tron->getBalance();
```

## getAccount
```php
$tron->getAccount();
```

## getBlockRange
```php
$tron->getBlockRange();
```

## listSuperRepresentatives
```php
$tron->listSuperRepresentatives();
```

## listTokens
```php
$tron->listTokens(5, 0);
```

## sendTransaction
Sends TRX from one address to another. Will create and broadcast the transaction if a private key is provided.
```php
$tron->sendTransaction('from', 'to', 1.5);
```

## send
Sends TRX from one address to another. Will create and broadcast the transaction if a private key is provided.
```php
$tron->send('from', 'to', 1.5);
```

## sendTrx
Sends TRX from one address to another. Will create and broadcast the transaction if a private key is provided.
```php
$tron->sendTrx('from', 'to', 1.5);
```