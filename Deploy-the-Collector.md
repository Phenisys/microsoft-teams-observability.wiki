# 1 – Download the required files
1. Download the **Windows executable** or the **Linux package** : [Microsoft Teams Observability Agent Releases](https://github.com/Phenisys/microsoft-teams-observability/releases/tag/agent)
   1. This bash script provide you unattended download and installation for Linux environment : [Unattended script for download and installation on Linux](https://github.com/Phenisys/microsoft-teams-observability/blob/main/linux/Install_service_for_ms-teams-observability-agent.sh)
2. Download the **configuration template** : [template_config.yaml](https://github.com/Phenisys/microsoft-teams-observability/blob/main/template_config.yaml)
3. Retrieve your **license file** via [our trial form](https://phenisys.notion.site/17b56c8e31f7806b8cd4e0debfe539fb?pvs=105).


# 2 – Edit the collector configuration
1. Put the collector, the configuration file and the licence file in the directory of your choice.
2. Add your environnement details in the config.yaml.


# 3 – Run the collector
## On Linux
```jsx
/YourPath/Phenisys/Agent_MSTeams --config "YourPath/Phenisys/config.yaml”
```

## On Windows
```jsx
C:\YourPath\Phenisys\Agent_MSTeams_windows_x64.exe --config "YourPath\Phenisys\config.yaml”
```


# 4 – Service automation

## On Linux
To ensure the collector runs at system startup, we recommend to create a service for systemd.
* [Create-Service bash script example](https://github.com/Phenisys/microsoft-teams-observability/blob/main/linux/Install_service_for_ms-teams-observability-agent.sh)

## On Windows
To ensure the collector runs at system startup, you can create a **scheduled task** on Windows.
* [Create-Scheduled-Task Powershell script example](https://github.com/Phenisys/microsoft-teams-observability/blob/main/windows/Create-Scheduled-Task.ps1)

