# Example script that needs to be executed after every reboot of the server

```
#!/bin/bash

#echo "Set MTU for NIC ports..."
ifconfig ens6f1 mtu 9000

ifconfig ens6f1 down


echo "Add Hugepages on every NUMA node..."
dpdk-hugepages.py -c
echo 2048 > /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
echo 2048 > /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages
dpdk-hugepages.py -m

echo "Modprobe drivers..."
modprobe uio_pci_generic
modprobe vfio_pci

echo "Bind NIC port with VFIO-PCI..."
dpdk-devbind.py -u 0000:98:00.0
dpdk-devbind.py -u 0000:98:00.1
dpdk-devbind.py -b vfio-pci 0000:98:00.0
dpdk-devbind.py -b vfio-pci 0000:98:00.1

echo "Nuke permissions for HugeP and VFIO devs..."
chmod -R 777 /dev/hugepages
chmod -R 777 /dev/vfio

```