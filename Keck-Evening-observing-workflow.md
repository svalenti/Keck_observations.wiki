* Select object in starlist. Right click and select highlight
* Tell the O.A. to move the telescope
* Update the object name in object.tcl
* Update the exposure time on the blue side and HIT SET
* Update the exposure time on the red side and HIT SET
* When O.A. is guiding, start exposure
* Right click on the TA image and save it as a fits file. 
    * Files save to /s/nightly1/YY/MM/DD/lrisslit_\<UTtime\>
    * copy over to night directory (listed in PIG on iris control0 desktop)
* Record in log sheet 


## Transfer the data to dark (Pyjama Mode)
* Note: directory names will have the UTC date, not local start date
* Right click on any LRIS Desktop > Login Windows > xterm@VNC host
* type ```cdata``` and press enter which will take you to your data directory say ```/s/sdata###/lris#/YYYYmmmDD```
  * optional: type ```obslog``` in the data directory to get a command-line log list
* guider images are located in ```/s/nightly1/YY/MM/DD/``` and are labeled as ```lrisslit_*.fits```. You might need to access these via LRISSERVER instead of xterm. Copy them over to the ```/s/sdata###/lris#/YYYYmmmDD``` directory from above
* type ```scp *.fits NAME@physauth.physics.ucdavis.edu:/home/NAME/Keck/ ``` replace NAME with your physauth account username. This will copy your data onto your physauth account. (Make sure to make a folder called Keck in your directory beforehand)
* you can then ```cp``` all this data into ```/dark/hal/data/2xxxxxxx_lris/``` (```cp``` as ```hal```)


## Transfer the data to dark
* Go to the Keck data directory for that night on dark
* Type: 
```
telnet 128.171.99.33 259
```
in your terminal
* Type in User and password
```
User: sshuser
password: #E5j"SM%
```
* Then you can see:
```
User sshuser authenticated by FireWall-1 authentication

Choose:

(1) Standard Sign-on

(2) Sign-off

(3) Specific Sign-on
Enter your choice: 
```
Type 1 and enter, and you can see:
```
User authorized for standard services (5 rules)
Connection closed by foreign host.
```
* Type
```
sftp lris#@puhala.keck.hawaii.edu
```
where # is in the Account column on the schedule page: https://www2.keck.hawaii.edu/observing/keckSchedule/keckSchedule.php
* Enter password:
```
ka0#hoku (replace # with the account number)
```
* cd /s/sdata243/lris#/2020sep14 (go to the data directory)
* run
```
mget *.fits
```
to download all the fits files to to dark data directory



