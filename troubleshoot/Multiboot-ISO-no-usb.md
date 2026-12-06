# Add Multiboot ISO (no USB) in Windows Boot Manager

## Downloads and extract

- [grubfm from github](https://github.com/a1ive/grub2-filemanager/releases/download/latest/grubfm-en_US.7z)
- [bootice](https://github.com/a144z/bootice/blob/master/BOOTICEx64.exe)
- Some ISO on any NTFS partition

## Create a FAT32 partition of 1024GB M:

- copy grubfmx64.efi as M:\grub.efi

## Bootice (GPT partition style)

Launch BOOTICEx64.exe :   

- Tab "UEFI" > Click "Edit boot entries"  
- Click "Add" > Select M:\grub.efi
- Menu Title : "Multiboot ISO"
- Boot part : Ensure to select the just created FAT32 partition (1024GB)
- Click "Save"

- Tab "Physical disk" > Click "Parts Manage"  
- Select Drive M:  
- Click "Remove Drive Drive Letter"  
- Click "Gpt Attributes"  
- Click "Hide"
- Exit

## Reboot and enter Boot Menu (F12,...)

Select "Multiboot ISO"  
Select partition where reside the ISO files  
Select the wanted ISO  
