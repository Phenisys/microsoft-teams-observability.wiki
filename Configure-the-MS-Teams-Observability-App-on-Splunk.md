# Configuration

1. MS Teams Observability app includes a "MS Teams Configuration" dashboard that lists step-by-step installation procedures for both the Agent and the App.
![](../blob/main/src/assets/images/Splunk/App_%235_Configuration.png?raw=true)


2. MS Teams Observability app needs a dedicated Splunk HEC, that routes data to the `ms_teams` index. Follow [this documentation](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector) to do it.

3. (optional) Some dashboards use a SubnetToSite lookup to map MS Teams users to your sites. To get accurate visualization, update it.