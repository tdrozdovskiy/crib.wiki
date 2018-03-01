### Prerequisites

1. There are a few tools that are necessary in order to build your own kernel(s).

```sh
$ sudo apt-get install gcc make bc fakeroot dpkg-dev libncurses5-dev libssl-dev kernel-package ccache
```
### Build and Install
1. Clone the mainline kernel git tree: 
???????
```sh
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```
2. Change to directory linux: 
```sh
$ cd linux
```
3. Copy the kernel config file from your existing system to the kernel tree:
```sh
$ cp /boot/config-`uname -r` .config
```
4. If you need to make any kernel config changes, do the following and save your changes when prompted:

```sh
$ make menuconfig
```
5. Build the linux-image and linux-header .deb files using a thread per core + 1. This process takes a lot of time: 
```sh
$ sudo fakeroot make-kpkg -j 5 --initrd --append-to-version=-custom kernel_image kernel_headers
```
6. Change to one directory level up (this is where the linux-image and linux-header .deb files were put):
```sh
$ cd ..
```
7. Now install the .deb files.
??????
```sh
$ sudo dpkg -i linux-image-4.9.0-custom*.deb
$ sudo dpkg -i linux-headers-4.9.0-custom*.deb
```
8. Update grub configuration:
```sh
$ sudo update-grub
``` 
9. Now ready to boot into your new kernel. Just make sure you select the new kernel when you boot:
```sh
$ sudo reboot
```