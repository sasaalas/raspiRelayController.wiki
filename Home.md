# 1. Overview
Project raspiRelayController provides executable 'relayController' which uses wiringPi to set relays on and off. Project provides also raspiRelayControllerListener -Python implementation which is a MQTT -listener and will listen topics 'home/garage/airCond' and 'home/garage/setHeating'. raspiRelayControllerListener then calls relayController -executable to set relays on or off.

# 2. Building wiringPiController
1. Run 'make' inside wiringPiController -folder. This will build relayController -executable
1. Configure runRemoteControlAir0.sh and runRemoteControlAir1.sh  to contain actual paths which point to relayController -excecutable

# 3. Running raspiRelayControllerListener
1. Configure raspiRelayControllerListener.py to contain broker user name and broker password.
1. Run 'pip3 install paho-mqtt'
1. Run 'python3 raspiRelayControllerListener.py --brokerUrl 192.168.0.2 --brokerPort 1883'