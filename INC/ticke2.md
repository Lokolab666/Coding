I have a issue with this cluster. I can do kubectl commands in WSL (Wesley is my leader)
From the livelink-ignition-gateway-0 pod (worker 172.18.224.53, egress SNAT 10.24.100.2), the cluster VIP 10.24.99.134 answers, but every other host in 10.24.99.0/24 times out (e.g. 10.24.99.22:1883, 10.24.99.20:49320). Other subnets work (10.50.78.77:12021 connects in 7 ms). Antrea policy and the NSX firewall allow the traffic, so this looks like a routing or SNAT return-path issue. Please check the SNAT and return path for 10.24.99.0/24 and run a Traceflow from the worker node to 10.24.99.22:18

My team did:
Hi Merrick, Wesley, Good Morning!!,

 

We got an INC([INC14663513](https://medtronicprod.service-now.com/incident.do?sys_id=b5fb6edd2f459f5c4598297e8ea4e345&sysparm_record_target=incident&sysparm_record_row=1&sysparm_record_rows=258&sysparm_record_list=assignment_group%3D8911a80747493a102074e1dc416d436f%5EORDERBYDESCnumber)) related to the abpn1-atlas-prd cluster livelink gateway pod connection to the `10.24.99.22:1883` and `10.24.99.20:49320`.

 

Customer is reporting connectivity timeouts from `livelink-ignition-gateway-0` (`100.64.3.57`) on worker `172.18.224.53` to:

- `10.24.99.22:1883`
- `10.24.99.20:49320`
We verified the Antrea `egress-livelink` policy is realized, applied to the pod, and contains explicit allow rules for those destinations. **Connectivity tests from the pod show both endpoints time out**. As a comparison, a** TCP connection** to `10.24.99.134:1883` from the **same pod is established successfully**.

 

**Jamil from Livelink Team **has asked us to check the egress SNAT and return route for `10.24.99.0/24`, and to verify on the egress node whether traffic is leaving with source `10.24.100.2`.

 

 From the cluster side, we have confirmed the policy and pod-level behavior, but we cannot validate the node-level egress/SNAT path with our current access. Could you help whether our team verify the SNAT/return path or if fails the scope of our work?

Thanks

Vijay

Wesley reply:
 So our RBAC model is based around teams owning a namespace. To do a comprehensive test, that team would need to launch a container like netshoot in the namespace they want to test from, so that the egress rules would apply. They can either so that via gitops, or request you be added to their AD group which owns the namespace so that they can do it.

 
I know we don't have a narrowly scoped role that allows for creating a pod and exec only, so we'd have to give their group edit if they don't have that already on their namespaces for that cluster.




Jamil's ask is specifically to run a short tcpdump on the worker node hosting `livelink-ignition-gateway-0` (node `172.18.224.53`) while they generate traffic to `10.24.99.22:1883` and `10.24.99.20:49320`. They want to verify whether the SYN leaves the node and what source IP it uses (`10.24.100.x`). We have already validated the Antrea policy and pod-level connectivity behavior

____Could your side run a short tcpdump on the worker node hosting the livelink-ignition-gateway-0 pod while we test? Filter on dst 10.24.99.22 and 10.24.99.20 (ports 1883 and 49320). We need to know whether the SYN leaves the node, and with which source IP (SNAT 10.24.99.x?). It reaches 10.24.99.134 fine but not .22 or .20, so we suspect the return path or SNAT. We can run the test on a call, whenever suits.

 

 They should test from a container, running a command like that on the host would bypass Antrea and therefore be an incomplete test

 Please let them know they should create a pod with tooling like tcptraceroute, ping, etc installed and use that

User: The customer did the next:
- see the files txt
- descriotion
Ran a netshoot pod in livelink-ignition on abpn1 (egress-livelink applied). SYNs to 10.24.99.22:1883 and 10.24.99.20:49320 leave the pod and retransmit with no reply. 10.24.99.134 completes the handshake. tcptraceroute: 100.64.2.1, 172.18.224.49, 100.64.0.4, then nothing. Could you check what 100.64.0.4 is and capture on it (or the node/T1 egress) for dst 10.24.99.22 and .20? We want to see the SNAT source IP and whether any reply comes back. check file


Some commands and their replies into the cluster
 kubectl get nodes -o wide
NAME                                                 STATUS   ROLES           AGE   VERSION            INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION       CONTAINER-RUNTIME
abpn1-atlas-prd-ttzq7-2kkrj                          Ready    control-plane   54d   v1.34.1+vmware.1   172.18.224.55   <none>        Ubuntu 22.04.5 LTS   5.15.0-160-generic   containerd://2.1.4+vmware.3-fips
abpn1-atlas-prd-ttzq7-btbzd                          Ready    control-plane   54d   v1.34.1+vmware.1   172.18.224.54   <none>        Ubuntu 22.04.5 LTS   5.15.0-160-generic   containerd://2.1.4+vmware.3-fips
abpn1-atlas-prd-ttzq7-cklnj                          Ready    control-plane   54d   v1.34.1+vmware.1   172.18.224.50   <none>        Ubuntu 22.04.5 LTS   5.15.0-160-generic   containerd://2.1.4+vmware.3-fips
abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-5kxvb   Ready    <none>          54d   v1.34.1+vmware.1   172.18.224.51   <none>        Ubuntu 22.04.5 LTS   5.15.0-160-generic   containerd://2.1.4+vmware.3-fips
abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-lh9n5   Ready    <none>          54d   v1.34.1+vmware.1   172.18.224.53   <none>        Ubuntu 22.04.5 LTS   5.15.0-160-generic   containerd://2.1.4+vmware.3-fips
abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-pjjbq   Ready    <none>          54d   v1.34.1+vmware.1   172.18.224.52   <none>        Ubuntu 22.04.5 LTS   5.15.0-160-generic   containerd://2.1.4+vmware.3-fips
mesac2@CPC-mesac-4BM7S:~$ kubectl get nodes -o custom-columns=NAME:.metadata.name,IP:.status.addresses[0].address,PODCIDR:.spec.podCIDR
NAME                                                 IP              PODCIDR
abpn1-atlas-prd-ttzq7-2kkrj                          172.18.224.55   100.64.5.0/24
abpn1-atlas-prd-ttzq7-btbzd                          172.18.224.54   100.64.4.0/24
abpn1-atlas-prd-ttzq7-cklnj                          172.18.224.50   100.64.0.0/24
abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-5kxvb   172.18.224.51   100.64.1.0/24
abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-lh9n5   172.18.224.53   100.64.3.0/24
abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-pjjbq   172.18.224.52   100.64.2.0/24
mesac2@CPC-mesac-4BM7S:~$ kubectl get pods -A -o wide | grep -E ' 100\.64\.0\.4 | 172\.18\.224\.49 '
mesac2@CPC-mesac-4BM7S:~$ kubectl get svc,endpoints -A | grep -E '100\.64\.0\.4|172\.18\.224\.49'
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
mesac2@CPC-mesac-4BM7S:~$ kubectl get egress                                   # cluster-scoped
Error from server (Forbidden): egresses.crd.antrea.io is forbidden: User "sso:[mesac2@ent.core.medtronic.com](mailto:mesac2@ent.core.medtronic.com)" cannot list resource "egresses" in API group "crd.antrea.io" at the cluster scope
mesac2@CPC-mesac-4BM7S:~$ kubectl get egress egress-livelink -o yaml           # egressIP, egressNode, appliedTo
Error from server (Forbidden): egresses.crd.antrea.io "egress-livelink" is forbidden: User "sso:[mesac2@ent.core.medtronic.com](mailto:mesac2@ent.core.medtronic.com)" cannot get resource "egresses" in API group "crd.antrea.io" at the cluster scope
mesac2@CPC-mesac-4BM7S:~$ kubectl get externalippool -o yaml                   # pool containing 10.24.100.2
apiVersion: v1
items: []
kind: List
metadata:
  resourceVersion: ""
Error from server (Forbidden): externalippools.crd.antrea.io is forbidden: User "sso:[mesac2@ent.core.medtronic.com](mailto:mesac2@ent.core.medtronic.com)" cannot list resource "externalippools" in API group "crd.antrea.io" at the cluster scope

Wesley reply:
I would recommend tcptraceroute on port 443 as well so you can see which hop the traffic stops after
 
I don't believe tcptraceroute is limited by SNAT, but I'd have to research that
 

 Reply:
Ran your tcpdump filter inside the pod while retrying (output in the attached file). Pod 100.64.2.53 sends SYN to 10.24.99.22:1883 and retransmits (1s, 3s), no reply. 10.24.99.134:1883 completes the handshake. In-pod capture is pre-SNAT so we can't show the translated source. Could you run your node-level tcpdump on abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-pjjbq while we retry? Pod is network-debug-pod-bpk2 in livelink-ignition. Tell us when you're ready and we'll fire the retries (10.24.99.22:1883 and 10.24.99.20:49320). tcptraceroute 443 gets no hops because our policy doesn't allow 443 to those IPs, only 1883 passes.

And check the file

 kubectl auth can-i create traceflows.crd.antrea.io
Warning: resource 'traceflows' is not namespace scoped in group 'crd.antrea.io'

yes
mesac2@CPC-mesac-4BM7S:~$ kubectl auth can-i get egresses.crd.antrea.io
Warning: resource 'egresses' is not namespace scoped in group 'crd.antrea.io'

yes

kubectl apply -f - <<'EOF'
apiVersion: crd.antrea.io/v1beta1
kind: Traceflow
metadata:
  name: tf-gw-99-22
spec:
  source: {namespace: livelink-ignition, pod: livelink-ignition-gateway-0}
  destination: {ip: 10.24.99.22}
  packet:
    ipHeader: {protocol: 6}
    transportHeader: {tcp: {dstPort: 1883, flags: 2}}
  timeout: 30
---
apiVersion: crd.antrea.io/v1beta1
kind: Traceflow
metadata:
  name: tf-gw-99-20
spec:
  source: {namespace: livelink-ignition, pod: livelink-ignition-gateway-0}
  destination: {ip: 10.24.99.20}
  packet:
    ipHeader: {protocol: 6}
    transportHeader: {tcp: {dstPort: 49320, flags: 2}}
  timeout: 30
---
apiVersion: crd.antrea.io/v1beta1
kind: Traceflow
metadata:
  name: tf-gw-99-134
spec:
  source: {namespace: livelink-ignition, pod: livelink-ignition-gateway-0}
  destination: {ip: 10.24.99.134}
  packet:
    ipHeader: {protocol: 6}
    transportHeader: {tcp: {dstPort: 1883, flags: 2}}
  timeout: 30
EOF

sleep 35
for t in tf-gw-99-22 tf-gw-99-20 tf-gw-99-134; do
  echo "=== $t"; kubectl get traceflow $t -o jsonpath='{.status.phase}{"\n"}'
  kubectl get traceflow $t -o yaml | sed -n '/^status:/,$p'
done

=== tf-gw-99-22

Succeeded

status:

  phase: Succeeded

  results:

  - node: abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-lh9n5

    observations:

    - action: Forwarded

      component: SpoofGuard

      srcPodIP: 100.64.3.57

    - action: Forwarded

      component: NetworkPolicy

      componentInfo: EgressRule

      networkPolicy: AntreaClusterNetworkPolicy:egress-livelink

      networkPolicyRule: v1 HiveMQ MQTT (v2 Ignition to legacy broker)

    - action: ForwardedOutOfOverlay

      component: Forwarding

      componentInfo: Output

    timestamp: 1796834916

  startTime: "2026-12-09T16:48:34Z"

=== tf-gw-99-20

Succeeded

status:

  phase: Succeeded

  results:

  - node: abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-lh9n5

    observations:

    - action: Forwarded

      component: SpoofGuard

      srcPodIP: 100.64.3.57

    - action: Forwarded

      component: NetworkPolicy

      componentInfo: EgressRule

      networkPolicy: AntreaClusterNetworkPolicy:egress-livelink

      networkPolicyRule: Brooklyn Park Kepware OPC UA (MSPM7AAPPS0271)

    - action: ForwardedOutOfOverlay

      component: Forwarding

      componentInfo: Output

    timestamp: 1796834916

  startTime: "2026-12-09T16:48:34Z"

=== tf-gw-99-134

Succeeded

status:

  phase: Succeeded

  results:

  - node: abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-lh9n5

    observations:

    - action: Forwarded

      component: SpoofGuard

      srcPodIP: 100.64.3.57

    - action: Forwarded

      component: LB

      pod: livelink-system/envoy-oee-gateway-2rmhn

      translatedDstIP: 100.64.1.36

    - action: Forwarded

      component: NetworkPolicy

      componentInfo: EgressRule

      networkPolicy: AntreaClusterNetworkPolicy:egress-base

      networkPolicyRule: allow-internal-k8s-network

    - action: Forwarded

      component: Forwarding

      componentInfo: Output

      tunnelDstIP: 172.18.224.51

    timestamp: 1796834916

  - node: abpn1-atlas-prd-worker-node-pool-xcnvb-sks9c-5kxvb

    observations:

    - action: Received

      component: Forwarding

    - action: Delivered

      component: Forwarding

      componentInfo: Output

    timestamp: 1796834916

  startTime: "2026-12-09T16:48:34Z"
 

This is the egress rule creation
Look the info about egress rule creation
## Procedure

1. Get the required information from the requester, ServiceNow, or the Application Traffic Pattern sheet.
2. Clone the repository. Then create a branch from `main`, and switch to that branch.
3. Go to this folder in the cluster repository:

```
cluster/customer-components/cluster-scoped
```
4. In that folder, find the file `antrea_clusternetworkpolicy_egress-{team name}.yaml`. If the file doesn't exist, create it with that exact name. Edit the file. This example uses the sample data from the preceding table:

```
apiVersion: crd.antrea.io/v1beta1
kind: ClusterNetworkPolicy
metadata:
    name: egress-livelink-mecc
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
    name: Egress rule for MECC V2
    to:
    - fqdn: stg.mecc.livelink.medtronic.com
        ports:
        - protocol: TCP
            port: 443
    priority: 80
    tier: atlas-tenants
```
5. Push the changes to GitLab, and create a merge request.
6. Add the reviewer or approver that the request names.
7. After the merge request has approval, merge the branch into `main`.




