# Introduction
The following applies to SecureDNS **Terminal Edition** releases started from **v0.2 Alpha**.

1. Run the following command:

```powershell
sudo apt install libsodium-dev
vi /etc/systemd/system/securedns.service
```

2. Past the following `Unit File` & Replace `<Path>` with Working Directory:

```ini
[Unit]
Description=securedns

[Service]
WorkingDirectory=<Path>/securedns
ExecStart=<Path>/securedns/Texnomic.SecureDNS.Terminal

[Install]
WantedBy=multi-user.target
```

3. Change `AppSettings.json` Terminal Options Section As in [Wiki Page](https://github.com/Texnomic/SecureDNS/wiki/Terminal-Edition-Configuration#Terminal-Options)

4. Run the following command:

```powershell
sudo systemctl daemon-reload
sudo systemctl status securedns
sudo systemctl start securedns
```