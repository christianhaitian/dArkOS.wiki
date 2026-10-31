1. [How do I configure my wifi connection in dArkOS?](https://github.com/christianhaitian/darkos/wiki/Frequently-Asked-Questions#q-how-do-i-configure-my-wifi-connection-in-darkos)
2. [How do I SSH into dArkOS?](https://github.com/christianhaitian/darkos/wiki/Frequently-Asked-Questions#q-how-do-i-ssh-into-dArkOS)
3. [How do I change emulator cores in dArkOS?](https://github.com/christianhaitian/darkos/wiki/Frequently-Asked-Questions#q-how-do-i-change-emulator-cores-in-dArkOS)
4. [How do I add and enable background music in dArkOS?](https://github.com/christianhaitian/darkos/wiki/Frequently-Asked-Questions#q-how-do-i-add-and-enable-background-music-in-darkos)
5. [How can I access a terminal physically on dArkOS](https://github.com/christianhaitian/darkos/wiki/Frequently-Asked-Questions#q-how-can-i-access-a-terminal-physically-on-dArkOS)
6. [Where is Kodi for the rk3566 devices (Miniloong Pocket 1, RK2023, RGB30, RGB20 Pro, RG353V/VS, RG353M and RG503) like in ArkOS?](https://github.com/christianhaitian/dArkOS/wiki/Frequently-Asked-Questions#q-where-is-kodi-for-the-rk3566-devices-miniloong-pocket-1-rk2023-rgb30-rgb20-pro-rg353vvs-rg353m-and-rg503-like-in-arkos)
7. [Can I load dArkOS onto the internal (emmc) storage for the RG353V and the RG353M?](https://github.com/christianhaitian/darkos/wiki/Frequently-Asked-Questions#q-can-i-load-darkos-onto-the-internal-emmc-storage-for-the-rg353v-and-the-rg353m)









## Q. How do I configure my wifi connection in dArkOS?
### A. For devices without built-in wifi, you must have a compatible USB wifi dongle plugged in.  See [this link](https://github.com/retrogamehandheld/oga/wiki/Frequently-Asked-Questions#what-wifi-adapters-work) for a compatible list of USB wifi dongles.  It's also been reported that this [TP-Link Archer T2U Nano AC600](https://www.amazon.com/gp/product/B07PB1X4CN/) unit works very well with dArkOS.  It's inexpensive and supports 2.4GHz and 5GHz wireless signals.  I personally used this [EDUP Nano USB 650Mbps](https://www.amazon.com/dp/B089QL35T2/) unit and it works very well with dArkOS.  It also is very inexpensive and supports 2.4Ghz and 5GHz wireless signals.  You then will need to do the following:
- Press Start then scroll to **Options** then press A.  Scroll to **WIFI** then press A.  

### Manual option 1
At boot, dArkOS will check for a wifikeyfile.txt file in the roms/tools folder  and start a wifi credentials importing process.  
format is 
```
ssid="your ssid"
pass="your ssid password"
```
Upon successful connection, the file gets deleted for security purposes.

### Manual option 2

1. Press **Start**, scroll down to **Quit**, then select **Quit Emulationstation**.
2. Connect a USB keyboard to your device and press **ALT+F2**.
3. Login using the username of **ark** and password of **ark**.
4. Then type **nmtui** to launch the graphical text based Network Manager utility.
5. Click on **Edit a connection** then Add and follow the menu for configuring your connection.
   - For more information on how to use this utility, check out the article available through this [link](https://www.tecmint.com/nmtui-configure-network-connection/)
   - Configured network connections are stored in /etc/NetworkManager/system-connections/

## Q. How do I SSH into dArkOS?
### A. Verify that you completed the steps in [FAQ #1](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions#q-how-do-i-configure-my-wifi-connection-in-darkos) above to configure your wireless connection.  You will then need to do the following:
- Press start then scroll to **Options** and then **Enable Remote Services**.  Take note of the ip address shown there.
  -  _Be aware that the assigned IP address will show a slash then a number (most likely a 24).  That just represents the network block size, not the ssh port number._  The default ssh port number is 22.  
- User and Password credentials are ark/ark.
  -  _Be aware that every time you'd like to access dArkOS on your device from your network, you will need to **Enable Remote Services** after every reboot._  This is a security feature as it's not good security practice to keep remote services active on your device especially when connecting to unknown networks.  It also reduces resource overhead for the system to help ensure the best possible gaming experience.
  -  If you'd like for ssh to always remain enabled, just type ```sudo systemctl enable ssh``` from within a ssh or terminal session.
  -  To enable the ability to login as root, do the following while in a ssh or terminal session:
     1. Set a password for the root user by doing ```sudo passwd root``` and set your preferred root password following the instructions presented.
     1. Allow root to be able to login through ssh by doing ```sudo nano /etc/ssh/sshd_config``` then scroll down to ```PermitRootLogin``` and remove the beginning hashtag (#) and set PermitRootLogin to yes.  Basically it should say ```PermitRootLogin yes``` on that line.  
     1. Hit Ctrl+X, then hit y to save the change.
     1. Then either restart ssh by typing in ```sudo systemctl restart ssh``` or restart dArkOS.
- If you'd like to enable authorized key based login, do the following from the ssh terminal session:
   - `sudo chmod -R 755 /home/ark`
   - `mkdir -p ~/.ssh && touch ~/.ssh/authorized_keys`
   - `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`
   - Create and/or copy your public key to the `/home/ark/.ssh/authorized_keys` file.  See this [link](https://www.ssh.com/academy/ssh/putty/windows/puttygen#creating-a-new-key-pair-for-authentication) for help on how to accomplish this if needed.

**With great power comes great responsibility!**  Be careful as you make changes as now you can easily make various changes that can render the OS unstable or unbootable.

## Q. How do I change emulator cores in dArkOS?
### A. Do the following:
For an entire system library:
 - Hit the **Start button**, then hit A on **Emulator Settings**. 
- Select the system you'd like to change the emulator core for then hit A.  
- For emulator, select either retroarch, retroarch32 or standalone where applicable.  For core, select your preferred core.

Per game:
- Highlight the game then hit the **Select button** then hit A.  
- Go to **Edit This Game's Metadata** then go to Emulator and select retroarch, retroarch32 or standalone where applicable. Then go to core and select preferred core.  
- Then save the selection.

## Q. How do I add and enable background music in dArkOS?
### A. Do the following:

   *  Just pop the micro SD card into a card reader, plug it into your Windows 10 1703, Mac OS X, or Linux computer and look for the drive letter named EASYROMS.
   *  Place all .mp3 or .ogg files you'd like to use as background music in the roms(EASYROMS)/bgmusic folder on the exfat partition.
   *  Safely eject your micro SD card from your computer and insert the micro SD card in your RGB10 and turn it on.
   *  In Emulationstation, press START then go to Sound Settings > Frontend Music > ON.
   *  Go back out of the start menu and enjoy!

**Important Note** If your .mp3 or .ogg music file(s) are not playing, it's mostly likely an issue with the .mp3 or .ogg files your using.  To test and confirm it works on your installation, try the free public domain one on your unit from the link below.  If it works, then this confirms that the issue is with your .mp3 or .ogg file(s). This has been a common issue with music downloaded or converted from YouTube.

[Clandestine Operative by Stargazer Jazz provided by freesoundtrackmusic.com](https://github.com/christianhaitian/arkos/raw/main/pdmusic/clandestine_operative-stargazer_jazz_CLIP.mp3)

## Q. How can I access a terminal physically on dArkOS
### A. Do the following:

   *  Plug in your usb keyboard.
   *  Exit EmulationStation by hitting Start, then Quit, then Quit Emulationstation.
   *  On your connected usb keyboard, hit alt-f2.
   *  You should now have a terminal login screen appear on the screen.  User: ark Password: ark
   *  If you'd like to go back to EmulationStation without restarting, do the following: `sudo systemctl restart emulationstation`

## Q. Where is Kodi for the rk3566 devices (Miniloong Pocket 1, RK2023, RGB30, RGB20 Pro, RG353V/VS, RG353M and RG503) like in ArkOS?
### A. Kodi is still available for rk3566 devices and performs better than ever with hardware video decoding thanks to the newer kernel used in dArkOS.  It is a prepackaged build in the extra_packages/rk3566 subfolder of this git.  For your convenience, you can click on the link below to download it.  Then just copy it to your tools folder and launch from Options>Tools in the start menu.

[Get Kodi for dArkOS](https://github.com/christianhaitian/dArkOS/raw/refs/heads/master/extra_packages/rk3566/Kodi-21.3-Omega-install.sh)

## Q. Can I load dArkOS onto the internal (emmc) storage for the RG353V and the RG353M?
### A. For RG353M and RG353V units, you can load dArkOS onto the internal (emmc) storage. See below:

**Notes**
- You must have at least 60 percent battery power available on your unit before the process can start. It is best to have it fully charged.
- You must be able to boot dArkOS from an existing sd card installation.
- You must have at least 8GBs of storage available on your roms partition. If you're using a 2 sd card setup, you must have at least 8GBs of free space on the 2nd sd card.
- This will not work with fat32 formatted sd cards due to the 4GB max singular file size limitation
- This is a fresh install of dArkOS onto your internal (emmc). Many settings and roms will not be transferred using this process except for the following:
  - Display Panel settings such as contrast and saturation
  - Kodi settings and plugins
  - Drastic emulator configuration
  - Most Emulationstation Settings (Some settings may need to be toggled such as preferred verbal warning voice and setting)
  - Wireless internet settings
- You should be able to do a backup and restore of your existing settings after the initial setup has been completed on your internal emmc storage.
- If you'd like to load Android back onto the internal memory, check out [GammaOS-RK3566](https://github.com/TheGammaSqueeze/GammaOS-RK3566) by TheGammaSqueeze.

Follow the instructions below:

1. Download the latest dArkOS image available from the [releases page](https://github.com/christianhaitian/dArkOS/releases) for your RG353M or RG353V.  Make sure to download all 7z.001 and 7z.002 and 7z.003 (if available) files for the device.
2. Using 7zip extract the .img file from the compressed file downloaded.  Make sure to do this from the 7z.001 file.
3. Place the extracted .img file into the backup folder of your sd card. If you're using a 2 sd card setup, you must place it in the 2nd sd card's backup folder.
4. Download this script and place it in the tools folder or your sd card. If you're using a 2 sd card setup, you must place it in the 2nd sd card's tool folder.
5. Boot dArkOS on your device then go to Options, Tools, then Press A on dArkOS_353_emmc_flash and follow the directions on the screen.