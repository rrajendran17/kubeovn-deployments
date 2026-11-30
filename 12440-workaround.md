# Known Issue: SNAT Through a VPC NAT Gateway Stops Working on Underlay External Networks

**Applies to:** Harvester v1.10.0 (Kube-OVN v1.17.0)

In Harvester v1.10.0, SNAT through a VPC NAT Gateway stops working a few minutes after the gateway starts when the external network is a Kube-OVN underlay VLAN subnet.

You must apply the workaround described on this page once per cluster before using a VPC NAT Gateway.

## Before You Begin

Run the commands on this page from a Harvester node that has `kubectl` access to the cluster.

Each command executes `ovn-nbctl` in the `ovn-central` pod that is the leader of the OVN Northbound (NB) database. Kube-OVN identifies this pod using the label `ovn-nb-leader=true`. You do not need to open a shell inside the pod.

To verify that the command finds the leader pod, run:

```bash
kubectl -n kube-system get pods -l app=ovn-central,ovn-nb-leader=true
```

The command should return exactly one pod.

## Issue Details

**GitHub issue:** [harvester#12440](https://github.com/harvester/harvester/issues/12440)

### Symptoms

This issue affects VPC NAT Gateways when the external network is an underlay VLAN subnet.

VMs can reach external addresses (for example, `8.8.8.8`) immediately after the gateway pod starts. However, when the ARP entry for the gateway's external IP expires on the upstream router, connectivity stops and does not recover.

The upstream router sends ARP requests for the external IP, but the gateway pod never receives them.

### Root Cause

Kube-OVN v1.17.0 introduces the OVN NB option `bcast_arp_nd_req_flood`, which defaults to `false`.

With this setting, OVN forwards broadcast ARP requests received from a localnet port only for IP addresses listed on a logical switch port.

The external IP address of a VPC NAT Gateway pod is not listed on a logical switch port. Consequently, OVN drops the ARP requests destined for that IP address, preventing the upstream router from resolving the gateway's external MAC address.

For more information, see the upstream issue [kubeovn/kube-ovn#8095](https://github.com/kubeovn/kube-ovn/issues/8095).

## Workaround

Enable broadcast ARP flooding to restore the behavior of Kube-OVN v1.16.1.

Run the following command:

```bash
kubectl -n kube-system exec $(kubectl -n kube-system get pods -l app=ovn-central,ovn-nb-leader=true -o name) -- \
  ovn-nbctl set NB_Global . options:bcast_arp_nd_req_flood=true
```

### Verify the Configuration

Run the following command to verify that broadcast ARP flooding is enabled:

```bash
kubectl -n kube-system exec $(kubectl -n kube-system get pods -l app=ovn-central,ovn-nb-leader=true -o name) -- \
  ovn-nbctl get NB_Global . options:bcast_arp_nd_req_flood
```

The command should return:

```text
true
```

### Important Notes

- Apply this workaround only once per cluster.
- The `bcast_arp_nd_req_flood` option is global and stored in the OVN Northbound database.
- The configuration persists across node reboots.
- No additional configuration is required for individual VPC NAT Gateways.
