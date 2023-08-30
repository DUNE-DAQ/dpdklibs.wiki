Welcome to the dpdklibs wiki!

# Initial setup of Ethernet Readout hosts
In order to properly configure the readout unit (server) and the equipped Intel E810 NIC, please follow these instructions in order.

1. Configure IOMMU in the BIOS and ensure the IOMMU groups available in kernel logs. Instructions [here](https://github.com/DUNE-DAQ/dpdklibs/wiki/IOMMU-configuration)
2. Bind the DAQ NIC for DUNE-DAQ. Instructions [here](https://github.com/DUNE-DAQ/dpdklibs/wiki/DPDK-based-NIC-configuration-on-servers)