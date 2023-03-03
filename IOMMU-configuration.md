### Ensure IOMMU is on in the BIOS
AMD:
Intel:

This documentation assumes that you are using an Intel E810-C card, on a Linux RHEL8 based operating system. (Instructions might differ for Mellanox/NVIDIA Connect-X 100G and 10G OCP NICs.)

### Kernel parameters for correct IOMMU settings
Needs to be Translated mode:

### Check in kernel logs correct IOMMU settings
```
[root@np02-srv-001 ~]# cat /var/log/messages | grep -i IOMMU
Mar  3 10:49:56 np02-srv-001 kernel: Command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-4.18.0-448.el8.x86_64 root=/dev/mapper/sysvg-root ro crashkernel=auto rd.lvm.lv=sysvg/root console=ttyS0,115200 console=tty0 iommu=nopt
Mar  3 10:49:56 np02-srv-001 kernel: Kernel command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-4.18.0-448.el8.x86_64 root=/dev/mapper/sysvg-root ro crashkernel=auto rd.lvm.lv=sysvg/root console=ttyS0,115200 console=tty0 iommu=nopt
Mar  3 10:49:57 np02-srv-001 kernel: iommu: Default domain type: Translated (set via kernel command line)
Mar  3 10:49:57 np02-srv-001 kernel: iommu: DMA domain TLB invalidation policy: lazy mode 
Mar  3 10:49:57 np02-srv-001 dracut-cmdline[504]: Using kernel command line parameters: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-4.18.0-448.el8.x86_64 root=/dev/mapper/sysvg-root ro crashkernel=auto rd.lvm.lv=sysvg/root console=ttyS0,115200 console=tty0 iommu=nopt

```

