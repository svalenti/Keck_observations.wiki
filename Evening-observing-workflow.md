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

## Transfer the data to dark
* Install telnet on your computer
* Type: 
```
telnet 128.171.99.33 259
```
in your terminal
* Type in User and password
```
User: sshuser
password: Nu12fst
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
where number is in the Account column on the schedule page: https://www2.keck.hawaii.edu/observing/keckSchedule/keckSchedule.php
* Enter password:
```
ka0#hoku (replace # with the account number)
```
* cd /s/sdata243/lris#/2020sep14 (go to the data directory)
* run
```
mget *.fits
```
to download all the fits files to your local computer and then transfer them to dark