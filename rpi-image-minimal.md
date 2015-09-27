


You will have to extract the image with p7zip:

    7za x raspbian_wheezy_20130923.img.7z

Then flash it to your SD with dd:

    dd bs=1M if=raspbian_wheezy_20130923.img of=/dev/sdX

Finally, if you have an sd larger than 1GB, grow the partition with gparted (first move the swap partition at the end).

The root password is raspberry.

 

You will have to reconfigure your timezone after the first boot:

    dpkg-reconfigure tzdata

The keyboard layout:

    dpkg-reconfigure console-data

And the localization:

    dpkg-reconfigure locales

