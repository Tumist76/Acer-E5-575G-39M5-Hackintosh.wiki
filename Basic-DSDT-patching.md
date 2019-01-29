I won't provide basics of DSDT patching here, only the issues I've encountered along the way. Please use [ReHabMan's patching guide](https://www.tonymacx86.com/threads/guide-patching-laptop-dsdt-ssdts.152573/) to learn the basics and apply common DSDT patches. Use the following entries for **refs.txt** when you'll be disassembling the *.aml files:
```
External(_GPE.MMTB, MethodObj, 0)
External(_SB.PCI0.LPCB.H_EC.ECWT, MethodObj, 2)
External(_SB.PCI0.LPCB.H_EC.ECRD, MethodObj, 1)
External(_SB.PCI0.LPCB.H_EC.ECMD, MethodObj, 1)
External(_SB.PCI0.PEG0.PEGP.SGPO, MethodObj, 2)
External(_SB.PCI0.GFX0.DD02._BCM, MethodObj, 1)
External(_SB.PCI0.SAT0.SDSM, MethodObj, 4)
External(_GPE.VHOV, MethodObj, 3)
External(_SB.PCI0.XHC.RHUB.TPLD, MethodObj, 2)
```

You'll need these patches from there:
* "Fix _WAK Arg0 v2"
* "HPET Fix"
* "SMBUS Fix"
* "IRQ Fix"
* "RTC Fix"
* "OS Check Fix" (Windows 10)
* "Fix Mutex with non-zero SyncLevel"

### Disabling discrete card

### Backlight control

### Audio and microphone
1. [Download](https://www.insanelymac.com/forum/files/file/496-applehda-patcher/) AppleHDAPatcher.
2. Go to `/System/Library/Extensions` and copy AppleHDA.kext somewhere safe in case you'll need to restore or use the unpatched version.
3. Launch the patcher.
4. Drag the AppleHDA.kext to the window.
5. Select **Realtek ALC 255** from laptop dropdown list and click **"patch AppleHDA"**
6. Open created **MironeAudio** folder found on Desktop and copy AppleHDA.kext and HDAEnabler.kext to **Extensions** folder replacing the vanilla kext.
7. Rebuild kextcache 
    ``` 
    sudo kextcache -i / 
    ```
8. Reboot
### Keyboard

Keyboard is using the PS/2 bus, so we will be installing **VoodooPS2Controller.kext**

1. Download the lastest kext version.
2. Install kext to L/E using your favorite way.
3. Install the daemon
   ```
    sudo cp org.rehabman.voodoo.driver.Daemon.plist /Library/LaunchDaemons
    sudo cp VoodooPS2Daemon /usr/bin
   ```
4. Rebuild kextcache (if it's not rebuilt)
    ``` 
    sudo kextcache -i / 
    ```
5. Reboot