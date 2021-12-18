# Getting Started

Download the latest Jar [here](https://serverstats.diced.me/download)

## Bukkit/Spigot/Paper & BungeeCord/Waterfall/Velocity etc
1. Move the jar into `plugins/`
2. Restart/Reload your Server
3. ServerStats is up! Learn more about how to configure [here](Configuration)

## Fabric
1. Move the jar into `mods/`
2. Get [Farbic Carpet by Gnembon](https://github.com/gnembon/fabric-carpet) which is used to get TPS & MSPT
3. Restart the Server
4. ServerStats is up! Learn more about how to configure [here](Configuration)

# Prometheus Scraper
Add ServerStats's exporter to your existing Prometheus by doing this:
```yml
scrape_configs:
  - job_name: 'mc'
    static_configs:
    - targets: ['localhost:8000'] # replace this with whatever you configured
```
After you set this up, you might want to hook this up to Grafana, which you can find out about [here](Grafana)