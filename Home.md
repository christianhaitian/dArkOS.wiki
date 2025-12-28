<H1 align="center">
Welcome to the dArkOS wiki </H1>

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/donate?hosted_button_id=RC72LJ4SSERSU)

The overarching goals of dArkOS is as follows:
1. Highly customizable 
1. Performance
1. Online Updates (Won't require SD card reflashing unless there are major structural changes like file system changes.)
1. Enthusiats focused

This OS name is short for **debian based Another ~~rk3326~~ rockchip Operating System**.
This is intended to continue the work from [ArkOS](https://github.com/christianhaitian/arkos/wiki) but in a way that allows others to easily fork and modify the OS to their own taste.  If there's a feature not currently available that you want, you can fork this and add it yourself.
Don't feel like building the OS from scratch or don't have the resources to do so?  Ok, just download one of the available prebuilt images and make changes right in the OS.  Since this OS is based on the latest stable version of Debian, you have
access to over 64,000 packages you can install via the Debian Advanced Package Tool (APT).  Want to build the latest testing or bleeding edge release of Debian? See [here](https://github.com/christianhaitian/dArkOS/blob/master/README.md) on how to accomplish this.

It is currenlty based on Debian Trixie and has both a 64 bit and 32 bit userspace to offer as broad of an opportunity for incorporating support for various video game system emulators and ports as possible.  This OS offers the following capabilities:

-  Emulates over 90 gaming systems
-  Support for over 800 ports via [PortMaster](https://portmaster.games/)
-  The roms folder is on a separate exfat partition for easy management of roms and bios files from a Linux, Mac OS X, or Windows 10 1703 or newer computer without needing a separate program.  Just pop the micro SD card into a card reader and look for the drive letter named EASYROMS and start loading and managing your roms and bios files there.
    - FOR WINDOWS 10 1703 or newer USERS:  If you don't see a drive letter named EASYROMS when you plug the SD card into a card reader, it's most likely that Windows did not automatically assign a drive letter to that partition on your SD card.  This can be resolved by going to disk management (type disk management in the search bar in Windows 10 and select the first control panel app that comes up at the top as the best match), then going to the SD card with the EASYROMS partition label, then assign a drive letter to the EASYROMS partition by right clicking on the EASYROMS partition and selecting Assign Drive Letter or Change Driver letter and Path, then follow the directions from there.  Once completed, the drive should show up under My Computer.  You typically only need to ever do this once on the Windows machine.

- [Emulationstation-FCAMOD](https://github.com/christianhaitian/EmulationStation-fcamod) is the frontend used.
  - Allows for core changes per system and per game. See FAQ for more information about this.
  - Much faster loading speed especially with large game libraries versus the regular Emulationstation frontend install.
  - Supports more themes like EmuElec's carbon theme available through JohnIrvine's [ThemeMaster](https://github.com/JohnIrvine1433/ThemeMaster).
- Option to use Retroarch as the main frontend by holding the B button during boot and selecting Retroarch while in the Boot and Recovery Tool menu (BaRT).
  - In this mode, no additional tools or standalone emulators are accessible. This means no NDS, no standalone PSP, no TI99, and no standalone yabasanshiro. To enable remote services, you must do so through BaRT. To use a File Manager, you must do so through BaRT. Of course, you can always just switch back to Emulationstation anytime as well and access these standalone emulators and tools.
-  [Retroarch](https://github.com/libretro/RetroArch) is the primary frontend for Libretro emulators which the majority of the emulators in this OS make use of.
-  Remote access services (SSH and Samba) are disabled by default for security and reduced resource usage.  They can be enabled by going to **Options** and selecting **Enable Remote Services** from the Emulationstation menu.
-  Stability tweaks for RTL8188 and RTL8812/RTL8811 wireless chipsets.  (Disabled USB and wireless chip power saving in the 8812 and 8192 drivers which causes wifi drops on these chipsets.)
-  dArkOS Browser powered by [FileBrowser](https://github.com/filebrowser/filebrowser) for managing roms via a web browser.
-  [Kodi](https://github.com/xbmc/xbmc) media player and entertainment hub for digital media. (RGB20Pro, RGB30, RG353M/V/VS and RG503 units Only!)
-  Optimized kernel and very few running backend OS services to maximize resources for emulation performance.
-  [Pico-8](https://www.lexaloffle.com/pico-8.php) support.  Just add the contents of your purchased Pico-8 Raspberry Pi Pico-8 zip to the /roms/pico-8 folder and add your .png game files to /roms/pico-8/carts folder then load your pico-8 from the Pico-8 system in the Emulationstation menu.  You can also use Jon Bell's [Fake-08](https://github.com/jtothebell/fake-08) emulator as well starting with dArkOS v2.0 (10292022).
-  All game saves (in-game and save states) are located in respective rom folders.
-  Stable sleep mode for the supported RK3326 devices (Odroid Go Advance v1.1, RGB10, RG351MP and G350) and some of the supported RK3566 units.

# Disclaimer
**I make no guarantee on support or capabilities of this work.  Use at your own risk!  I do not provide support or condone the use of preloaded images or rom packs.**

# Instructions for loading

**DO NOT USE BALENA ETCHER WITH THIS IMAGE!** There has been reports of various strange issues and inconsistent performance using Etcher for this image.

**DO NOT MANUALLY EXPAND THE EASYROM PARTITION AS THIS WILL BE DONE AT FIRST BOOT OF THIS IMAGE.  Manually expanding the partition prior to the first boot of this distro will cause the distro to hang and not complete the boot up process.  If the partition expansion fails for some reason, you can use tools such as Gparted for linux or Minitool Partition Wizard for Windows to expand the partition.**

**This image requires a minimum of an 8GB micro SD card.  A 16GB micro SD card or bigger is highly recommended for the best experience!  Do not use low quality or no name brand SD cards.  Those will most likely fail quickly, cause inconsistent emulation performance, or fail in booting up.**  

**It is recommended that you use a good name brand SD card such as Sandisk, Samsung, or PNY.  For a dependable list of good name brand cards, please check this [link](https://www.techradar.com/news/best-sd-and-microsd-memory-cards).**  

**Make sure to buy your SD cards from a trusted retail source.  In the United States of America, Wal-Mart, Best Buy, and Target are good sources.  Online, SD cards shipped and sold by Amazon are best.  Example of such is in this [link](https://www.amazon.com/Samsung-Electronics-microSDXC-Adapter-MB-ME256HA/dp/B08879MG33/ref=sr_1_1?dchild=1&keywords=evo%2Bselect&qid=1596658478&sr=8-1&th=1)**

-  Windows 10/11 users:  (**Please be sure you do not have Paragon Linux File Systems for Windows installed.  It will cause issues with completing these steps and may corrupt the SD card in the process.**)
   -  Download the matching split .7z package for your device from the [Releases page](https://github.com/christianhaitian/dArkOS/releases):
        - dArkOS_RG353m_trixie_12222025.img.7z.001 (download all additional parts)
        - dArkOS_RG353m_trixie_12222025.img.7z.002 (download all additional parts)
   -  Extract the image using 7zip (Can be downloaded from https://www.7-zip.org/download.html)
        - Right click the .7z.001 file only
        - Do not attempt to extract .002/.003 separately, 7-Zip will automatically use them automatically.
   -  Use a program such as Rufus (Recommended) or USB Image Tool by Alexander Beug (https://www.alexpage.de/usb-image-tool/download/) (Works fine) to flash to a 8GB micro SD card or larger.  (16GB micro SD card or bigger highly recommended!)
        - **DO NOT USE BALENA ETCHER WITH THIS IMAGE.**  There has been reports of various strange issues and inconsistent performance using Etcher for this image.
        - Once the image has been completed, Windows may ask you if you want to format the SD card.  MAKE SURE TO CLICK CANCEL ON THIS QUESTION!  If you let it format the SD card, you will need to install the image again.
   -  Insert into your rk3326 or rk3566 device and power on the device.
        - The initial boot make take up to 1 minute to start the provisioning process due to needing to uncompress files on the linux partition.  Subsequent boots are much faster.
   -  Device may reboot twice as it expands the NTFS partition and converts it to exfat to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS exfat partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
      - **Do not delete any of the existing folders in the EASYROMS (roms) folder or any of their existing contents.  There are some dependencies in some of these folders (ex. PSP and NDS) that's needed for those emulators to work correctly.**
   -  Insert the SD card back into your rk3326 device and power it on if you removed it to load your roms or reboot you device and enjoy!
   -  (**Tip**) There are additional updates that are made available from time to time.  You can apply them by going to the options menu and clicking on Update.  Make sure you're wifi adapter is plugged in and connected to your wireless network.  You must have a reliable internet connection for these online updates to complete successfully when available.

-  Mac OS X users (Instructions are untested): \
   -  Download the matching split .7z package for your device from the [Releases page](https://github.com/christianhaitian/dArkOS/releases):
        - dArkOS_RG353m_trixie_12222025.img.7z.001 (download all additional parts)
        - dArkOS_RG353m_trixie_12222025.img.7z.002 (download all additional parts)
   -  Download and install the [ApplePi-Baker](http://www.tweaking4all.com/hardware/raspberry-pi/macosx-apple-pi-baker/) application if you don't have it already.
        - **DO NOT USE BALENA ETCHER WITH THIS IMAGE.**  There has been reports of various strange issues and inconsistent performance using Etcher for this image.
   -  Download the matching split .7z package for your device:
        - dArkOS_RG353m_trixie_12222025.img.7z.001 (download all additional parts)
        - dArkOS_RG353m_trixie_12222025.img.7z.002 (download all additional parts)
   -  Extract the image using Keka (Can be downloaded from https://www.keka.io/en/)
        - Right click the .7z.001 file only
        - Do not attempt to extract .002/.003 separately.
   -  Insert the SD card into your SD card reader.
   -  Run ApplePi-Baker
   -  Click on the Select Disk(s) test or the hard drive icon and select your SD card.
   -  Click on the Restore.
   -  When the restore task has been completed, safely eject the SD card.
   -  Insert into your rk3326 or rk3566 device and power on the device.
        - The initial boot make take up to 1 minute to start the provisioning process due to needing to uncompress files on the linux partition.  Subsequent boots are much faster.
   -  Device may reboot twice as it expands the NTFS partition and converts it to exfat to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS exfat partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
      - **Do not delete any of the existing folders in the EASYROMS (roms) folder or any of their existing contents.  There are some dependencies in some of these folders (ex. PSP and NDS) that's needed for those emulators to work correctly.**
      - Be careful that your Mac doesn't add any extra characters at the end of your files.  This has been a known issue of why roms don't show up in the menu when added from a Mac with the use of a SD card reader.
   -  Insert the SD card back into your rk3326 device and power it on if you removed it to load your roms or reboot you device and enjoy!
   -  (**Tip**) There are additional updates that are made available from time to time.  You can apply them by going to the options menu and clicking on Update.  Make sure you're wifi adapter is plugged in and connected to your wireless network.  You must have a reliable internet connection for these online updates to complete successfully when available.

-  Linux users (Instructions are based on Ubuntu 24 as this is the Linux OS I use):
   -  Download the matching split .7z package for your device from the [Releases page](https://github.com/christianhaitian/dArkOS/releases):
        - dArkOS_RG353m_trixie_12222025.img.7z.001 (download all additional parts)
        - dArkOS_RG353m_trixie_12222025.img.7z.002 (download all additional parts)
   -  Uncompress the image with 7zip (From terminal, you can install this by doing sudo apt-get install p7zip-full p7zip-rar)   
   -  For those with Ubuntu based systems, you can use the Disks app to image to a 8GB micro SD card or larger.  (16GB micro SD card or bigger highly recommended!)
       - If you're using some other flavor of Ubuntu like Xubuntu that doesn't have Disks installed by default, you can install the disks app by typing sudo apt install gnome-disks from terminal.
   -  You can also use DD in Linux to image the sd card.  Review the instructions [here](https://github.com/christianhaitian/dArkOS/issues/785?notification_referrer_id=NT_kwDOAV6AULM3NjgzMDU3ODAyOjIyOTcwNDQ4#issue-1891240493) for more information on this.
   -  Insert into your rk3326 device and power on the device.
   -  Device will reboot twice as it expands the NTFS partition and converts it to exfat to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS exfat partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
      - **Do not delete any of the existing folders in the EASYROMS (roms) folder or any of their existing contents.  There are some dependencies in some of these folders (ex. PSP and NDS) that's needed for those emulators to work correctly.**
   -  Insert the SD card back into your rk3326 device and power it on if you removed it to load your roms or reboot you device and enjoy!
   -  (**Tip**) There are additional updates that are made available from time to time.  You can apply them by going to the options menu and clicking on Update.  Make sure you're wifi adapter is plugged in and connected to your wireless network.  You must have a reliable internet connection for these online updates to complete successfully when available.



# Credits and Thanks
[ChatGPT](https://chatgpt.com/) for guidance on how to build a Debian image \
TheGreatCrippler for testing and feedback \
kloptops for testing and feedback \
Fraxinus88 for testing and feedback \
ImCoKeMaN for testing and feedback \
[PortMaster](https://portmaster.games/) team for support in figuring out PM interface issues

I may have missed others and will update this area as I become aware.

# Donate
Like my work on this?  Want to say thank you?  Buy me a cup of tea. :) \
[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/donate?hosted_button_id=RC72LJ4SSERSU)

# Connect
For questions, comments and feedback related to this distro or RK3326 and RK3566 devices in general, find us on the Retro Game Handhelds Discord using this [link](https://discord.gg/wurh4WM)
