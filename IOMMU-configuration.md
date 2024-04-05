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
echo 1 > /sys/module/vfio/parameters/enable_unsafe_noiommu_mode, then follow the above steps.
```

To be investigated what is this parameter! 