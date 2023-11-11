## About

Just as I extracted the RpcClient and RpcServer classes from the tutorial code, here's the refactored Fibonacci client/server.

Some commentary:
* TBD

## Client
```php
<?php
// Fibonacci RPC client

require_once __DIR__ . '/vendor/autoload.php';

use VIPSoft\Amqp\RpcClient;

$connection = new \AMQPConnection();
$connection->setHost('localhost');
$connection->setLogin('guest');
$connection->setPassword('guest');
$connection->connect();

$channel = new \AMQPChannel($connection);
$channel->setPrefetchCount(1);

$exchange = new \AMQPExchange($channel);

$client = new RpcClient($exchange);

$n = isset($argv[1]) ? $argv[1] : 30;

$now = microtime(true);
$queueName = 'rpc_queue';
$response = $client->call('fibonacci', $n, $queueName);
$elapsed = microtime(true) - $now;

echo "fibonacci($n) = $response\n";
echo "rpc roundtrip time: $elapsed secs\n";
```

## Server
```php
<?php
// Fibonacci RPC client

require_once __DIR__ . '/vendor/autoload.php';

use VIPSoft\Amqp\RpcClient;

$connection = new \AMQPConnection();
$connection->setHost('localhost');
$connection->setLogin('guest');
$connection->setPassword('guest');
$connection->connect();

$channel = new \AMQPChannel($connection);
$channel->setPrefetchCount(1);

$exchange = new \AMQPExchange($channel);

$client = new RpcClient($exchange);

$n = isset($argv[1]) ? $argv[1] : 30;

$now = microtime(true);
$queueName = 'rpc_queue';
$response = $client->call('fibonacci', $n, $queueName);
$elapsed = microtime(true) - $now;

echo "fibonacci($n) = $response\n";
echo "rpc roundtrip time: $elapsed secs\n";
```