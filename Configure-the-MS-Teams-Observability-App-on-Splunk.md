# Configuration

1. MS Teams Observability app includes a "MS Teams Configuration" dashboard that lists step-by-step installation procedures for both the Agent and the App.
![image](https://github.com/user-attachments/assets/44070397-e2d7-4960-ba48-14f50902ff71)


2. MS Teams Observability app needs a dedicated Splunk HEC, that routes data to the `ms_teams` index. Follow [this documentation](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector) to do it.

3. (optional) Some dashboards use a SubnetToSite lookup to map MS Teams users to your sites. To get accurate visualization, update it.