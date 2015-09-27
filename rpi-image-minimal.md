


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

https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CB0QFjAAahUKEwjW-b7p85fIAhVEDpAKHYJKANw&url=http%3A%2F%2Fwww.linuxsystems.it%2Fraspbian-wheezy-armhf-raspberry-pi-minimal-image%2F&usg=AFQjCNFxomFtgSIcOO9xZRaEeNRpxR3-6Q