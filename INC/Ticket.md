For **INC14663513**, I would **leave `egress-livelink` unchanged**. The gateway’s Traceflows matched the intended allow rules for both failing connections. What is still missing is a real packet observed **after SNAT**. `10.24.100.2` is the expected source, not an address demonstrated by any of the captures.

**Next action:** have Livelink initiate one connection from the pod while Atlas/NSX observes the actual egress interface. Start with `10.24.99.22:1883`: it is the cleaner test because the December 9 notes report that the same port was reachable from corporate WSL.

### 1. What the evidence establishes

I compared the BPK-DEBUG-POD-TEST-2026-12-08.txt[December 8 pod tests](sandbox:/workspace/scratch/9b09b5808d8d/upload/BPK-DEBUG-POD-TEST-2026-12-08.txt), BPK-ATLAS-REQUEST-TCPDUMP-2026-12-08.txt[December 8 packet capture](sandbox:/workspace/scratch/9b09b5808d8d/upload/BPK-ATLAS-REQUEST-TCPDUMP-2026-12-08.txt), BPK-ATLAS-REQUEST-2-ROUTE-TCPDUMP-2026-12-09.txt[December 9 route and packet capture](sandbox:/workspace/scratch/9b09b5808d8d/upload/BPK-ATLAS-REQUEST-2-ROUTE-TCPDUMP-2026-12-09.txt), and the three gateway Traceflows you pasted.

| Destination | What was observed | What it proves |
|---|---|---|
| `10.24.99.22:1883` — MQTT | Gateway Traceflow matched the HiveMQ allow rule and reported `ForwardedOutOfOverlay`. On December 9 the debug pod sent SYNs on three attempts, with retransmissions and no TCP reply visible. WSL reportedly connected. | The broker was reachable from at least one source, but the pod could not complete a handshake. This does not distinguish a forward-path drop, source-specific filtering, or a missing return path. |
| `10.24.99.20:49320` — Kepware | Gateway Traceflow matched the OPC UA allow rule and reported `ForwardedOutOfOverlay`. The debug pod also saw unanswered SYNs. WSL timed out on this port too. | Same symptom from the pod, but not necessarily the same cause. Ask the Kepware owner to confirm the listener and host firewall for `49320`. Working RDP on `.20:3389` does not validate OPC UA. |
| `10.24.99.134:1883` — cluster VIP | Antrea translated the destination to `100.64.1.36`, pod `livelink-system/envoy-oee-gateway-2rmhn`, and delivered it on worker `172.18.224.51` under `egress-base`. | **This is not a test of the external `10.24.99.0/24` route.** The connection succeeds through an in-cluster backend. |
| `10.50.78.77:12021` — external control | From debug pod `100.64.2.54`, all three attempts completed a TCP handshake. | External TCP works from that pod to *one other subnet*. The identical `ip route get` output proves the same **first hop** (`100.64.2.1`), not the same downstream route or NAT rule. |

Three details matter before escalating:

- **Use the right worker.** The application gateway `100.64.3.57` was on `172.18.224.53` (`…-lh9n5`). Both debug pods, `100.64.2.53` and `100.64.2.54`, were on `172.18.224.52` (`…-pjjbq`). Neither worker is automatically the final NAT point. Wesley is right that a **host-originated test** would exercise a different path. Jamil is asking for a **passive capture of pod-originated traffic**; those are compatible requests.
- **`100.64.0.4` is the last responding hop, not the proven drop point.** It falls inside the PodCIDR assigned to control-plane node `172.18.224.50`, but the supplied lookups did not identify it as a pod, Service, or node address. NSX can also use `100.64.x.x` addresses for T1–T0 transit links. Ask NSX to map both `172.18.224.49` and `100.64.0.4` to actual interfaces. The `*` hops do not identify where the TCP SYN was lost. I would not repeat the `443` trace to `.22` or `.20`: it does not test the allowed application ports. [knowledge.broadcom.com](https://knowledge.broadcom.com/external/article/452448/t1t0-router-link-ip-change-behavior-in-n.html?utm_source=chatgpt.com)
- **`Succeeded` means the Traceflow completed, not that MQTT or OPC UA connected.** Your manifests did not set `liveTraffic: true`; they traced injected packets. Neither external trace reports a translated source or a reply. Also, the December 9 capture heading omits `.20` although its packet lines clearly show `.20` SYNs. Use those lines as evidence of retries, but don’t claim that the filter ruled out all ICMP errors. [antrea.io](https://antrea.io/docs/main/docs/traceflow-guide/?utm_source=chatgpt.com)

### 2. Commands to run from Ubuntu/WSL

**First, confirm the context, current pod placement, and permissions.** Use the exact workload-cluster context, not the Supervisor context.

```bash
kubectl config get-contexts -o name

CTX='abpn1-atlas-prd'   # Change if your kubeconfig uses a different name
NS='livelink-ignition'
APP='livelink-ignition-gateway-0'
DBG='network-debug-pod-bpk3'
k() { kubectl --context="$CTX" "$@"; }

k auth whoami
k -n "$NS" get pod "$APP" "$DBG" -o wide --show-labels
k get namespace "$NS" --show-labels

k auth can-i list egresses.crd.antrea.io
k auth can-i get egresses.crd.antrea.io
k auth can-i create pods --subresource=exec -n "$NS"
```

If `bpk3` no longer exists, have the namespace owner identify the current approved debug pod. Don’t substitute a WSL-originated test. Your earlier `Forbidden` and later `can-i get: yes` make the identity/context check worthwhile. `get` and `list` are separate permissions; a forbidden list is **not** an empty list. [Kubernetes](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/?utm_source=chatgpt.com)

**Next, distinguish the allow policy from the SNAT configuration.** The GitOps procedure you pasted creates a `ClusterNetworkPolicy`. It authorizes traffic; it does not establish the SNAT address. An Antrea `Egress`, **if this cluster uses one**, is a separate resource and can send traffic through a different node. [antrea.io](https://antrea.io/docs/main/docs/egress/?utm_source=chatgpt.com)

```bash
k get clusternetworkpolicies.crd.antrea.io egress-livelink -o yaml

# Run if "can-i list" returned yes
k get egresses.crd.antrea.io \
  -o custom-columns='NAME:.metadata.name,CONFIGURED_IP:.spec.egressIP,EFFECTIVE_IP:.status.egressIP,EGRESS_NODE:.status.egressNode,POOL:.spec.externalIPPool'

# Use the actual Egress name from that list or from Atlas
EGR='replace-with-confirmed-egress-name'
k get egresses.crd.antrea.io "$EGR" -o yaml
```

Compare `spec.appliedTo` with the **namespace and pod labels** for both the gateway and debug pod. Same namespace alone is insufficient if there is also a pod selector. Record the effective IP and `status.egressNode` if populated. If there is no matching object, or your role cannot read it, ask Atlas **where this cluster actually performs SNAT**—on a node, at NSX, or in multiple stages. Do not assume the `Egress` has the same name as the allow policy.

**To check whether Kubernetes currently identifies the third hop**, use an exact IP lookup and EndpointSlices rather than the deprecated Endpoints output. Run these only if you have cross-namespace read access:

```bash
k get pods -A --field-selector=status.podIP=100.64.0.4 -o wide

k get endpointslices.discovery.k8s.io -A -o json |
  jq -r '.items[]
    | select(any(.endpoints[]?.addresses[]?;
                 . == "100.64.0.4" or . == "172.18.224.49"))
    | [.metadata.namespace, .metadata.name] | @tsv'
```

No match means no matching **current Kubernetes object in those lookups**. It does not exclude an NSX router interface.

**Finally, run one synchronized retry.** Have Atlas start observing **before** you run this. Prefer a normal retry from the actual gateway if Livelink can trigger it. Otherwise, use the verified debug pod and tell Atlas its current IP and worker. This opens one TCP connection per endpoint without sending application data:

```bash
for target in 10.24.99.22:1883 10.24.99.20:49320 10.50.78.77:12021; do
  printf '%s  %s\n' "$(date -u +%FT%TZ)" "$target"
  rc=0
  k -n "$NS" exec "$DBG" -c debug -- timeout 5 bash -c \
    'exec 3<>"/dev/tcp/$1/$2"' _ "${target%:*}" "${target#*:}" || rc=$?
  printf 'rc=%s\n' "$rc"
done
```

### 3. What to ask Wesley / Atlas / NSX

> For INC14663513, Livelink will generate the connections from the pod so its Antrea policy applies. Could Atlas/NSX identify the final SNAT point and capture both directions there during the same UTC window? Please report the source IP and port **after translation**, whether a SYN leaves for `10.24.99.22:1883` and `10.24.99.20:49320`, and whether a SYN-ACK or RST returns. We’ll include `10.50.78.77:12021` as the working external control. Please also identify the interfaces corresponding to `172.18.224.49` and `100.64.0.4`.

For the capture owner, this filter includes replies. **Do not use `dst` only or filter on the presumed `10.24.100.2` source**—that would hide the evidence if the translation is different.

```text
tcp and ((host 10.24.99.22 and port 1883) or
         (host 10.24.99.20 and port 49320) or
         (host 10.50.78.77 and port 12021))
```

**How to act on the result:** If the source is wrong **after the final NAT stage**, Atlas/NSX should inspect NAT rule matching. If the expected source leaves but nothing returns, correlate with the destination owner: **did the host receive the SYN, and did it send a SYN-ACK?** That separates a forward-path or listener issue from a return-path issue. If the reply reaches the NAT boundary but not the pod, investigate reverse NAT and forwarding back to the source worker. That evidence—not another allow rule—is what will narrow this incident.
