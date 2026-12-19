# WSM 0.2.8.1 (kernelguru fork)

A fork build of WSM 0.2.8 with two upstream installer fixes that are not in an official release yet.

- **Setup no longer stops at 42 %** with "WSM couldn't take control of the macOS installer". A fresh macOS Recovery can wait at its language picker, which has no menu bar, so setup could not open Terminal. Setup now recognizes the picker and continues in English (mxhm11cr/WSM#300, for #260 and #298).
- **Setup no longer waits for hours at 58–63 %.** When the VM restarts into Recovery in the middle of the installation, setup notices after about 2 minutes and starts the installation again on the same disk, at most three times (mxhm11cr/WSM#302, for #294 and #239).

Only WSM's own programs, WSM Manager and the guest scripts were rebuilt. QEMU, reims-ctl and the GPU files are the ones from the official WSM 0.2.8 installer.

Run **WSM-Setup-0.2.8.1.exe** to update an existing installation in place; your macOS runtime, Mac apps and settings are kept. Quit WSM from the system tray first. WSM's built-in updater keeps checking the official repository, so it offers the next official release (0.2.9 or later) as usual.
