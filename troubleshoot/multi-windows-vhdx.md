# Multi Windows with virtual disk

## Main Windows installation from bootable usb

Windows 11 - 24H2  

Prepare a clean disk  
```batch
(as admin) > diskpart
list disk
select disk 0
clean
convert gpt
```

Create efi partition  
```batch
create partition efi size=100
format fs=fat32 quick label "efi"
```

Create Microsoft Reserved (MSR) partition  
```batch
create partition msr size=128
```

Create Windows Recovery Partition  
```batch
create partition primary size=500
set id=de94bba4-06d1-4d40-a16a-bfd50179d6ac
format quick fs=ntfs label="Recovery"
```

Create Windows partition  
```batch
create partition primary
format fs=ntfs quick label "host-disk"
assign letter c
list vol
```

Create and attach virtual disk
```batch
create vdisk file=c:\Win11Work.vhdx maximum=81920
select vdisk file=c:\Win11Work.vhdx
attach vdisk
```

Back to Windows installation   
 - Choose "Install Windows 11"  
 - Previous Version of Setup  
 - Install Now  
 - Customised installation (advanced)  
 - Choose 80GB partition  
 - Follow installation procedure until reboot  


## Reboot to install another Windows for Gaming  

Create and attach another virtual disk
```batch
(as admin) > diskpart
list vol
create vdisk file=c:\Win11Gaming.vhdx maximum=81920
select vdisk file=c:\Win11Gaming.vhdx
attach vdisk
exit
```

Back to Windows installation   
 - Choose "Install Windows 11"  
 - Previous Version of Setup  
 - Install Now  
 - Customised installation (advanced)  
 - Choose 80GB partition  
 - Follow installation procedure until reboot  

Define default OS  
	Run sysdm.cpl > Advanced

Rename OS in command line
	`bcdedit /set {current} "Windows 11 Gaming"`  
or by using EasyBCD


Enlarge virtual disk
```batch
(as admin) > diskpart
select vdisk file=D:\Win11Gaming.vhdx
expand vdisk maximum 102400
attach vdisk
list volume
select volume 3
extend
exit
```

Change disk signature of vhdx to avoid conflict  
```batch
PS > [guid]::NewGuid()
cc23b318-156e-473f-aa6e-517bf091a0f0
```

```batch
(as admin) > diskpart
select vdisk file=D:\Win11Gaming.vhdx
attach vdisk
uniqueid disk id=cc23b318-156e-473f-aa6e-517bf091a0f0
detach vdisk
exit
```
