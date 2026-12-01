# degraded-wan-qos-bench

**Linux `tc netem` Degraded-WAN Fault Injection, DSCP QoS & Tunnel Failover Benchmark**

A reproducible Linux network-emulation benchmark suite measuring how high latency, jitter, and packet loss impact TCP throughput, UDP telemetry streams, **FQ-CoDel / DSCP QoS** prioritization, and **WireGuard / IPsec** tunnel recovery.

---

## Testbed Pipeline

```mermaid
flowchart LR
  Sender["Sender / Telemetry & iperf3 Client"] --> Netem["tc netem Fault Injector (Latency / Jitter / 5%-10% Loss)"]
  Netem --> QoS["OPNsense FQ-CoDel & DSCP QoS Shaping"]
  QoS --> Tunnel["WireGuard / IPsec Tunnel & Receiver"]
```

---

## Motivation

Built to empirically test edge resilience patterns for **Resilient Drone Link** (real-time telemetry integrity over lossy RF/cellular channels) and **Peo25** (offline-first synchronization and API recovery over unstable mobile/CGNAT networks).

---

## Planned Test Matrix

| Scenario | Emulated Link Condition (`tc netem`) | What Is Measured |
| :--- | :--- | :--- |
| **Baseline** | `0ms` delay, `0%` loss | Raw TCP (`iperf3`) & UDP baseline throughput + RTT |
| **Congested Cellular** | `120ms ± 40ms` jitter, `2%` loss | TCP throughput collapse vs. FQ-CoDel bufferbloat mitigation |
| **Degraded RF / Edge** | `150ms ± 50ms` jitter, `5%–10%` loss | DSCP `EF` telemetry prioritization under bulk saturation |
| **Tunnel Resilience** | `10%` burst loss + link flap | WireGuard vs. IPsec keepalive detection & reconnect time |

---

## Repository Structure

```text
degraded-wan-qos-bench/
├── scripts/        # Reproducible tc netem fault-injection & iperf3/telemetry benchmark runners
├── configs/        # OPNsense FQ-CoDel / DSCP traffic-shaper & WireGuard keepalive profiles
└── results/        # Benchmark logs, latency/loss tables & summary report
```

---

## Planned Deliverables (Week 4 Capstone)

- [ ] Parameterized `tc netem` fault-injection helper scripts (clean apply & reset)
- [ ] Automated `iperf3` + DSCP-marked UDP telemetry test runner
- [ ] OPNsense Traffic Shaper (FQ-CoDel + DSCP) reference configuration
- [ ] Comparative benchmark report & graphs in `results/`
