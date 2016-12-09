**Disable Boot Extensions**

* Symptoms: Apple computer does not boot or start up to the desktop.

* Causes: When extensions prevent a computer from booting, it's frequently due to an application that was installed or a login app that's causing the lockup.

* Solution: Power on or restart the computer while holding down the [shift] key. Continue to hold down the key to disable extensions and login items from loading during the boot process. From a desktop with extensions disabled, "safe mode" will allow the end user to remove the offending app and boot normally.

**Determining Bootable Devices**

* Symptoms: Can't boot the computer using external media or an optical drive.

* Causes: Perhaps the end user needs to perform a clean install of OS X or would like to boot from an installation stored on an external hard drive.

* Solution: Power on or reboot the computer while holding down the [option] key. The boot process will halt and bring up the menu selection that lists all the bootable devices connected to that computer. Highlighting the desired device and pressing the [enter] key will redirect the boot process to that device.

**Accessing the Recovery Partition**

* Symptoms: Computer does not boot consistently or OS X may need to be reinstalled — or perhaps the hard drive is unresponsive and Disk Utility needs to be run.

* Causes: Any number of issues could be resolved by booting into the recovery partition, such as running diagnostics, repairing disk permissions, or Terminal access for command line usage.

* Solution: Power on the computer while holding down the [command]+[R] keys. This command directs the boot process to target the recovery partition available on computers running OS X 10.7 and newer.

* Note: In the event that the Recovery partition was not created or is not available, newer Apple computers may be able to use OS X Internet Recovery to boot their Macs from Apple's servers over the internet to perform the same tasks available as if booting from a local partition.

**Target Disk Mode**

* Symptoms: Data from a previous Apple computer needs to be transferred to a new model.

* Causes: Transferring data from a Mac with an unresponsive OS to another Mac is the most common use for this technique.

* Solution: Using a FireWire or Thunderbolt cable, connect one end to the Mac that needs to have data recovered (Mac A) and the other end to the Mac that will be used to store the recovered data (Mac B). Power on Mac A while holding down the letter [T]. The boot process will initiate Target Disk Mode and will load the contents of the hard drive as an external drive on Mac B. From there, simply copy the files to be recovered on Mac B. Target Disk Mode also allows you to see if you can access another computer's HDD. This is particularly helpful if you need to check a potentially failed HDD.

**Network Boot**

* Symptoms: Apple computer will not boot or needs to load a network-based image.

* Causes: The most common use for network boot is in conjunction with an OS X Server running the NetBoot service or when deploying/capturing an image from an OS X reference system.

* Solution: Power on or reboot the computer while holding down the letter [N]. The boot process will initiate a network boot and seek out any Macs running OS X Server or any Mac that's running a network-based cloning application or service that's broadcasting.

**Verbose Mode**

* Symptoms: Apple computer will not boot completely or experiences unknown issues delaying boot.

* Causes: Various issues could directly affect a Mac from booting completely — from startup software to plugins/extensions to configuration changes.

* Solution: Power on or reboot the computer while holding down the letter [V]. Verbose mode will load a terminal-like screen that logs the boot process in realtime to identify the source of any particular errors that may be preventing the computer from booting properly.

* Note: A side benefit for software developers using Verbose mode is that it can be used to find issues their software may be having during the boot process for OS X. This subsequently allows them to patch their apps to eliminate potential problems, while optimizing their code.

