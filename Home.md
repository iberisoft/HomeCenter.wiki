# Installation Guide on [Raspberry Pi](https://www.raspberrypi.org/)

## Install [Raspbian](https://www.raspberrypi.org/downloads/raspbian/)

Flash the latest [Raspbian](https://www.raspberrypi.org/downloads/raspbian/). One should configure a Wi-Fi connection at least during the installation.

Update the system's package list then upgrade all installed packages to their latest versions:
```
sudo apt update
sudo apt full-upgrade
```

## Install Home Center

Copy the latest [Release](https://github.com/iberisoft/HomeCenter/releases) to a temp folder then unzip the `linux-arm` folder's content to a deployment folder, e.g. `/home/pi/HomeCenter`. Make the web service executable by `sudo chmod +x HomeExplorer`.

## Make Home Center as Raspbian Service

Run `sudo systemctl edit --force --full home-center` and enter/paste the following text into:

```
[Unit]
Description=Home automation project

[Service]
WorkingDirectory=/home/pi/HomeCenter
ExecStartPre=/bin/sleep 5
ExecStart=/home/pi/HomeCenter/HomeExplorer
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=home-center
User=pi
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_PRINT_TELEMETRY_MESSAGE=false

[Install]
WantedBy=multi-user.target
```

Run the service:
```
sudo systemctl start home-center
```

It can stop/restart by `stop` and `restart` commands correspondingly.

Enable the service to start on boot:
```
sudo systemctl enable home-center
```

View the service log:
```
sudo journalctl -u home-center -f
```

## Install [Zigbee2mqtt](https://www.zigbee2mqtt.io/)

Install Node.js and some other components:
```
sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs git make g++ gcc
```

Clone the zigbee2mqtt repo and make it accessible for user pi:
```
sudo git clone https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt
sudo chown -R pi:pi /opt/zigbee2mqtt
```

Install dependencies:
```
cd /opt/zigbee2mqtt
npm ci
```

It is possible to run zigbee2mqtt manually by `npm start` although making it as service is preferred.

## Install [MQTT](http://mqtt.org/) Broker

Install [Eclipse Mosquitto](https://mosquitto.org/) - the most popular MQTT broker:
```
sudo apt install -y mosquitto
```

## Make [Zigbee2mqtt](https://www.zigbee2mqtt.io/) as Raspbian Service

Run `sudo systemctl edit --force --full zigbee2mqtt` and enter/paste the following text into:

```
[Unit]
Description=zigbee2mqtt
After=network.target

[Service]
ExecStart=/usr/bin/npm start
WorkingDirectory=/opt/zigbee2mqtt
StandardOutput=inherit
StandardError=inherit
Restart=always
User=pi

[Install]
WantedBy=multi-user.target
```

Run the service:
```
sudo systemctl start zigbee2mqtt
```

Enable the service to start on boot:
```
sudo systemctl enable zigbee2mqtt
```

View the service log:
```
sudo journalctl -u zigbee2mqtt -f
```
