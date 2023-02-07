# Do you have a Raspberry Pi sitting around?
# _You asked..._
![Rpi](https://user-images.githubusercontent.com/119521071/216433405-1a3843cd-3190-48cf-844f-6e0570abf81c.png)
# _And we listened:_
## Now you can run an Updated Dogecoin Node to help support the network and receive tips- we've made it easy!

### What you'll need (Amazon links only-could be cheaper alternatives):

- a Raspberry Pi 3B, 3B+, or 4 (Board Only): [Rpi3B](https://www.amazon.com/Raspberry-Pi-MS-004-00000024-Model-Board/dp/B01LPLPBS8/ref=sr_1_4?crid=1IUV0J1SN3HXX&keywords=raspberry+pi+3&qid=1675355688&sprefix=raspberry+pi+3%2Caps%2C95&sr=8-4), [Rpi3B+](https://www.amazon.com/RS-Components-Raspberry-Pi-Motherboard/dp/B07BFH96M3/ref=sr_1_10?crid=186J19Y9QMN5E&keywords=raspberry+pi+3B%2B&qid=1675355877&sprefix=raspberry+pi+3b%2Caps%2C806&sr=8-10), [Rpi4 ](https://www.amazon.com/Raspberry-Model-2019-Quad-Bluetooth/dp/B07TD42S27/ref=sr_1_8?crid=ON4WOU5A3AFH&keywords=raspberry%2Bpi%2B4%2B2G%2Bboard%2Bonly&qid=1675356430&sprefix=raspberry%2Bpi%2B4%2B2g%2Bboard%2Bonly%2Caps%2C123&sr=8-8&th=1) -*The Rpi 4-2G being the newest and cheapest at the time of this writing).*
- a power cable: [All Rpi3's power supply (Micro-USB)](https://www.amazon.com/Treedix-Adapter-Interface-Compatible-Raspberry/dp/B08C748XWF/ref=sr_1_13?crid=G48FT3GZOWFE&keywords=raspberry+pi+3+power+cable&qid=1675359972&sprefix=raspberry+pi+3+power+ca%2Caps%2C169&sr=8-13), [All Rpi4's power supply (USB-C)](https://www.amazon.com/CanaKit-Raspberry-Power-Supply-USB-C/dp/B07TYQRXTK/ref=sr_1_3?crid=2D2JGFTY9OI2P&keywords=raspberry+pi+4+power+cable&qid=1675360230&sprefix=raspberry+pi+4+power+cable%2Caps%2C192&sr=8-3)
- HDMI cable: [Rpi3's (HDMI-standard)](https://www.amazon.com/Thsucords-Extreme-Flexible-Skinny-Supports/dp/B0B63BM1P9/ref=sr_1_12_sspa?crid=3LDCZWT6LAXWU&keywords=raspberry+pi+3+hdmi+cable&qid=1675360533&sprefix=raspberry+pi+3+hdmi+c%2Caps%2C930&sr=8-12-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExWUg5OExYSzcwV05IJmVuY3J5cHRlZElkPUEwMjQ4NzIwMTRQUTlMNzBTS0xUTyZlbmNyeXB0ZWRBZElkPUEwMTc4Nzc3QkgzTUVRWjNUTk5YJndpZGdldE5hbWU9c3BfbXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==), [Rpi4's (HDMI mini-HDMI)](https://www.amazon.com/ANNNWZZD-60HzFor-Raspberry-Camera-Lenovo/dp/B0892W25H3/ref=sr_1_1_sspa?crid=MM3SVBNVFSFZ&keywords=raspberry+pi+4+hdmi+cable&qid=1675360679&sprefix=raspberry+pi+hdmi+cable%2Caps%2C744&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyMFlJUTBGMUNCMkdZJmVuY3J5cHRlZElkPUEwODg3MTQwM0ZCVk1TQlZPVlNJJmVuY3J5cHRlZEFkSWQ9QTAxODEyMDMzWE5NUjNITU1XOFgmd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)
- 128G microSD card with USB reader: [(All Rpi models)](https://www.amazon.com/SAMSUNG-Reader-microSDXC-MB-MD128KB-AM/dp/B09B1GNFNT/ref=sr_1_8?crid=37YMAV127DTJ&keywords=128g%2Bmicrosd%2Bwith%2Busb%2Badapter&qid=1675360978&sprefix=128g%2Bmicrosd%2Bwith%2Busb%2Badapter%2Caps%2C117&sr=8-8&th=1)
- Rpi case with fan and heat sinks:[ Rpi3 Case](https://www.amazon.com/iUniker-Raspberry-Cooling-Heatsink-Removable/dp/B079M96KWZ/ref=sr_1_18?crid=N2ZHT0HSRV8X&keywords=rpi%2B3%2Bcase%2Bwith%2Bfan&qid=1675361179&sprefix=Rpi%2B3%2Bcase%2B%2Caps%2C224&sr=8-18&th=1), [Rpi4 Case](https://www.amazon.com/iUniker-Raspberry-Aluminium-Heatsink-Supply/dp/B07D3S4KBK/ref=sr_1_16?crid=77G04B83U5D3&keywords=rpi+4+case+with+fan&qid=1675362375&sprefix=rpi+case+with+fan%2Caps%2C795&sr=8-16) (Both fan and heatsinks are REQUIRED).
- USB Keyboard for initial setup (can use any including wireless): [Keyboard for All Models
](https://www.amazon.com/TM-Full-Size-Keyboard-Chocolate-Compatible/dp/B09JK9V4NR/ref=sr_1_10?crid=3QGYA4LD27G66&keywords=USB+Keyboard&qid=1675362635&sprefix=usb+keyboar%2Caps%2C126&sr=8-10)
- An HDMI monitor or TV for initial configuration

## For Armbian Jammy:

Download the current Armbian Raspberry Pi Lite distribution ([USA](https://redirect.armbian.com/region/NA/rpi4b/Jammy_current_minimal), [Europe](https://redirect.armbian.com/region/EU/rpi4b/Jammy_current_minimal), [Asia](https://redirect.armbian.com/region/AS/rpi4b/Jammy_current_minimal)) to flash onto your microSD card.

Verify the Checksum to check the integrity of the downloaded file:

- [For Windows](https://gist.github.com/DogestMaximus/ff46f88a08c61f593a5677a2f6db95a9)
- [For Mac](https://gist.github.com/DogestMaximus/1612294b4fcace770a81a9ccded80641)
- [For Linux](https://gist.github.com/DogestMaximus/573c8d5b35a1627b722baacd1abe0031)

a85c108ffca9e89c685fca3879dae5574053a9b2da288b49614df5f42f9a8fdb *Armbian_22.11.3_Rpi4b_jammy_current_5.15.89_minimal.img.xz

## For Raspian OS Bullseye (32 or 64 bit):

Download the current Raspian Bullseye OS Lite distribution [64Bit All](https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26/2022-09-22-raspios-bullseye-arm64-lite.img.xz), [32Bit All](https://downloads.raspberrypi.org/raspios_lite_armhf/images/raspios_lite_armhf-2022-09-26/2022-09-22-raspios-bullseye-armhf-lite.img.xz)

Verify the Checksum to check the integrity of the downloaded file:

- [For Windows](https://gist.github.com/DogestMaximus/ff46f88a08c61f593a5677a2f6db95a9)
- [For Mac](https://gist.github.com/DogestMaximus/1612294b4fcace770a81a9ccded80641)
- [For Linux](https://gist.github.com/DogestMaximus/573c8d5b35a1627b722baacd1abe0031)

64 bit Checksum: 72c773781a0a57160eb3fa8bb2a927642fe60c3af62bc980827057bcecb7b98b
*2022-09-22-raspios-bullseye-arm64-lite.img.xz

32 bit Checksum: 9bf5234efbadd2d39769486e0a20923d8526a45eba57f74cda45ef78e2b628da
*2022-09-22-raspios-bullseye-armhf-lite.img.xz

### Extract the image before continuing:

[Extract with Windows](https://gist.github.com/DogestMaximus/509b42e5bd18c92a87b286dfb174e6cb)
[Extract with Mac](https://gist.github.com/DogestMaximus/cbfe334336dba506af86a5ddc2093170)
Extract with Linux:  Right Click on the file and select "Extract Here"


### Insert the USB with the SD card to your PC or Laptop and proceed to the appropriate instructions for your OS below:

[Windows Flash SD Card with Image](https://gist.github.com/DogestMaximus/8ee8eb8b414391552b23777ebfcc01a5)
[Mac Flash SD Card with Image](https://gist.github.com/DogestMaximus/737a5a0e617efcbecaf60c9398d53513)
[Linux Flash SD Card with Image](https://gist.github.com/DogestMaximus/ebcb9eecf3036c1fc5036b83fd6da92c)


- Assemble the Raspberry Pi if you haven't already and insert the microSD card into the slot.
- Plug in the keyboard, networking cable (if not using Wifi), and monitor (if using the Rpi4 and Armbian- microHDMI closest to power connection)
- Plug in the power and wait for the initial setup to appear.

## For Armbian ONLY:

- Enter root password "1234"
- Confirm root password "1234" (do NOT use any other password as the following automation will NOT work).
- Create non-root username "pinodedoge" (do NOT use any other username as the following automation will NOT work).
- Create non-root user password "PiNodeDOGE", confirm password "PiNodeDOGE"
- When asked for Full name just leave as "Pinodedoge" for now (these will be changed automatically later).
- If using Wifi instead of LAN network- select your Wifi Network from the list and enter your password.
- Select the default locale and keyboard layout.
- The SSH server should already be active by default.  You should be at the command line prompt now.

## For Raspian OS ONLY (both 32 and 64 Bit):

- Enter "pi" for username
- Enter "raspberry" for password (these will be changed automatically later).
- Once at the command line prompt type `sudo raspi-config` to enter Raspberry Pi Settings Menu.
- If using Wifi instead of LAN: from the top item in the Menu hit enter, then hit "Setup Wifi Network"
- Enter the Name of your Wifi Network, then enter the password for your Wifi network.
- Once connected go to "Finish" to return to the Main Menu.
- From the Main Menu go down to "Interface Options"
-  In  "Interface Options" select "SSH", turn On the SSH server.
- Select "Finish" and "Exit" to the command line prompt.

## The Following instructions will apply to both Armbian and Raspian from the command line prompt:

- Once at the command line prompt type `ip a` to find your network ip address, which should look something like this:
![ip](https://user-images.githubusercontent.com/119521071/216488144-671b30a5-0aca-4d74-948e-2eefe71c3a9f.png)

- Make note of your ip address which is usually in the format of "192.168.X.X" or "10.X.X.X"
- From another computer on the SAME network open a terminal (command line prompt).
- From that terminal type the following:
- For Armbian `ssh root@192.168.X.X` (your ip address from before) Password "1234"
- For Raspian `ssh pi@192.168.X.X` (your ip address from before) Password "raspberry"
- you should now be logged in to your Rpi from the terminal now and all other instructions will take place from here (you no longer need the keyboard or HDMI connection on the Rpi).

## For Armbian install:

Copy and paste the following into the terminal and hit "Enter":

```
wget -O - https://raw.githubusercontent.com/shermand100/pinode-doge/main/Install-PiNode-DOGE.sh | bash
```

## For Raspian OS install:

Copy and paste the following into the terminal and hit "Enter":

```
wget -O - https://raw.githubusercontent.com/shermand100/pinode-doge/main/Install-PiNode-DOGE.sh | bash
```

From here follow the onscreen instructions which should look something like this:

## For Armbian:

Select "Armbian" from the list.
![ArmbianInstall](https://user-images.githubusercontent.com/119521071/216490831-47d6c150-68a6-47ac-ad4e-b83fb9588d32.png)
If you have 2G of RAM or less select "No" to create an additional 2G SWAP file.
![2ArmbianInstallSwap](https://user-images.githubusercontent.com/119521071/216490854-105dd6ee-b99f-4592-9d66-d31368f10fb1.png)
![3ArmbianRebootAsUser](https://user-images.githubusercontent.com/119521071/216490886-17aea5c5-d2d6-4c7d-98ed-20cae33b7cf8.png)
Be sure to log back in with User: "pinodedoge" and Password: "PiNodeDOGE":
```
ssh pinodedoge@192.168.X.X (your ip address).
```

![4ArmbianRebootAsUser](https://user-images.githubusercontent.com/119521071/216491638-7e58e36c-1fe8-40fe-9a02-d82dd1cae723.png)


![5ArmbianRebootAsUser](https://user-images.githubusercontent.com/119521071/216491693-ef10ac48-9f7e-4569-93b6-318076007b7f.png)


![7ArmbianRebootAndLogin](https://user-images.githubusercontent.com/119521071/216491782-354a45ce-43e8-46ba-9344-f78596b86612.png)


![9RebootafterInitial](https://user-images.githubusercontent.com/119521071/216491817-5c66f969-1737-46d3-8caa-9c9ba67744ff.png)


### Please allow 5 minutes for a second reboot after login for Fdisk changes to resolve.


## For Raspian OS:

Select "Raspian OS" from the list:


![1InitialSetup](https://user-images.githubusercontent.com/119521071/216492787-3c6caa84-2060-4a57-9616-c6c89b0d3fab.png)


![2rebootLoginpinodedoge](https://user-images.githubusercontent.com/119521071/216492805-fc653cd1-9e21-49b0-8a49-4989216fcb00.png)


![3RebootLoginAspinodedoge](https://user-images.githubusercontent.com/119521071/216492812-5e4b6a4a-1af4-4dc3-9aff-efe4e8f34902.png)


Once reboot login as "pinodedoge" with Password "PiNodeDOGE"


![4RebootLoginAspinodedoge](https://user-images.githubusercontent.com/119521071/216492824-7d6737be-85e3-4783-a8f7-411351f2c2a5.png)


![5RebootLoginAspinodedoge](https://user-images.githubusercontent.com/119521071/216492842-8e8422ee-b397-4de9-b868-c9c11a7c9a25.png)


![7AllSet](https://user-images.githubusercontent.com/119521071/216492873-b52d9e13-0bd3-466e-b21c-76508ef03622.png)


![8AllSetFinalReboot](https://user-images.githubusercontent.com/119521071/216492888-6fd03d44-b489-45f9-84a7-38d83324e810.png)


### Please allow up to 5 minutes for additional reboot after login for Fdisk changes to resolve.


## Everthing else should be the same for both Armbian and Raspian:


After final reboot go to your web browser (either from a PC, Laptop, or Smartphone connected to the same network) and manually type in the address bar:

```
http://pinodedoge.local/
```
Or if running multiple nodes type the node ip:

```
http://192.168.X.XXX
```

### Note that you MUST type "http://" as opposed to "https://" or it will NOT work.  Most browsers will default to https:// so you MUST type this manually.

Once you have completed that you should see something like this if the webserver is running:


![9LoginAndStart](https://user-images.githubusercontent.com/119521071/216495616-37bcdda0-1920-478a-af5b-576d3e4fc81e.png)


To start the Dogecoin Node itself you must first go to "Node Control" tab and scroll down to "Start Node"- Click on that:


![11StartNodeSent](https://user-images.githubusercontent.com/119521071/216496081-29a8ff12-f882-4cc3-b37d-79ef01cb821b.png)


![12Status](https://user-images.githubusercontent.com/119521071/216496126-0099e276-5e72-4ccf-94f3-f196a0288b6e.png)


![14StatusConnections](https://user-images.githubusercontent.com/119521071/216496176-96933ea6-7dbf-4d57-8485-5b17028100d9.png)


Once done you should be able to see the progress from the "Node Status" tab after about 5 minutes of Initial Block Download (be patient, it takes a second to populate).


## Thank you for choosing to run a Dogecoin Node and feel free to register with https://tipmynode.com/ to receive tips for helping support the Network.

### If you got stuck somewhere in this tutorial or think something needs further clarification please don't hesitate to leave a comment or ask a question and as always....


## _Do Only Good Everyday_