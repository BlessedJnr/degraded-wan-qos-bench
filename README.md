# degraded-wan-qos-bench

Linux `tc netem` fault-injection benchmark measuring how high latency, jitter, and packet loss impact TCP, UDP telemetry, DSCP QoS prioritization, and WireGuard/IPsec tunnel recovery.

## Planned Deliverables (Week 4 Capstone)
- **Fault-Injection Scripts (`scripts/`):** Reproducible `tc netem` profiles simulating congested cellular/RF links (e.g., `120ms ± 40ms` jitter, `5%–10%` loss) and `iperf3`/telemetry runners.
- **QoS & Tunnel Configs (`configs/`):** OPNsense FQ-CoDel / DSCP shaping rules and WireGuard/IPsec keepalive tuning.
- **Benchmark Results (`results/`):** Throughput, jitter, and failover-recovery measurements supporting **Resilient Drone Link** and **Peo25** edge architectures.
