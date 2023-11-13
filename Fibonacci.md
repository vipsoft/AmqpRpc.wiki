## About

Just as I extracted the RpcClient and RpcServer classes from the tutorial code, here's the refactored Fibonacci client/server.

References:
* RabbitMQ Tutorial - [Remote procedure call (RPC)](https://www.rabbitmq.com/tutorials/tutorial-six-php.html)

### Non-RPC
For comparison, here's a traditional non-RPC approach.

```php
<?php

class Fibonacci
{
    public function fib($n)
    {
        if ($n == 0)
            return 0;
    
        if ($n == 1)
            return 1;
    
        return $this->fib($n - 1) + $this->fib($n - 2);
    }
}

$n = isset($argv[1]) ? $argv[1] : 30;

$fibonacci = new Fibonacci();
$result = $fibonacci->fib($n);

echo "fibonacci($n) = $result\n";
```

## Show Me the Code

### Client
In the client, the `fib()` method's underlying implementation is moved to the server.

In the absence of dependency injection (DI), the constructor instantiates the exchange.
The choice between named and nameless exchanges, and whether to specify the routing_key
is application-specific.
```php
<?php
// Fibonacci RPC client

require_once __DIR__ . '/vendor/autoload.php';

use VIPSoft\Amqp\RpcClient;

class Fibonacci
{
    private $client;

    public function __construct()
    {
        $connection = new \AMQPConnection();
        $connection->setHost('queue.dev');
        $connection->setLogin('guest');
        $connection->setPassword('guest');
        $connection->connect();

        $channel = new \AMQPChannel($connection);
        $channel->setPrefetchCount(1);

        $exchange = new \AMQPExchange($channel);

        $this->client = new RpcClient($exchange);
    }

    public function fib($n)
    {
        $queueName = 'rpc_queue';

        return $this->client->call('fibonacci', $n, $queueName);
    }
}

$n = isset($argv[1]) ? $argv[1] : 30;

$fibonacci = new Fibonacci();
$result = $fibonacci->fib($n);

echo "fibonacci($n) = $result\n";
```

### Server
In the server, we see the concrete implementation of the `fib()` method.

Again, the constructor instantiates the exchange. In contrast, using [ICBaseAmqpBundle](https://github.com/instaclick/ICBaseAmqpBundle) (or similar) for DI, would move the complexity to configuration and simplify the code.

```php
<?php
// Fibonacci RPC server

require_once __DIR__ . '/vendor/autoload.php';

use VIPSoft\Amqp\RpcServer;

class FibonacciServer
{
    private $queue;

    private function fib($n)
    {
        if ($n == 0)
            return 0;
    
        if ($n == 1)
            return 1;
    
        return $this->fib($n - 1) + $this->fib($n - 2);
    }

    public function __construct()
    {
        $connection = new \AMQPConnection();
        $connection->setHost('queue.dev');
        $connection->setLogin('guest');
        $connection->setPassword('guest');
        $connection->connect();

        $channel = new \AMQPChannel($connection);
        $channel->setPrefetchCount(1);

        $queueName = 'rpc_queue';

        $this->queue = new \AMQPQueue($channel);
        $this->queue->setName($queueName);
        $this->queue->declareQueue();

    }

    public function dispatch()
    {
        $server = new RpcServer($this->queue);
        $server->answer(
            function ($from, $service, $arguments) {
                switch ($service) {
                    case 'fibonacci':
                        return $this->fib($arguments);

                    default:
                        throw new \Exception('No such service');
                }
            }
        );
    }
}

$server = new FibonacciServer();
$server->dispatch();
```