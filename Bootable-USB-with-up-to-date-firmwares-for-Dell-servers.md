1. Download the [tool](https://rufus.akeo.ie/)This hyperlink is taking you to a website outside of Dell Technologies. to a Windows system
2. Create a Smart Bootable ISO using the [Dell Repository Manager (DRM)](https://www.dell.com/support/kbdoc/en-us/000177083/support-for-dell-emc-repository-manager-drm).
3. Start the tool
4. Insert a USB device (Rufus auto-selects the USB device)
5. Choose the created or downloaded ISO-file (Rufus selects the appropriate settings)
Partition Screen = MBR
File System = FAT32
Cluster Size = 1024
6. Click Start to create the media
7. Restart the server and boot from the created device