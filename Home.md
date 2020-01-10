# Installation Guide on Raspberry Pi

## Install Rasbian

Flash the latest [Raspbian](https://www.raspberrypi.org/downloads/raspbian/). One should configure a Wi-Fi connection at least during the installation.

Update the system's package list by `sudo apt update` then upgrade all installed packages to their latest versions by `sudo apt full-upgrade`.

## Install Home Center

Copy the latest [Release](https://github.com/iberisoft/HomeCenter/releases) to a temp folder then unzip the `linux-arm` folder's content to a deployment folder, e.g. `/home/pi/HomeCenter`.

## Make Home Center as Raspbian service

Run `sudo systemctl edit --full home-center` and enter/paste the following text into:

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

Run the service by `sudo systemctl run home-center`.

Enable the service to start on boot by `sudo systemctl enable home-center`.
