# http://mosquitto.org 

# mosquitto install 
`$> brew install mosquitto`

# mosquitto start 
`$> brew services start mosquito`

# configuration

`$> vi .profile`

`export MOSQUITTO_HOME=/usr/local/Cellar/mosquitto/1.4.14`

`export PATH=${PATH}:$MOSQUITTO_HOME/bin`

# mosquitto test 

`$> mosquitto_sub -h localhost -t /mytopic/1`

`$> mosquitto_pub -h localhost -t /mytopic/1 -m "Hello MQTT test"`

