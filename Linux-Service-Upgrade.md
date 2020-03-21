_Running important scripts as a systemd service on the raspi_

## Synopsis
Previously there had been some bash script written to start up the Rover-Controller script. Something went wrong with this so it has been changed to a _Linux Service_ that starts on raspi-boot. 

### [Creating A Service](https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6)
1. go to /etc/systemd/system
  - `cd /etc/systemd/system/`
2. create a service file
  - `vim <my_service>.service`
3. Write configuration for your service (see next section)


### [The Controller Service]( https://github.com/UofSSpaceTeam/New-Member-Project/blob/master/Controller/MiniRoverController.py)
The Controller service is in charge of creating a connection to the Xbox controller, reading it's input data, modifying, and sending that data via GPIO on the pi to the servos that drive the wheels of the mini rover.
**TODO Check raspi to ensure the following settings
```
[Unit]
Description=Rover Controller script

[Service]
Type=simple
Restart=always
User=raspi
ExecStart=/usr/bin/env python3 /home/raspi/MiniRover/Controller/MiniRoverController.py
```
### [The Temperature Service](https://github.com/UofSSpaceTeam/New-Member-Project/blob/polar-challenge/TemperatureSensor/ArduinoTemp.py) (coming soon)
The Temperature service is in charge of connecting to the Arduino running all of our sensors. A Serial connection is made between the raspi and the arduino, the arduino sends a string containing the read data, which the service logs to a csv file.
**TODO Check raspi to ensure the following settings
```
[Unit]
Description=Rover Temperature monitoring script

[Service]
Type=simple
Restart=always
User=raspi
ExecStart=/usr/bin/env python3 /home/raspi/MiniRover/TemperatureSensor/ArduinoTemp.py
```

### References
* https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6