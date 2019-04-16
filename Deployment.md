## Head node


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