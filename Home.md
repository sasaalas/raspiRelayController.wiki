# 1. Overview
add description here

# 2. Building wiringPiController
1. Run 'make' inside wiringPiController -folder. This will build relayController -executable
1. Configure runRemoteControlAir0.sh and runRemoteControlAir1.sh  to contain actual paths which point to relayController -excecutable

# 3. Running raspiRelayControllerListener
1. Configure raspiRelayControllerListener.py to contain broker user name and broker password.
1. Run 'pip3 install paho-mqtt'
1. Run 'python3 raspiRelayControllerListener.py --brokerUrl 192.168.0.2 --brokerPort 1883'