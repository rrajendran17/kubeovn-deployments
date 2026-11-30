# Known Issue: Traffic on Kube-OVN VLAN (Underlay) Subnets Is Sent Untagged

**Applies to:** Harvester v1.10.0 (Kube-OVN v1.17.0)

In Harvester v1.10.0, traffic on Kube-OVN subnets that use a VLAN of a provider network leaves the node without a VLAN tag. You must apply the workaround described on this page after creating each VLAN (underlay) subnet.

This issue affects:

- [Pure Underlay Networking](pure-underlay-networking.md)
- External networks used by [VPC NAT Gateway](kubeovn-vpc-nat-gateway.md), [VPC Egress Gateway](kubeovn-vpc-egress-gateway.md), and [BGP](kubeovn-bgp.md).

## Before You Begin

Run the commands on a Harvester node that has `kubectl` access to the cluster.

Each command executes `ovn-nbctl` in the `ovn-central` pod that is the leader of the OVN Northbound (NB) database. Kube-OVN identifies this pod using the label `ovn-nb-leader=true`. You do not need to open a shell inside the pod.

Verify that exactly one leader pod is available:

```bash
kubectl -n kube-system get pods -l app=ovn-central,ovn-nb-leader=true
```

## Issue Details

**GitHub issue:** [kube-ovn#12438](https://github.com/kubeovn/kube-ovn/issues/12438)

### Symptoms

VMs and gateway pods attached to a Kube-OVN subnet configured with a VLAN of a provider network may fail to start or experience connectivity issues.

The `virt-launcher` or gateway pod events may show an error similar to the following:

```text
CNI execution failed; ... network <ip>/<mask> with gateway <gw> is not ready for interface <iface>
after 200 checks: resolve MAC address of <gw> timeout: read packet <mac>: i/o timeout
```

Additionally, when capturing packets on the uplink NIC, ARP requests are observed leaving the node without an 802.1Q VLAN tag.

### Root Cause

Kube-OVN v1.17.0 uses OVN 26.03, which reads the VLAN tag of a localnet port from the `tag_request` field.

However, Kube-OVN v1.17.0 sets only the `tag` field and does not populate `tag_request`. As a result, the localnet port does not have the expected VLAN tag configured.

This issue is fixed upstream in [kube-ovn#7903](https://github.com/kubeovn/kube-ovn/pull/7903).

## Workaround

Set the `tag_request` field on the localnet port for each affected VLAN subnet.

Replace `<subnet-name>` with the name of the Kube-OVN subnet and `<vlan-id>` with its VLAN ID.

```bash
kubectl -n kube-system exec $(kubectl -n kube-system get pods -l app=ovn-central,ovn-nb-leader=true -o name) -- \
  ovn-nbctl set logical_switch_port localnet.<subnet-name> tag_request=<vlan-id>
```

**Example:**

For a subnet named `subnetexternal` configured with VLAN ID `2017`:

```bash
kubectl -n kube-system exec $(kubectl -n kube-system get pods -l app=ovn-central,ovn-nb-leader=true -o name) -- \
  ovn-nbctl set logical_switch_port localnet.subnetexternal tag_request=2017
```

### Verify the Configuration

Run the following command to verify that the `tag_request` field is populated with the expected VLAN ID for each localnet port:

```bash
kubectl -n kube-system exec $(kubectl -n kube-system get pods -l app=ovn-central,ovn-nb-leader=true -o name) -- \
  ovn-nbctl --columns=name,tag,tag_request find logical_switch_port type=localnet
```

After applying the workaround, restart the affected VMs and gateway pods to restore connectivity.

### Important Notes

- Apply this workaround only once for each VLAN subnet.
- You must repeat this procedure for every VLAN subnet that you create or re-create.
- The configuration is stored in the OVN Northbound database and persists across node reboots.
- If you change the VLAN ID of a subnet, you must manually update `tag_request` to the new VLAN ID. Otherwise, traffic will continue to use the old VLAN.
- After upgrading to a Kube-OVN version that includes the upstream fix, no manual cleanup is required. The fixed version populates the same field.
