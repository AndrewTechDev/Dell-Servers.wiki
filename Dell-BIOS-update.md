**BIOS Update Manual**

The BIOS can be updated using an EFI file downloaded from the vendor’s support website. Follow the steps below carefully to ensure a successful update.

**Check Current BIOS Version**
- Boot into the server and note the current BIOS version.

**Download the Correct BIOS File**
- Visit the vendor’s support page for your server model.
- Locate the BIOS section and identify the older version link (not the most recent one).
- Click the version you need, then download the .efi file.

**Prepare the USB Drive**

- Format a USB flash drive to FAT32.
- Copy the downloaded .efi BIOS file to the root directory of the USB drive.

**Boot to System Utilities**

- Insert the USB flash drive into the server.
- Power on or reboot the system.
- Press F11 during startup to open the System Utilities menu.

**Start the BIOS Update**

- Navigate to: System Utilities → BIOS Update → File Explorer
- Locate and select the new .efi BIOS file from the USB drive.
- Follow the on-screen prompts to complete the update.

----------------------------------------------------------------------------------------

**Important Note**

If your current BIOS version is significantly older, you must update sequentially through each intermediate version.
Example: Download all required versions (from oldest to newest) and apply the updates one by one until you reach the latest version.