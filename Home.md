# Welcome to the nDPI wiki!

## How to compile and patch kernel for ndpi_netfilter

### 1. Download kernel linux-4.15.tar.gz from https://mirrors.edge.kernel.org/pub/linux/kernel/v4.x/

### 2. Unpack and go into linux-4.15 folder

### 3. Install prerequisite with following commands 
- `sudo apt-get update`
- `sudo apt-get install git fakeroot build-essential ncurses-dev xz-utils libssl-dev bc`

### 4. Move the last patch from nDPI/ndpi-netfilter/kernel-patch into linux-4.15 folder

### 5. Apply patch with 
`git apply vX.X.X.diff`

### 6. Run `make menuconfig`. It will create `.config` file which is essential to build the kernel
```
Networking support  --->
  Networking options  --->
  [*] Network packet filtering framework (Netfilter)  --->
        Core Netfilter Configuration  --->
          Netfilter connection tracking support (M/Y)
          Number of custom extend (1) (if patched kernel)
"connlabel" match support (M)
then select exit
```
### 7. Check your kernel configuration file `.config`:
- For patched kernel there should be:
```
CONFIG_NF_CONNTRACK=m or y
CONFIG_NF_CONNTRACK_CUSTOM=1
CONFIG_UNUSED_SYMBOLS=y
```
- For non-patched kernel there should be:
```
CONFIG_NF_CONNTRACK=m or y
CONFIG_NF_CONNTRACK_LABELS=y
CONFIG_NETFILTER_XT_MATCH_CONNLABEL=m
CONFIG_UNUSED_SYMBOLS=y
```
### 8. Run following commands to compile and install kernel 

`sudo make -j 4 && sudo make modules_install -j 4 && sudo make install -j 4`

### 9. Finally, to reboot on our kernel, run:
- `update-initramfs -c -k 4.15.0`
- `update-grub`

### 10. Restart

## Useful links

### Kernel compilation

https://medium.freecodecamp.org/building-and-installing-the-latest-linux-kernel-from-source-6d8df5345980

https://help.ubuntu.com/community/Kernel/Compile

### Kernel source code

https://elixir.bootlin.com

### Kernel networking structure (sk_buff)

https://elixir.bootlin.com/linux/v4.15/source/include/linux/skbuff.h#L658

http://vger.kernel.org/~davem/skb.html
