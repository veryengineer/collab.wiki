# Dogecoin Fullnode with Qt GUI on the RK3328 4G (Dev Branch)

![image](https://github.com/veryengineer/collab/assets/119521071/af10599e-1969-41ec-9bce-bc4034b61abe)


Materials needed:


PC or Laptop running Ubuntu

(I chose quality Samsung storage devices for this instruction set and Amazon as the supplier- cheaper alternatives may exist with varying performance).

ROC-RK3328-CC 4G Single Board Computer: [Amazon](https://www.amazon.com/Libre-Computer-ROC-RK3328-CC-Renegade-Ethernet/dp/B078RT6H8X/ref=asc_df_B078RMQYHS/?tag=hyprod-20&linkCode=df0&hvadid=241963357402&hvpos=&hvnetw=g&hvrand=2517139087363893888&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9067609&hvtargid=pla-445119256496&th=1) 

Samsung MicroSD Card with USB Adapter: [Amazon](https://www.amazon.com/SAMSUNG-Reader-microSDXC-MB-MD128KB-AM/dp/B09B1GNFNT/ref=sr_1_11?crid=3U8KKSWM4HUTG&keywords=Samsung+MicroSD+with+usb+adapter&qid=1684380806&sprefix=samsung+microsd+with+usb+adapter%2Caps%2C97&sr=8-11)

Samsung USB3 HDD: [Amazon](https://www.amazon.com/SAMSUNG-Portable-SSD-500GB-MU-PC500R/dp/B0874Y1FZZ/ref=sr_1_11?crid=3Q3TQJ7DZXNKH&keywords=Samsung+250G+External+SSD&qid=1684380328&sprefix=samsung+250g+external+ssd%2Caps%2C70&sr=8-11)

RPi3 Case with Heatsinks and Fan: [Amazon](https://www.amazon.com/iUniker-Raspberry-Cooling-Heatsink-Removable/dp/B079M96KWZ/ref=sr_1_19?crid=2ISK251IUCIY2&keywords=rpi+3+case+with+fan&qid=1684380509&sprefix=RPI3+case%2Caps%2C92&sr=8-19)

## Install Docker:

### Set up the repository

    
Update the apt package index and install packages to allow apt to use a repository over HTTPS:
```
 sudo apt-get update

 sudo apt-get install ca-certificates curl gnupg
```

Add Docker’s official GPG key:
```
 sudo install -m 0755 -d /etc/apt/keyrings

 curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

 sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

Use the following command to set up the repository:
```
     echo \
      "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
      "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install Docker Engine

    
Update the apt package index:
```
sudo apt-get update
```

Install Docker Engine, containerd, and Docker Compose.

To install the latest version, run:
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Verify that the Docker Engine installation is successful by running the hello-world image.
```
sudo docker run hello-world
```

This command downloads a test image and runs it in a container. When the container runs, it prints a confirmation message and exits.

You have now successfully installed and started Docker Engine.

## Creating the MicroSD Image

Create the empty Dockerfile with the following:
```
wget https://raw.githubusercontent.com/veryengineer/collab/main/rk3328/Dockerfile
```
Build with:
```
sudo docker build -t myimager - < Dockerfile
sudo docker run --name myimage -d --rm myimager sleep infinity
sudo docker cp myimage:/build/artifacts/rk3328-jammy-20230430.img.xz ./
sudo docker stop myimage
```
## Write the image to the MicroSD:

You can write this image to MicroSD with the method of your choice utilizing third party software like [Etcher](https://etcher.balena.io/) or [Raspberry Pi Imager](https://www.raspberrypi.com/software/)


If you prefer to use the CLI instead proceed with the following:

Extract the Image with:
```
xz -d jammy-20230430.img.xz
```

Write the Image to MicroSD with the following replacing the "X" in "sdX" with your own respective drive letter:
```
sudo dd if=jammy-20230430.img of=/dev/sdX bs=4M conv=sync
```

## Installing Dogecoin Core with Qt to external USB drive:

Attach external USB drive to USB3 port

Mount the USB drive with:
```
sudo mount /dev/sda filesystem
```

Change the present working directory to filesystem with:
```
cd filesystem
```

Clone the Dogecoin Core repository and switch to 1.14.7 development branch with:
```
git clone https://github.com/dogecoin/dogecoin.git
cd dogecoin
git remote add xanimo https://github.com/xanimo/dogecoin
git fetch xanimo
```

Build the dependencies with:
```
make -j$(nproc) -C depends HOST=aarch64-linux-gnu LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined"
```

Configure build options and arguments for static compilation with:
```
./autogen.sh
./configure --prefix=pwd/depends/aarch64-linux-gnu --with-gui=qt5 --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --with-armv8-crypto --enable-experimental --disable-shared --enable-static 
```

Build Dogecoin with Qt:
```
make -j$(nproc)
make check
```









