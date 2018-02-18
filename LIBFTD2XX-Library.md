D2XX drivers allow direct access to the USB device through a DLL. Download and extract them:
```ruby
user@pc:~$ wget http://www.ftdichip.com/Drivers/D2XX/Linux/libftd2xx-x86_64-1.4.6.tgz
user@pc:~$ unzip libftd2xx-x86_64-1.4.6.tgz
```
Install the library and its header file on the PC, within the ARM sysroot:
```ruby
user@pc:~$ sudo cp /releases/build/lib* /usr/local/lib
```
Make the following symbolic links and permission modifications in `/usr/local/lib`:
```
user@pc:~$ cd /usr/local/lib
user@pc:/usr/local/lib~$ sudo ln –s libftd2xx.so.1.4.6 libftd2xx.so
user@pc:/usr/local/lib~$ sudo chmod 0755 libftd2xx.so.1.4.6
```
The symbolic link is used to select a default driver file. Any program can be linked against a
specific version of the library by using a version numbered library file.

Copy the library to the BeagleBone and install it:
```ruby
user@pc:~$ scp /releases/build/lib*/libftd2xx.so.1.4.6 debian@192.168.7.2:/home/debian/
user@pc:~$ ssh debian@192.168.7.2

debian@beaglebone:~$ sudo mv libftd2xx.so.1.4.6 /usr/lib/arm-linux-gnueabihf
debian@beaglebone:~$ cd /usr/lib/arm-linux-gnueabihf
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo chown root:root libftd2xx.so.1.4.6
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo ln –s libftd2xx.so.1.4.6 libftd2xx.so
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ exit
```