This guide explains how to install and configure the MS Teams Observability Agent as a systemd service on Linux distributions.

## Prerequisites

- Root or sudo access
- Systemd-based Linux distribution
- The following files:
  - `Agent_MSTeams` (the agent binary)
  - `my_custom_config.yaml` (your configuration file)

## Installation Steps

1. **Prepare the Files**
   - Ensure binary file is in a good location for a linux service. Ex : /opt/ms-teams-observability/
   - Make the binary executable:
     ```bash
     chmod +x Agent_MSTeams_ubuntu_xxx.bin
     ```

2. **Run the service option**
   ```bash
   sudo Agent_MSTeams_ubuntu_xxx.bin --config path/to/my_custom_config.yaml --enable_boot_start
   ```

   The script will:
   - Create the user ms-teams-observability-agent
   - Set appropriate ownership of the binary folder
   - Install and configure the systemd service
   - Enable and start the service

## Verification

After installation, verify the service status:
```bash
systemctl status ms-teams-observability-agent.service
```

## Service Management

Common service management commands:

```bash
# Start the service
sudo systemctl start ms-teams-observability-agent.service

# Stop the service
sudo systemctl stop ms-teams-observability-agent.service

# Restart the service
sudo systemctl restart ms-teams-observability-agent.service

# Check service status
sudo systemctl status ms-teams-observability-agent.service

# View service logs
sudo journalctl -u ms-teams-observability-agent.service
```

## Troubleshooting

If the service fails to start:

1. Check the service status:
   ```bash
   systemctl status ms-teams-observability-agent.service
   ```

2. View the service logs:
   ```bash
   journalctl -u ms-teams-observability-agent.service
   ```

3. Verify file permissions:
   ```bash
   ls -l /opt/ms-teams-observability/
   ```

4. Ensure the configuration file is valid:
   ```bash
   cat path/to/my_custom_config.yaml
   ```

## Uninstallation

To remove the service:

```bash
sudo Agent_MSTeams_ubuntu_xxx.bin --config path/to/my_custom_config.yaml --disable_boot_start

# Optionally remove the installation directory
sudo rm -rf /opt/ms-teams-observability/
```

## Notes

- The service is configured to restart automatically on failure
- The service starts after the network is available
- Logs are available through journalctl 