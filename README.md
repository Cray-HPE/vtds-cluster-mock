# vtds-cluster-mock

A mock Cluster Layer implementation for the Virtual Test Development
System (vTDS).

## Description

This layer provides the Cluster API without creating a cluster. It
processes the Cluster configuration the way a real Cluster Layer does
and serves the result through the Cluster API, but it does not create
Virtual Nodes, deploy Virtual Networks or run anything on the Virtual
Blades. It has two uses:

- **All-mock stacks.** With the mock Provider, Platform and Application
  layers (see `vtds-mock.yaml` in
  [vtds-configs](https://github.com/Cray-HPE/vtds-configs)), it lets you
  exercise the vTDS Core and layer plumbing quickly and at no cost.
- **Blade-only deployments.** With a real Provider layer, it gives an
  Application layer a Cluster layer that deploys nothing. The
  `vtds-application-testrunner` layer uses it so that its platform is
  simply a deployed project with one or more instances, without Virtual
  Nodes or Virtual Networks it does not need (see
  `vtds-openchami-test-runner.yaml` in `vtds-configs`).

### What `prepare` does

`prepare` is the only operation that does real work. It requires the
Provider layer's Virtual Blades API. It then:

1. connects a "host blade network" to every blade of every blade class.
   All blades get the first host address of the network's CIDR (`.1`)
   and every Virtual Node instance gets a static address from the rest
   of the CIDR, with the hostname suffix `-host-blade`;
2. expands node class inheritance and removes interfaces, disks and
   partitions marked `delete: true`;
3. assigns a random MAC address (KVM prefix `52:54:00`) to every
   interface of every node, keeping any addresses already configured;
4. removes networks marked `delete: true` and adds an `endpoint_ips` list
   (the blade addresses on the network's Blade Interconnect) to each
   remaining network.

### Lifecycle behavior

After `prepare`, the other operations only log a message to standard
error:

| Operation  | Output                              |
|------------|-------------------------------------|
| `validate` | `INFO: Validating vtds-cluster-mock` |
| `deploy`   | `INFO: deploying vtds-cluster-mock`  |
| `remove`   | `INFO: removing vtds-cluster-mock`   |

(Unlike the other mock layers, which print to standard output without
the `INFO:` prefix.) Each raises an error if `prepare` has not been
called first.

### Known limitations

- Every Cluster API method has at least a minimal implementation. Node
  names come from `node_naming.node_names` or are generated from
  `node_naming.base_name`; `set_node_hostname()` is the same as setting
  the node name because hostnames are derived from node names.
- Nothing is created, so connections to Virtual Nodes are not usable.
- The base configuration is not empty: it contains an example network
  and an example node class that are *not* disabled (see below), so the
  merged configuration describes three Virtual Nodes that are never
  deployed. Override or delete them in your overlay if a consumer reads
  the node classes.
- The mock does not check that the blade class named in a node class
  exists.

## Configuration

The base configuration contains the same structure as a real Cluster
Layer, as an annotated example:

- `host_blade_network`: the blade-local network (`hostbladenet`,
  `10.234.0.0/16`) on Blade Interconnect `mock-interconnect`;
- `networks.example_network` (`examplenet`, `10.254.0.0/16`);
- `node_classes.ubuntu_24_04_node`, three nodes on blade class
  `mock_blade` (the mock Provider's blade class) with the example network interfaces, disks and boot
  image.

The comments in the file say the example network and the example
interface are disabled with `delete: true`; in the file the network and
`host_blade_network` have `delete: false`, so they are active. The base
configuration uses the mock Provider's names (`mock_blade` and
`mock-interconnect`), so the all-mock stack is self-consistent; when
using another Provider, override these in an overlay.

## Using the layer

The layer requires Python 3.10 or later and is published on PyPI.
Select it as the Cluster Layer in your vTDS core configuration.

From PyPI:

```yaml
core:
  layers:
    cluster:
      package: vtds-cluster-mock
      module: vtds_cluster_mock
      source_type: pypi
      metadata:
        version: null    # null means the latest release
```

From GitHub:

```yaml
core:
  layers:
    cluster:
      package: vtds-cluster-mock
      module: vtds_cluster_mock
      source_type: git
      metadata:
        url: "git@github.com:Cray-HPE/vtds-cluster-mock.git"
        version: null    # null means the main branch
```
