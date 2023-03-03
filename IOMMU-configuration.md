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

```
GRUB_CMDLINE_LINUX="<...> amd_iommu=on iommu=nopt"
```

```
grub2-mkconfig -o /boot/grub2/grub.cfg
```

### Check in kernel logs correct IOMMU settings
```
[root@np02-srv-001 ~]# cat /var/log/messages | grep -i IOMMU
Mar  3 10:49:56 np02-srv-001 kernel: Command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-4.18.0-448.el8.x86_64 root=/dev/mapper/sysvg-root ro crashkernel=auto rd.lvm.lv=sysvg/root console=ttyS0,115200 console=tty0 iommu=nopt
Mar  3 10:49:56 np02-srv-001 kernel: Kernel command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-4.18.0-448.el8.x86_64 root=/dev/mapper/sysvg-root ro crashkernel=auto rd.lvm.lv=sysvg/root console=ttyS0,115200 console=tty0 iommu=nopt
Mar  3 10:49:57 np02-srv-001 kernel: iommu: Default domain type: Translated (set via kernel command line)
Mar  3 10:49:57 np02-srv-001 kernel: iommu: DMA domain TLB invalidation policy: lazy mode 
Mar  3 10:49:57 np02-srv-001 dracut-cmdline[504]: Using kernel command line parameters: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-4.18.0-448.el8.x86_64 root=/dev/mapper/sysvg-root ro crashkernel=auto rd.lvm.lv=sysvg/root console=ttyS0,115200 console=tty0 iommu=nopt

```

