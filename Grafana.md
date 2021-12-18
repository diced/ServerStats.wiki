# Grafana
Visualizing your stats in Grafana

## Adding Prometheus Data Source
1. Click on **Data Sources** under **Configuration**

![](https://i.diced.cf/u/gag0rm.png)

2. Click on **Add data source**

![](https://i.diced.cf/u/lmdq9o.png)

3. Click on **Select** on the Prometheus card

![](https://i.diced.cf/u/JAP7Y6.png)

4. Configure the URL to the Prometheus you setup earlier that scrapes ServerStats's exporter (the HTTP URL should not be ServerStats's exporter, but should be the Prometheus server it self)

![](https://i.diced.cf/u/uVMRuq.png)

5. Click on **Import** under the **Dashboard** section.

![](https://i.diced.cf/u/fiAbj7.png)

6. Copy the contents of [Example Dashboard](https://raw.githubusercontent.com/diced/ServerStats/trunk/example-grafana-dashboard.json) into the **Import panel via JSON**

![](https://i.diced.cf/u/NvzNP0.png)

7. Click load

![](https://i.diced.me/u/iFoHcf.png)

8. Enjoy your stats on Grafana!

![](https://i.diced.cf/u/u1xJLh.png)