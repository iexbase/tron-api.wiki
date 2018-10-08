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

## setAddress
Sets the address used with all TronWeb API's. Will not sign any transactions.
```php
$tron->setAddress('TVJ6njG5EpUwJt4N9xjTrqU5za78cgadS2');

## toHex
Helper function that will convert any value to hex.

```php
$tron->toHex("test");
// result 74657374

## fromHex
Helper function that will convert any value from hex.

```php
$tron->fromHex("74657374");
// result text

## fromTron
Helper function that will convert a value in SUN to TRX. (1 SUN = 0.000001 TRX)
```php
$tron->fromTron(1500000);
// result 1.5

## toTron
```php
Helper function that will convert a value in TRX to SUN. (1 SUN = 0.000001 TRX)
$tron->fromTron(1500000);
// result 1500000000000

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