## Starlist:
* No spaces can be around the = sign
* No : between hrs, min, sec or deg, min, sec in RA and Dec
* Don't include any rotation information if you want the PA to be input automatically

## Quicklook
* Once you've defined a row, you can click on it to highlight it, and then use the arrow to move it around

## TA image
* You can right click on the TA image and save it as a fits file. Feel free to mess with the contract and JSKY values before you save. Gets saved to /s/nightly1/\<YY\>/\<MM\>/\<DD\>. 

## Exposure time
* You can change the exposure time on the fly - during an exposure

## Changing slit
* When you change the slit the OA has to reacquire guiding.

## Readout times (don't forget to include in your schedule)
* 127s for red side
* 42s for blue side

## DEIMOS
* Central wavelengths are continuous, I propose we put the central wavelength at 6925: this gives us wavelength coverage from 4320A - 9530A
* The sensitivity of the detector is really optimized for 5500-8500 and at these wavelengths it is comparable to LRIS. However, shortward of 5500, the throughput is lower, if that is really important to us then we should increase the exposure time from what we did on LRIS
* We should get two exposures, ideally 3 per target to minimize cosmic rays
* We can push to 15 deg twilight in the morning before switching to our standards