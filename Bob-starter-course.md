This is an introductory course on Python, Bob and Scientific Software Management.

> Warning: This course relies on Bob in version 1. There might be slight differences, particularly in the installation part, when using Bob version 2 or greater.

The course is divided in 4 parts and all have some sort of interactive, "hands-on" experience:

* Motivation - [Introduction to the Course](https://www.youtube.com/watch?v=mVOUIZFGdIA)
* Part I - [Introduction to Python](hhttps://www.youtube.com/watch?v=JERpPeBZD6g)
* Part II - [Introduction to Bob](https://www.youtube.com/watch?v=IvbwBhe3piA)
* Part III - [Advanced Topics](https://www.youtube.com/watch?v=hykbPzOGEVQ)

> Note: You can also reach the video lectures for the whole course 
> [at this YouTube Playlist](https://www.youtube.com/watch?v=hykbPzOGEVQ&list=PLUqt83brHwni4fxPK7D3wjnhcjI4SLHuw).

To be able to do the "hands-on" portions of each part, <u>you will need to setup a virtual machine on your laptop and bring it with you</u>. We have prepared a virtual image of (X)Ubuntu 12.10 (32-bits) that contains Bob pre-installed and all the course material you will need packaged-in. Follow the instructions bellow to download and setup the image:

1. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads). This is the virtualization platform in which Bob/Ubuntu is pre-installed.
2. Download our [custom Bob/Ubuntu virtual image](http://www.idiap.ch/software/bob/images/xubuntu32-12.10--with-bob-v2.ova) (when using Firefox, please right click on the link, and perform a "save link as") and place it anywhere you may like on your local laptop disk (be aware that the size of the file is around 1.2 GB)
3. Double-click on the OVA VirtualBox appliance and import it
4. Start the corresponding virtual machine

P.S.: The system is configured for a auto-login on the default user (`bob`). If you need administrative rights at any time, the password for `bob` is also `bob`.

## Test before!

Please test that the virtual machine is working as expected for you. Here are somethings you should look for:

1. Once at the Bob/Ubuntu desktop, make sure you can read the PDFs by the right of the desktop, double-clicking on them. Make sure you can use the Internet by clicking on the Firefox web browser icon on the left of the desktop;
2. Verify you can do the same test as above (the Firefox one only), with your laptop on the wireless network;
3. Verify you can use your keyboard. The virtual machine comes pre-configured with a US QWERTY keyboard. If your computer has a different one, you will need to configure it to get it right. Symbols like ``[`` (open square brackets), ``]`` (close square brackets), ``'`` (single quotes), ``"`` (double quotes) and ``:`` (colon) maybe used through the course. If you cannot type those. See below for "Keyboard Configuration".

If everything worked, you should be set for the course.

## Keyboard Configuration

Locate the "US flag" icon on the panel. This icon is a keyboard switching applet. Left-click the mouse button until the layout you require is displayed. We have pre-installed 3 layouts: US, Swiss French and Swiss German. If everything is working now, you should be done.

If that does not seem to work, you will need to right-click on that icon and make sure you choose both the keyboard layout and the language correctly, so they match the model/language of your keyboard. If you are still not able to configure the keyboard properly, please get in touch with us.

## Troubleshooting

1. _OVA file cannot be imported_:  Some older versions of VirtualBox do not accept OVA input files like the one for our custom image. Please upgrade to the latest VirtualBox version available in this case;
2. _Mouse integration (e.g. scroll wheel) does not work_: Please install the appropriate version of the "VirtualBox Guest Additions" on the Bob/Ubuntu guest. To do so, click on VirtualBox menu "Devices -> Install Guest Additions". After some time, you will find a CD called "VBOXADDITIONS[...]" mounted on your desktop. Please open this by double-clicking and run the "autorun.sh" command. You might need to type the password (see above) to continue.

## Course Material

The course material is already preinstalled and preconfigured on the virtual machine that we provide. If you still would like to have a quick look at it, you can access it [here](https://github.com/bioidiap/bob.short_course) or download the corresponding [zip archive](https://github.com/bioidiap/bob.short_course/archive/master.zip).