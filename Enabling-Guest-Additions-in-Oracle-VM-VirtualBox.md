After booting into you virtual machine for the first time, you may want to enable guest additions depending on the needs of your virtual machine.

To launch the Guest Additions Installer, select **Devices** from the top menu bar and select **"Insert Guest Additions CD image"** 
and select **Run**.

This will load the image into the virtual drive and selecting this again will cause a popup to appear asking you to run the installation, shortly failing with an **"Oops! There was a problem running the software. Unable to locate the program."** message.
This is due to a privileges problem, but can be circumvented via the terminal.

Open Terminal as root and run:

`sh /media/cdrom/VBoxLinuxAdditions.run`

You may need to reboot the system, but after that your virtual kali box will have Guest Additions installed!