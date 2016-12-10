**Software Requirements**
***
Running the command system_profiler -detaillevel mini allows you to acquire system information through terminal.

To create a more portable file, run the following command:

**system_profiler -xml > ~/Desktop/MacPro Report.spx**
This will give us a last known configuration for a machine. This could be really helpful in an enterprise environment (could be an element of the postconfig process.

**System Requirements**
***
For El Capitan, the minimum system requirement is 2GB RAM, 8.8GB of available storage (obviously they should have more space after installation)
Hardware Requirements: MacBook Pro (Mid or Late 2007 or Newer can run El Capitan), Late 2008 or newer MacBook Air, Mac Mini 2009 or newer, iMac Mid 2007 or newer, MacPro 2008 or newer (this is listed in Apple's support article SP728)

**Apple ID**
***
Some features require an Apple ID.

**Network Ports**
***
Ports 80 and 443 are mission critical for system updates, the Apple Store, Etc. (make sure these ports are open, firewall could impact these functions)

**Getting the Most for Your Money**
***
Processors are no longer making a big difference for standard users, adjusting processing power will only really affect people engaging in video compression or high end compression related workflow. 

RAM Matters for generic users

**Fusion Drive** consists of an SDD and spinning platter drive merged together through core storage. Appears to be one volume, but there are actually two. Files that are used frequently are saved to the SSD portion of the drive to aid in computational speed.

**System Integrity Protection**
***
Designed to protect users. SIP protects system files from being changed by anyone but Apple.
Protects a kernel extension from running errant code. Kernel extensions authored by developers must be signed with a valid Developer ID. (Kernel Extensions, or residuous kexts, are bundles that extend the kernel.)

SIP configuration is stored in NVRAM rather than the file system that you are working in. Thus, the configuration applies to every installation of OSX across all volumes on the computer. (including bootable items)

System Integrity Protection can be enabled or disabled using the csrutil command only while booted from the recovery partition from the included terminal application. You can check whether System Integrity Protection is turned on on your system by running the following command in Terminal while booted normally. So, again, we're going to go into Terminal, and we're going to type "csrutil status" and hit return and it tells us that System Integrity Protection status is disabled.
To enable or disable SIP, boot into the recovery partition, open terminal, and run either **"csrutil disable"** or **"csrutil enable"** 

**CoreStorage**
***
Used to facilitate fusion drives by joining two physical disks installed in a system as one, and also uses storage affinity, tiered storage, to ensure that the most frequently used files are stored on the fastest available storage.


