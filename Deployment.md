## Head node

### Intel i40e Kernel Module

The CentOS 7 doesn't ship with the latest version of the Intel i40e kernel module. To ensure compatibility with the latest chipset revisions, the module should be upgraded. The latest version can be located at, [Intel's Sourceforge project site](https://sourceforge.net/projects/e1000/files/i40e%20stable/). The following example uses module version 2.7.29, however the steps should be the same for newer versions.

    wget https://cfhcable.dl.sourceforge.net/project/e1000/i40e%20stable/2.7.29/i40e-2.7.29.tar.gz
    tar zxf i40e-2.7.29.tar.gz
    cd i40e-2.7.29/
    cd src
    make install
    reboot

**NOTE:** The above steps must be performed after any kernel upgrades. First reboot into the new kernel, build the module, then reboot.

## Computing nodes

### UEFI Boot

Computing nodes should be configured to boot using UEFI. The necessary settings may be named or located in different places, depending on the specific system board. Below is an example for the X11DDW-L.

* Advanced > PCIe/PCI/PnP Configuration:
  * CPU1-AOM.... EFI
  * RSC-R1UW.... EFI

* Boot:
  * Boot mode select: UEFI  	
  * Boot Option #1: UEFI Network
  * Boot Option #2: UEFI Hard Disk