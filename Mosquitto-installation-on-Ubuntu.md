```
sudo apt-get install software-properties-common python-software-properties
sudo apt-add-repository ppa:mosquitto-dev/mosquitto-ppa
sudo apt-get update
sudo apt-get install mosquitto
```

```
sudo apt-get install uuid-dev
sudo apt-get install libc-ares-dev
sudo apt-get install libwebsockets-dev

wget wget http://mosquitto.org/files/source/mosquitto-1.4.1.tar.gz
tar zxvf mosquitto-1.4.1.tar.gz
cd mosquitto-1.4.1/

sed -i -e 's/WITH_WEBSOCKETS:=no/WITH_WEBSOCKETS:=yes/' config.mk

make
sudo make install
sudo cp  service/upstart/mosquitto.conf /etc/init/
sudo cp mosquitto.conf /etc/mosquitto/

sudo adduser --quiet --system --no-create-home --home /var/lib/mosquitto --shell /usr/sbin/nologin mosquitto
```