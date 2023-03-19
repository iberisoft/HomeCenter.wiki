# Installation Guide on [Raspberry Pi](https://www.raspberrypi.com/)

## Install [Raspberry Pi OS](https://www.raspberrypi.com/software/)

Flash the latest [Raspberry Pi OS](https://www.raspberrypi.com/software/).

Update the system's package list then upgrade all installed packages to their latest versions:
```
sudo apt update
sudo apt full-upgrade
```

## Install HomeCenter

Copy the latest [Release](https://github.com/iberisoft/HomeCenter/releases), the file ending with `linux-arm` to a deployment folder, e.g. `/home/pi/HomeCenter`. Make the web service executable:
```
sudo chmod +x HomeExplorer
```

## Running HomeCenter

HomeCenter can simply run as console applications:
```
./HomeExplorer --urls http://*:5000
```

## Make HomeCenter a Service

To create the service, run:
```
sudo systemctl edit --force --full home-center
```

Enter/paste the following text in the opened editor:

```ini
[Unit]
Description=Home automation project

[Service]
WorkingDirectory=/home/pi/HomeCenter
ExecStartPre=/bin/sleep 5
ExecStart=/home/pi/HomeCenter/HomeExplorer --urls http://*:5000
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
