## 1 – Download the required files
1. Download the **Windows executable** or the **Linux package** : [Dynatrace Agent Releases](https://github.com/Phenisys/microsoft-teams-observability/releases/tag/agent)
2. Download the **configuration template** : [template_config.yaml](https://github.com/Phenisys/microsoft-teams-observability/blob/main/template_config.yaml)
3. Download the **license file** sent by email


## 2 – Edit the collector configuration
1. Put the collector and the configuration file in the directory of your choice.
2. Add your environnement details in the config.yaml.


## 3 – Run the collector
1. Create an **scheduled task** in windows or a **cron job** in Linux to start the collector at system startup

```jsx
Program : *"YourPath\Phenisys\Agent_MSTeams_windows_x64.exe”*  
Argument : *--config "YourPath\Phenisys\config.yaml”*
```