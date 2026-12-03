# Grafana Dashboards

[![Grafana](https://img.shields.io/badge/grafana-dashboard-F46800?logo=grafana)](https://grafana.com/)
[![Prometheus](https://img.shields.io/badge/prometheus-exporter-E6522C?logo=prometheus)](https://prometheus.io/)
[![License](https://img.shields.io/github/license/rfmoz/grafana-dashboards)](https://github.com/rfmoz/grafana-dashboards/blob/master/LICENSE)
[![Since](https://img.shields.io/badge/since-2017-blue)](https://github.com/rfmoz/grafana-dashboards)
[![GitHub stars](https://img.shields.io/github/stars/rfmoz/grafana-dashboards)](https://github.com/rfmoz/grafana-dashboards/stargazers)

## Prometheus data source requirements

The dashboards use `$__rate_interval`, which depends on the Prometheus data source's **Scrape interval**. It must match Prometheus's real `scrape_interval`; otherwise `rate()` panels can show `No data` at short ranges (e.g. 30m) while longer ranges work.

This is a **data source** setting, not a dashboard one. Set it in **Connections → Data sources → Prometheus → Advanced settings → Interval behaviour → Scrape interval** (older Grafana: **Configuration → Data sources → Scrape interval**); requires the org admin role. For provisioned data sources, set `jsonData.timeInterval` instead (Terraform: `json_data_encoded.timeInterval`). The real value is `global.scrape_interval` in `prometheus.yml` or Prometheus → **Status → Configuration**. If targets differ, use the longest one.

See Grafana's [`$__rate_interval` docs](https://grafana.com/docs/grafana/latest/datasources/prometheus/template-variables/#use-__rate_interval) and [troubleshooting](https://grafana.com/docs/grafana/latest/datasources/prometheus/troubleshooting/#scrape-interval-mismatch).

## Node Exporter Full

- For node_exporter
- Monitor Linux system.

Only requires the default job_name: node, add as many targets as you need in `/etc/prometheus/prometheus.yml`.

```yaml
  - job_name: node
    static_configs:
      - targets: ['localhost:9100']
```

Recommended for prometheus-node-exporter the arguments `--collector.systemd`, `--collector.processes`, `--collector.interrupts` and `--collector.tcpstat` because the dashboard uses some of their metrics. These collectors are disabled by default.

> - For prometheus-node-exporter v.0.16 or older, use `node-exporter-full-old.json`
> - Thanks to the [PCP project](http://pcp.io) for documenting the values reported by the kernel in `/proc` (in their `/pmdas/linux/help` src file mainly).



## Node Exporter BSD

- For node_exporter in BSD system
- Monitor BSD system.

Only requires a configured target under any `job_name`.



## HAProxy

- For HAProxy v.2 or above compiled with Prometheus support
- Monitor HAProxy service.

Only requires a configured target under any `job_name`.



## Apache Full

- Monitor Apache service.
- For [apache_exporter](https://github.com/Lusitaniae/apache_exporter)

Only requires a configured target under any `job_name`. For example:

```yaml
  - job_name: 'apache'
    static_configs:
        - targets:
           - server_hostname:9117
```

The Apache `mod_status` module must be enabled. The exporter scrapes `/server-status?auto` by default. Enable `ExtendedStatus On` to get accesses, bytes, duration, CPU and uptime metrics; without it the dashboard will only show a subset.

> Also available as [apache-http-mixin](https://github.com/grafana/jsonnet-libs/tree/master/apache-http-mixin) in Grafana jsonnet-libs.



## NFS Full

- For node_exporter on Linux.
- Monitor all NFS client and NFSd server values exported by node_exporter.

The `nfs` and `nfsd` collectors are enabled by default. If they have been disabled, start node_exporter with `--collector.nfs --collector.nfsd` (or remove `--no-collector.nfs` and `--no-collector.nfsd`).

NFS client metrics are only available on NFS clients, and NFSd metrics only on NFS servers. The dashboard variables only list hosts that export at least one `node_nfs_*` or `node_nfsd_*` metric.

The scrape configuration is the same as Node Exporter Full. It only requires the default `job_name: node`; add as many targets as you need in `/etc/prometheus/prometheus.yml`.



## BIND 9 Full

- For [prometheus-bind-exporter](https://github.com/prometheus-community/bind_exporter)
- Monitor BIND 9 service.

Required configuration in `/etc/bind/named.conf.options`:

```c++
statistics-channels {
  inet 127.0.0.1 port 8053 allow { 127.0.0.1; };
};
```

On Grafana, it only requires a configured target under any `job_name`. For example:

```yaml
  - job_name: 'bind'
    static_configs:
        - targets:
           - server_hostname:9000
```

Task stats (`bind_tasks_running`, `bind_worker_threads`) are not collected by default in bind_exporter 0.8.0. Start the exporter with `--bind.stats-groups=server,view,tasks` to populate the Tasks Running / Worker Threads panel. These stats are only available in BIND 9.18 and older.



## Unbound Full

- For [unbound_exporter](https://github.com/letsencrypt/unbound_exporter)
- Monitor Unbound DNS service.

Required configuration in `/etc/unbound/unbound.conf`:

```yaml
server:
        extended-statistics: yes

remote-control:
        control-enable: yes
        control-interface: /run/unbound.ctl
```

On Grafana, it only requires a configured target under any `job_name`. For example:

```yaml
  - job_name: 'unbound'
    static_configs:
        - targets:
           - server_hostname:9167
```
