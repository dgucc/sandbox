# Diskpart

(as admin) **diskpart** : manage computer’s drives (discs, partitions, volumes, or virtual hard drives).

## Delete all partition
```batch
list disk
select disk 0 
clean # Clearing all partitions
```


## Convert disk from MBR to GPT 
```batch
list disk
select disk 0 # number for main disk
convert gpt
```

## Delete protected partition with diskpart

delete partition **override**  

```batch
(as admin) > diskpart
> list disk
> select disk 0 
> list partition
> select partition 2
> delete partition override 
```

## Create EFI partition on new disk

```batch
(as admin) > diskpart 
list disk
select disk 0
create partition efi size=512
format fs=fat32 quick label="System Boot"
assign letter S
```

## Create primary partition
```batch
create part primary size=102400
format fs=ntfs quick label Data 
assign letter D
list vol
```


## Create and attach a virtual disk

```batch
(as admin) > diskpart
	create vdisk file=c:\VHDX\Windows11.vhdx maximum=81920
	select vdisk file:c:\VHDX\Windows11.vhdx
	list volume
	attach vdisk
	assign letter V
```

## Enlarge Virtual disk

```batch
(as admin) > diskpart  
> select vdisk file=c:\VHDX\Windows11.vhdx  
> expand vdisk maximum=81920  
> attach vdisk  
> select volume 3  
> extend
```
