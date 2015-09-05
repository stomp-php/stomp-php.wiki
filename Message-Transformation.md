You can use PHP Stomp client to send your arrays as Map Messages. This functionality only works with ActiveMQ at the moment, but it is something that will be addressed with upcoming Stomp 1.1 specification. 
You can learn more about existing ActiveMQ message transformation functionality [here](http://activemq.apache.org/stomp.html#Stomp-Messagetransformations).

If you want to send a map message, you should add transformation header to your send() command, like this

```php
$body = array('city' => 'Belgrade', 'name' => 'Dejan');
$header = array();
$header['transformation'] = 'jms-map-json';
$mapMessage = new StompMessageMap($body, $header);
$stomp->send('/queue/test', $mapMessage);
```

Currently, only jms-map-json value is supported and it will convert your array to JSON. On the ActiveMQ side, the message will be transformed to JMS MapMessage.

If you wish to receive map messages in your PHP client, you should provide transformation header to your subscribe command, like this

```php
$stomp->subscribe('/queue/test', array('transformation' => 'jms-map-json'));
$message = $stomp->readFrame();

if ($message !== null) {
    echo "Received array: "; 
    print_r($message->map);
    // mark the message as received in the queue
    $stomp->ack($message);
} else {
    echo "Failed to receive a message\n";
}
```

In this case, broker will transform JMS MapMessage to JSON, which will converted to PHP array by the client.

The full example of the PHP Stomp client security and exceptions handling can be found in [`examples/transformation.php`](https://github.com/stomp-php/stomp-php/blob/master/examples/transformation.php).