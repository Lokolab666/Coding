Some updates:
File yaml egress
# Brooklyn Park (abpn1-atlas-prd) LiveLink egress. Prod Confluent + EAM endpoints (reference-site parity).
apiVersion: crd.antrea.io/v1beta1
kind: ClusterNetworkPolicy
metadata:
  name: egress-livelink
spec:
  egress:
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-ignition"]
    enableLogging: true
    name: EAM Gateway Network (prod controller)
    to:
      - fqdn: gateway.ignition.aipmeccsdf-2-dev.eks.mdtcloud.io
      - fqdn: gateway.ignition.aipmeccsdf-prd.eks.mdtcloud.io
      - fqdn: k8s-hivemq-hivemqhi-632e5270eb-d65f7bf67328ef50.elb.us-east-1.amazonaws.com
      - fqdn: k8s-hivemq-hivemqhi-36fc0dafa1-2dca6ba1e9aff93d.elb.us-east-1.amazonaws.com
      - fqdn: lkc-mvzz9w-6m08yp.us-east-1.aws.glb.confluent.cloud
      - fqdn: lkc-pggvd5-ep51o.us-east-1.aws.glb.confluent.cloud
    ports:
      - protocol: TCP
        port: 8060
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-ignition"]
    enableLogging: true
    name: EAM HTTPS enrollment
    to:
      - fqdn: gateway.ignition.aipmeccsdf-2-dev.eks.mdtcloud.io
      - fqdn: gateway.ignition.aipmeccsdf-prd.eks.mdtcloud.io
      - fqdn: k8s-hivemq-hivemqhi-632e5270eb-d65f7bf67328ef50.elb.us-east-1.amazonaws.com
      - fqdn: k8s-hivemq-hivemqhi-36fc0dafa1-2dca6ba1e9aff93d.elb.us-east-1.amazonaws.com
      - fqdn: lkc-mvzz9w-6m08yp.us-east-1.aws.glb.confluent.cloud
      - fqdn: lkc-pggvd5-ep51o.us-east-1.aws.glb.confluent.cloud
    ports:
      - protocol: TCP
        port: 8043
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-ignition"]
    enableLogging: true
    name: Ignition leased licensing
    to:
      - fqdn: licensing.inductiveautomation.com
    ports:
      - protocol: TCP
        port: 443
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-ignition"]
    enableLogging: true
    name: Ignition module downloads
    to:
      - fqdn: files.inductiveautomation.com
    ports:
      - protocol: TCP
        port: 443
  # LDAPS is required for SSL-enabled domain controller auth.
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-ignition"]
    enableLogging: true
    name: LDAPS Server connection
    to:
      - fqdn: ent-ldaps-msp.ent.core.medtronic.com
      - fqdn: ent-ldaps-mst.ent.core.medtronic.com
    ports:
      - protocol: TCP
        port: 636
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-kafka", "livelink-device", "livelink-hivemq", "livelink-ignition"]
    enableLogging: true
    name: Confluent Cloud Kafka bootstrap (prod)
    to:
      - fqdn: lkc-mvzz9w-6m08yp.us-east-1.aws.glb.confluent.cloud
    ports:
      - protocol: TCP
        port: 9092
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-db"]
    enableLogging: true
    name: Livelink DB Kafka Connect to Confluent Cloud
    to:
      - ipBlock:
          cidr: 10.210.86.0/23
      - fqdn: lkc-pggvd5-ep51o.us-east-1.aws.glb.confluent.cloud
      - fqdn: lkc-mvzz9w-6m08yp.us-east-1.aws.glb.confluent.cloud
    ports:
      - protocol: TCP
        port: 9092
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-kafka", "livelink-device"]
    enableLogging: true
    name: Confluent Schema Registry (prod)
    to:
      - fqdn: psrc-zj6ny.us-east-2.aws.confluent.cloud
    ports:
      - protocol: TCP
        port: 443
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-kafka", "livelink-db"]
    enableLogging: true
    name: Explicit proxy
    to:
      - fqdn: acha1-wbc-vipexplicit.corp.medtronic.com
    ports:
      - protocol: TCP
        port: 8080
  # ── SCADA JDBC sink (TCP 5432) ─────────────────────────────────────────
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-kafka"]
    enableLogging: true
    name: SCADA PostgreSQL JDBC sink
    to:
      - fqdn: bpk.scada.medtronic.com
    ports:
      - protocol: TCP
        port: 5432
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-device", "livelink-ignition"]
    enableLogging: true
    name: Brooklyn Park Kepware / shopfloor IIoT (SITE_KEPWARE_CIDR)
    to:
      - ipBlock:
          cidr: 10.24.99.20/24
    ports:
      - protocol: TCP
        port: 22
      - protocol: TCP
        port: 502
      - protocol: TCP
        port: 102
      - protocol: TCP
        port: 2222
      - protocol: TCP
        port: 8085
      - protocol: TCP
        port: 8883
      - protocol: TCP
        port: 44818
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: CM MES EON PLC communications
    to:
      - ipBlock:
          cidr: 10.123.245.0/24
    ports:
      - protocol: TCP
        port: 44818
      - protocol: UDP
        port: 44818
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: Ignition PLC machine connectivity
    to:
      - ipBlock:
          cidr: 10.123.242.0/23
      - ipBlock:
          cidr: 10.123.244.0/23
      - ipBlock:
          cidr: 10.123.242.43/32
      - ipBlock:
          cidr: 10.123.242.33/32
      - ipBlock:
          cidr: 10.123.244.48/32
      - ipBlock:
          cidr: 10.123.244.45/32
      - ipBlock:
          cidr: 10.123.244.27/32
      - ipBlock:
          cidr: 10.123.245.206/32
      - ipBlock:
          cidr: 10.123.242.48/32
      - ipBlock:
          cidr: 10.123.242.100/32
      - ipBlock:
          cidr: 10.123.242.39/32
      - ipBlock:
          cidr: 10.123.242.37/32
      - ipBlock:
          cidr: 10.123.244.43/32
      - ipBlock:
          cidr: 10.123.244.41/32
      - ipBlock:
          cidr: 10.123.244.37/32
    ports:
      - protocol: TCP
        port: 9600
  # Cutover: v2 Ignition connects to the v1 HiveMQ broker on the legacy prod server (BrooklynPark).
  - action: Allow
    appliedTo:
    - namespaceSelector:
        matchExpressions:
          - key: "kubernetes.io/metadata.name"
            operator: "In"
            values: ["livelink-ignition"]
    enableLogging: true
    name: v1 HiveMQ MQTT (v2 Ignition to legacy broker)
    to:
      - ipBlock:
          cidr: 10.24.99.22/32
    ports:
      - protocol: TCP
        port: 1883
      - protocol: TCP
        port: 8883

  # Cutover parity with v1 Ignition: OPC UA to Kepware
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: Brooklyn Park Kepware OPC UA (MSPM7AAPPS0271)
    to:
      - ipBlock:
          cidr: 10.24.99.20/32
      - fqdn: mspm7aapps0271.cere.medtronic.com
      - fqdn: mspm7aapps0271.cfrf.medtronic.com
    ports:
      - protocol: TCP
        port: 4840
      - protocol: TCP
        port: 4841
      - protocol: TCP
        port: 4842
      - protocol: TCP
        port: 4843
      - protocol: TCP
        port: 4844
      - protocol: TCP
        port: 4845
      - protocol: TCP
        port: 4846
      - protocol: TCP
        port: 4847
      - protocol: TCP
        port: 4848
      - protocol: TCP
        port: 49320
      - protocol: TCP
        port: 62541

  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: Ignition PostgreSQL communication
    to:
      - fqdn: livelink-db-01-rw.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink-db-platform-rw.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink-db-site-custom-rw.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink-db-timescaledb-rw.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink-db-01-ro.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink-db-platform-ro.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink-db-site-custom-ro.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink-db-timescaledb-ro.abpn1-atlas-prd.tkg.mdtcloud.io
    ports:
      - protocol: TCP
        port: 5432

  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: Ignition to HiveMQ MQTT
    to:
      - fqdn: hivemq.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: mqtt.bpk.livelink.medtronic.com
    ports:
      - protocol: TCP
        port: 1883

  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: Ignition Brooklyn Park IIOT VLAN communications
    to:
      - fqdn: livelink.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: egress.abpn1-atlas-prd.tkg.mdtcloud.io
    ports:
      - protocol: TCP
        port: 44818
      - protocol: UDP
        port: 44818
      - protocol: TCP
        port: 8883
      - protocol: TCP
        port: 102
      - protocol: TCP
        port: 2222
      - protocol: TCP
        port: 502
      - protocol: TCP
        port: 8085
      - protocol: TCP
        port: 1883
      - protocol: TCP
        port: 4840
      - protocol: TCP
        port: 4841
      - protocol: TCP
        port: 4842
      - protocol: TCP
        port: 4843
      - protocol: TCP
        port: 4844
      - protocol: TCP
        port: 4845
      - protocol: TCP
        port: 4846
      - protocol: TCP
        port: 4847
      - protocol: TCP
        port: 4848
      - protocol: TCP
        port: 443
      - protocol: TCP
        port: 5432
      - protocol: TCP
        port: 9092
      - protocol: TCP
        port: 49320
      - protocol: TCP
        port: 80
      - protocol: TCP
        port: 62541

  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-hivemq"]
    enableLogging: true
    name: Ignition to HiveMQ Brooklyn Park (Perfusion)
    to:
      - fqdn: hivemq.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: egress.abpn1-atlas-prd.tkg.mdtcloud.io
      - fqdn: livelink.abpn1-atlas-prd.tkg.mdtcloud.io
      - ipBlock:
          cidr: 10.24.99.22/32
    ports:
      - protocol: TCP
        port: 1883
      - protocol: TCP
        port: 1892
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-hivemq"]
    enableLogging: true
    name: HiveMQ to Ignition
    to:
      - ipBlock:
          cidr: 10.24.99.0/24
      - ipBlock:
          cidr: 10.49.68.0/24
      - ipBlock:
          cidr: 10.123.222.0/24
    ports:
      - protocol: TCP
        port: 1883
      - protocol: UDP
        port: 1883
  # mspm1bdb0009.ent.core.medtronic.com
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: Ignition data collector database
    to:
      - ipBlock:
          cidr: 10.48.39.45/32
      - fqdn: mspm1bdb0009.ent.core.medtronic.com
    ports:
      - protocol: UDP
        port: 1434
      - protocol: TCP
        port: 1433
      - protocol: TCP
        port: 1434
      - protocol: TCP
        port: 41433

  # msplap1563
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition", "livelink-db"]
    enableLogging: true
    name: Dynatrace ActiveGate connectivity
    to:
      - ipBlock:
          cidr: 10.49.24.163/32
    ports:
      - protocol: TCP
        port: 9999

  # v1 eDHR connection jdbc:oracle MFGDHR
  - action: Allow
    appliedTo:
      - namespaceSelector:
          matchExpressions:
            - key: "kubernetes.io/metadata.name"
              operator: "In"
              values: ["livelink-ignition"]
    enableLogging: true
    name: Brooklyn Park eDHR Oracle (mspldb425)
    to:
      - ipBlock:
          cidr: 10.50.78.77/32
      - fqdn: mspldb425.corp.medtronic.com
    ports:
      - protocol: TCP
        port: 12021

  priority: 80
  tier: atlas-tenants


---

**Subject: NSX routing overlap on `abpn1-T1` (INC14663513). Return traffic to Supervisor SNAT IP 10.24.100.2 is dropped**

**Context**
- The vSphere with Tanzu cluster **`abpn1-atlas-prd`** (Supervisor namespace `abpn1-prod-ns`) can't connect to two VMs on the NSX segment `abpn1-nsx-t-net-10-24-99-0_25`:
  - 10.24.99.22 (`msplap1488`, MQTT), TCP 1883
  - 10.24.99.20 (`MSPM7AAPPS0271`, Kepware), TCP 49320
- Outbound traffic from the cluster leaves through the namespace Tier-1 `t1-domain-c318497…-abpn1-prod-ns-rtr`. That T1 SNATs it to **10.24.100.2** (rule `nat-abpn1-prod-ns`, SNAT Any → 10.24.100.2).
- The flow path: worker nodes 172.18.224.52 and .53 → prod namespace T1 (SNAT to 10.24.100.2) → `abpn1-T0` → `abpn1-T1` (gateway 10.24.99.1) → the VMs.

**Testing and results**

| Test | Result |
|---|---|
| TCP from worker node 172.18.224.52 to 10.24.99.22:1883 and 10.24.99.20:49320 | **Times out.** conntrack shows `SYN_SENT [UNREPLIED]`. Retested 2026-12-11, still failing. |
| TCP from the same node and SNAT IP to 10.50.78.77:12021 | **Works.** |
| NSX Live Traffic Analysis, worker VM to `msplap1488` TCP 1883 | The SYN is NATed to **10.24.100.2** (NAT rule ID 536881174), passes the DFW and the Edge Firewall on `abpn1-T1`, and is **Delivered to `msplap1488`**. |
| Packet capture at the worker VM vNIC | 9 SYNs sent. **No SYN-ACK, RST or ICMP** returned. |
| DFW rules 34944 and 34927 | Both allow source 10.24.100.2 to these VMs. |
| From 10.24.99.20: `tracert -d 10.24.100.2` | Hop 1 is 10.24.99.1, then **"10.24.99.1 reports: Destination host unreachable"**. |
| From corporate PCs (10.49.84.x) to both VMs | Works. The replies follow `abpn1-T1`'s default route. |

**Forwarding tables (FIB)**

`abpn1-T1` (both the SR and the DR):
```
0.0.0.0/0        via 100.64.0.0   (abpn1-T0)
10.24.99.0/25    connected
10.24.99.128/25  connected
10.24.100.0/25   connected  (10.24.100.1/32)   <-- overlaps the SNAT IP
```
`abpn1-T0` (correct):
```
10.24.100.0/25    via 100.64.0.1  (abpn1-T1)
10.24.100.1/32    via 100.64.0.3
10.24.100.2/32    via 100.64.0.5  (abpn1-prod-ns T1)
10.24.100.3/32    via 100.64.0.7  (abpn1-dev-ns T1)
10.24.100.128/27  via 100.64.0.9
```
Route advertisement on the prod namespace T1 is enabled (All NAT IPs, Connected, LB VIP).

**Analysis**
- `abpn1-T1` has a connected segment, **10.24.100.0/25 (gateway 10.24.100.1)**, and that range contains the Supervisor SNAT IPs 10.24.100.2 (prod) and 10.24.100.3 (dev).
- When 10.24.99.20 or .22 replies to 10.24.100.2, `abpn1-T1` treats the address as a local host on that segment. It can't resolve it, so it returns ICMP "host unreachable" and never forwards the reply to `abpn1-T0`, even though the T0 has the correct /32 route.
- That explains why only replies that have to pass through `abpn1-T1` fail. Sources outside the /25, such as corporate PCs, and destinations behind the T0, such as 10.50.78.77, work.
- There is also a second overlap: 10.24.100.1 is `abpn1-T1`'s interface address, and the T0 also routes it as a /32 to another T1 (next hop 100.64.0.3).
- The segment with gateway 10.24.100.1/25 is `<segment name>`.

**Ask**
1. Confirm with this edge CLI check on ABPN1-EN01:
   ```
   get logical-routers
   vrf <abpn1-T1 SR>
   get forwarding 10.24.100.2
   ```
   I expect it to show a connected route for 10.24.100.0/25.
2. Fix the overlap. Either option works:
   - **Preferred:** remove or re-IP the 10.24.100.0/25 segment on `abpn1-T1`, after checking what is attached to it.
   - **Workaround:** add a No-SNAT exception for 10.24.99.0/25 in the Supervisor namespace network settings. One already exists for 10.24.99.128/25. If you take this route, update DFW rules 34944 and 34927 to allow 172.18.224.48/28 in place of 10.24.100.2.
3. Tell me when it's done, so I can retest from a worker node.

**Impact:** Every Supervisor namespace whose SNAT IP is in 10.24.100.0/25 (prod .2, dev .3) can't receive replies from hosts behind `abpn1-T1` (10.24.99.0/24).

---

I have the `abpn1-T1` and `abpn1-T0` forwarding table CSVs, the Live Traffic Analysis results and the packet captures, and can share them in the chat if they ask.

**About the file you have open:** `antrea_clusternetworkpolicy_egress-livelink.yaml` already allows 10.24.99.20, and the Antrea Traceflow confirmed that policy passes the traffic. Leave it as it is.