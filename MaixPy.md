# Use MaixPy

0. because the ribbon cable to the screen is fragile, install your maix Bit on a breadboard and affix the screen to it using [Loctite Mount Putty](https://www.amazon.com/gp/product/B015NGJ7DG/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) Notice that the image is reversed, we'll fix that later.

![photo_2019-05-24_15-44-05](https://user-images.githubusercontent.com/26075468/58360125-ced8dd80-7e3b-11e9-8571-6089d40be878.jpg)

1. Acquire a good quality USB-C that does data. Most cables do power only, and suck.
2. Plug the Maix Bit to your computer via the USB-C, go in the device manager and ensure that this shows up.

![image](https://user-images.githubusercontent.com/26075468/58360066-74d81800-7e3b-11e9-88d3-027e9e5c7db2.png)

3. download and install [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
4. launch Putty and open connection to your Maix Bit: set connection type to Serial, Change the Serial line to COM5, set the speed to 11520 then, while pressing the bootloader (bottom left button on the BIT) press OPEN.

![putty](https://user-images.githubusercontent.com/26075468/58361066-f1212a00-7e40-11e9-824f-0d3598de1101.png)
![bootloader](https://user-images.githubusercontent.com/26075468/58361292-5aee0380-7e42-11e9-825f-38663e9103e7.png)

5. Press CTRL+C, you can now type some Python
![image](https://user-images.githubusercontent.com/26075468/58361152-86242300-7e41-11e9-8080-5c70cbbbf9d9.png)

6. The boot python script on the BIT shows an upside down video feed. This is because new boards use a reversed connector for the camera so in fact the camera is upside down. You can fix that as follow:
   * Rotate the board so the buttons are to the right
   * type `pye ("boot.py")`
   * before the while loop, insert `lcd.direction(lcd.YX_LRUD)`
   * press CTRL+S, ENTER, and to exit CTRL+Q
   * press the boot button and now the image is correct! YAY!

![good direction](https://user-images.githubusercontent.com/26075468/58364077-54bc4f00-7e63-11e9-8b3d-971d954cdd14.jpg)

Now that your board is up and running, you can go to the Sipeed site where you'll find a very well documented API https://maixpy.sipeed.com/en/

# Install MaixPy

0. install [7Zip](https://www.7-zip.org/)
1. Download the MaixPy microphython .bin files from the assets section of https://github.com/sipeed/MaixPy/releases
2. Download Kflash_gui that'll allow you to flash the MAIX https://github.com/sipeed/kflash_gui/releases
3. launch kflash_gui, set the com port to your CH340 (COM5), change baudrate to 2000000 and open one of the .bin files, press the big blue DOWNLOAD button and wait.
4. if the boot program doesn't work or you're unable to putty your way in, use [uPyLoader](https://github.com/BetaRavener/uPyLoader/releases), connect to the board and delete `freq.conf`

# MaixPy IDE
Use the MaixPy IDE, it's good. http://dl.sipeed.com/MAIX/MaixPy/ide/

# Training your first Neural Network and loading it on the Maix Bit
https://bbs.sipeed.com/t/topic/682