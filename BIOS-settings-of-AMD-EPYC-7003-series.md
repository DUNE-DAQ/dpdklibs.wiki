### Intro and prerequisites 
Always ensure that the selected motherboard, CPU and chipset combination is compatible with the selected COTS NIC card. If you are unsure, please get in touch with readout developers before you test with a potentially incompatible server.

This documentation assumes that you are using an Intel E810-C card, on a Linux RHEL8 based operating system. (Instructions might differ for Mellanox/NVIDIA Connect-X 100G and 10G OCP NICs.)

### Installation
1. As presented in the server & motherboard user's manual, connect the NIC to a PCIe slot, whith sufficient PCIe version and lanes available.

### BIOS settings
[Following the manual ](https://www.amd.com/en/server-docs/data-plane-development-kit-dpdk-tuning-guide-for-amd-epyc-7003-series-processors) ensure the following options:

| Name | Value |Description|
|---|---|---|
| Local APIC Mode  | X2APIC  |   |
| SMT Control  | Enable  | Opposite value than the manual suggest. We want SMT! |
| NPS  | **TO BE TESTED** | Desired Sub-NUMA clustering varies based on the amount of devices connected to the server. |
| 
