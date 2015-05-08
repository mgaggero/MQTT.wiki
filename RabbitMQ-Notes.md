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