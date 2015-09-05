The simplest example shows how you can connect to the ActiveMQ message broker and send/receive a message 
from the queue.

```php
<?php

require_once('Stomp.php');

$stomp = new Stomp('tcp://localhost:61613');
$stomp->connect();

$stomp->send('/queue/test', 'test');
echo "Sent message with body 'test'\n";

$stomp->subscribe('/queue/test');

$message = $stomp->readFrame();

// do what you want with the message
if ($message !== null) {
    echo "Received message with body '$message->body'\n";
    $stomp->ack($message);
} else {
    echo "Failed to receive a message\n";
}

$stomp->disconnect();
```

After the execution this script should print

```shell
$ php first.php 
Sent message with body 'test'
Received message with body 'test'
```

and it shows how easy it is to do asynchronous messaging using Stomp.