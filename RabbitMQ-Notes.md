### Install the latest RabbitMQ version on Ubuntu

```
sudo apt-add-repository 'deb http://www.rabbitmq.com/debian/ testing main'
wget https://www.rabbitmq.com/rabbitmq-signing-key-public.asc
sudo apt-key add rabbitmq-signing-key-public.asc
sudo apt-get update
sudo apt-get install rabbitmq-server
```

### Enable the Web-Console
```
sudo rabbitmq-plugins enable rabbitmq_management
```

### Enable the MQTT Plugin
```
sudo rabbitmq-plugins enable rabbitmq_mqtt
```

### Disable the TCP AMQP plain port (5672)
Open (or create, if it does not already exist) the file _/etc/rabbitmq/rabbitmq.config_
```
sudo vi /etc/rabbitmq/rabbitmq.config
```
and change (or add) the line:
```
{tcp_listeners, []},
```
The file should look like this:
```
[
    {rabbit, [
        {tcp_listeners, []},
    ]}
].
```
