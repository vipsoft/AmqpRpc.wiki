## About

Supervisor workers are processes that run under the control of supervisord. Its ability to automatically restart workers makes it a practical means of daemonizing the RPC server.

By default, supervisord sends SIGHUP to subprocesses. We can override this in the supervisord configuration using `stopsignal`.

> Note: PHP doesn't allow us to install a signal handler on `SIGKILL`.
 
References:

* [supervisord stopsignal](http://supervisord.org/configuration.html)
* [PHP pcntl_signal()](https://www.php.net/manual/en/function.pcntl-signal.php)

## Show Me the Code

### Worker (Server)

In the server, install the desired signal handler(s). 
```php
        pcntl_signal(SIGTERM, [$this, 'signalHandler']);
        pcntl_signal(SIGHUP,  [$this, 'signalHandler']);
        pcntl_signal(SIGINT,  [$this, 'signalHandler']);
        pcntl_signal(SIGQUIT, [$this, 'signalHandler']);
        pcntl_signal(SIGUSR1, [$this, 'signalHandler']);
        pcntl_signal(SIGUSR2, [$this, 'signalHandler']);
```

The signal handler may simply `exit` or perform some shutdown tasks. In this example, we'll set a flag to defer the shutdown tasks to the main loop.
```php
    public function signalHandler($signo, $siginfo)
    {
        $this->running = false;
    }
```

The significant changes to the server's main loop include:
* setting the read timeout (in seconds)
* calling the signal handlers

> Note: use `pcntl_signal_dispatch()` inside the loop if older than php < 7.1

```php
    public function dispatch($callback)
    {
        $server = new RpcServer($this->queue);
        $server->setReadTimeout(0.1); // 100 milliseconds

        $this->running = true;

        pcntl_async_signals(true);

        while ($this->running) {
            $server->answer($callback);
        }

        // ...
    }
```
