### Ensure IOMMU is on in the BIOS
AMD:
Called IOMMU

Intel:
Called VT-d

### Kernel parameters for correct IOMMU settings
Needs to be Translated mode:

```bash
vi /etc/default/grub
```

add `iommu=nopt`

On AMD:

```
GRUB_CMDLINE_LINUX="<...> amd_iommu=on iommu=nopt"
```

On Intel:

```
GRUB_CMDLINE_LINUX="<...> intel_iommu=on"
```

Then:

```
grub2-mkconfig -o /boot/grub2/grub.cfg
```

**ATTENTION:** With minor kernel 5.14.0-362.13.1.el9_3.x86_64, the kernel arguments passed were not respected by grub2-mkconfig.
We needed to use grubby, as explained on [RHEL docs](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/managing_monitoring_and_updating_the_kernel/configuring-kernel-command-line-parameters_managing-monitoring-and-updating-the-kernel).

Example for `np04-srv-031`:

```
grubby --update-kernel=ALL --args="nohz_full=2,3,66,67,4,5,68,69,34,35,98,99,36,37,100,101 isolcpus=domain,managed_irq,2,3,66,67,4,5,68,69,34,35,98,99,36,37,100,101"
```


### Check in kernel logs correct IOMMU settings
Look for iommu group additions in the kernel logs:

```
[root@np02-srv-001 ~]# cat /var/log/messages | grep -i iommu
...
Mar  7 14:17:27 np02-srv-001 kernel: pci 0000:e1:00.1: Adding to iommu group 125
Mar  7 14:17:27 np02-srv-001 kernel: pci 0000:e2:00.0: Adding to iommu group 126
Mar  7 14:17:27 np02-srv-001 kernel: pci 0000:e2:00.2: Adding to iommu group 127
Mar  7 14:17:27 np02-srv-001 kernel: pci 0000:e3:00.0: Adding to iommu group 128
Mar  7 14:17:27 np02-srv-001 kernel: pci 0000:e3:00.2: Adding to iommu group 129
...
```

### Binding Intel X710 or X722 10GbE NICs with VFIO
We encountered a problem on Alma9 for binding 10Gb Intel NICs with the vfio-pci driver.
Found a workaround on [StackOverflow](https://stackoverflow.com/questions/65503836/unable-to-bind-intel-nic-x710).

If VT-D is not enabled in BIOS and kernel command line (grub option), the work around is to use 

```
echo 1 > /sys/module/vfio/parameters/enable_unsafe_noiommu_mode
```

To be investigated what is this parameter! 