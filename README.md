Thanks https://github.com/strazto/lsi-sas92xx-m1015-flash-firmware

# lsi sas9210-8i / sas9211-4i update firmware IT/IR mode
The full bootable filesystem needed to reset & flash an LSI SAS92xx SAS controller card (eg, to IT mode), bootable in both DOS & UEFI


## Reminder - Find the card's SAS address printed on a sticker on the card.

You're going to need this later, so whenever you get a chance to pull the card out, find a sticker with a 16 digit hex code and take a photo.
It probably looks something like: `500605bxxxxxxx`

## How to use

In order to reliably flash one of these cards, there a few different tools we need to use, and a few different bootable environments needed to run these tools.

I've set up this project to make it so the steps to get the environments you need are as straightforward as possible.
- You will just need to copy the same filesystem to both:
  - A `DOS` compatible USB (sas2flsh.exe) 
    - if catch `ERROR: Failed to initialize PAL.  Exiting Program.` - use only UEFI - `sas2flash.efi`
  - A `UEFI` compatible USB (sas2flash.efi)
  - the only difference is the way you've formatted the USB.

### Tools / Environments

#### Tools:

- `megarec.exe` utility
  - We need this to wipe the previous firmware and vendor information from the card.
  - (this only works in a `DOS` shell)
- `sas2flash.efi`
  - We need this to flash the new firmware and SAS address onto the card
  - (this *probably* only works in an `EFI` shell) 
- [Rufus](https://rufus.ie) or a similar tool, for making bootable USBs.


#### Images

- `sbrempty.bin`
  - We write this to a device using `megarec` to help clear existing information from it
  - We use `megarec.exe` to write this to the device.
- `2118it.bin` 9210-8i HBA mode P20 version
- `2118ir.bin` 9210-8i Integrated RAID mode P20 version
- `2114it.bin` 9211-4i HBA mode P20 version
- `2114ir.bin` 9211-4i Integrated RAID mode P20 version

#### Physical peripherals

- You need a USB stick to boot from.

### Steps

#### A: Wipe the existing firmware (Using `DOS`)

Set up the USB:

1. Use rufus to make a `DOS` USB
   - For "Boot Selection" choose **"FreeDos"**
   - There's no need to use a disk or ISO image
   - Choose `MBR` for the partition scheme.
2. Copy everything from the root of this project to the root of the USB.
3. Plug the USB and boot EFI mode (from BIOS) (example boot: https://www.rickvanlieshout.com/posts/2023/flashing-lsi-9211-with-efi/)
4. Verify sas address `sas2flash.efi -c 0 -o -listsasadd` 
5. Wipe the card:
   You can either type:
   ```
   megarec.exe -writesbr 0 sbrempty.bin
   megarec.exe -cleanflash 0
   ```
   Shut down the system.
   After booting, the driver will not be found - this is normal.

6. Flash the card
   - Verify adapter `sas2flash.efi -listall`
   - Since there is no firmware, the command will ask you to enter the firmware name
   - Enter firmware name: `2118it.bin` or `2118ir.bin` or `2114it.bin` or `2114ir.bin`
7.  The adapter will start displaying the firmware version
    - Verify adapter `sas2flash.efi -listall`
    - Erase BIOS `sas2flash.efi -o -e 6`
    - Now Flash firmware with bios
     ```
     sas2flash.efi -o -f <firmware>.bin -b mptsas2.rom
     ```

     Re-add the card's address (writted marker at SAS adapter or `sas2flash.efi -c 0 -o -listsasadd`)

     ```
     sas2flash.efi -o -sasadd 500605bxxxxxxx
     ```
     

If all goes well, you should get some output confirming the flash operation and address write.

Shutdown the system, unplug the USB, and boot normally.

## Acknowledgements

- https://serverfault.com/questions/679175/failed-to-initialize-pal-while-upgrading-an-lsi-9211-8i-to-it
- https://www.reddit.com/r/HomeServer/comments/nqj3do/flashing_lsi_sas_92118i_hba_for_unraid/
- https://brycv.com/blog/2012/flashing-it-firmware-to-lsi-sas9211-8i/