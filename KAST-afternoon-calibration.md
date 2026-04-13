This page is for Kast calibration and setup

# Before the night
## Scheduling
* Look for bright objects <19 mag.
* Check Shane pointing constrains https://mthamilton.ucolick.org/techdocs/telescopes/Shane/pointing/
* Check following page on DLT40
* Also search for recent objects from SNEX from the past month

These are only suggested exposure times for good weather and may need to adjusted based on the seeing
<table>
<tr><th colspan=2>Point Sources </th></tr>
<tr><th>Mag</th><th>Exposures</th></tr>
<tr><td>14</td><td>2x 300</td></tr>  
<tr><td>15</td><td>2x 600</td></tr>  
<tr><td>16</td><td>2x 1200</td></tr>  
<tr><td>17</td><td>4x 1200</td></tr>  
<tr><td>18</td><td>5x 1200</td></tr>
<tr><td>18.5</td><td>6x 1200</td></tr>
</table>

<table>
<tr><th colspan=6>Blue Standards </th></tr>
<tr><th>Name</th><th>RA</th><th>DEC</th><th>V mag</th><th>Blue exp</th><th>Red exp</th></tr>
<tr><td>Feige 34  </td><td> 10:39:36.74 </td><td> +43:06:09.30 </td><td> 11.2 </td><td> 180 </td><td> 100</td></tr> 
<tr><td>BD+284211 </td><td> 21:51:11.07 </td><td> +28:51:50.40 </td><td> 10.5 </td><td> 180 </td><td> 100</td></tr> 
<tr><td>Feige 110 </td><td> 23:19:58.00 </td><td> -05:09:55.80 </td><td> 11.8 </td><td> 240 </td><td> 150</td></tr> 
<tr><td>G191-B2B  </td><td> 05:05:30.62 </td><td> +52:49:54.0  </td><td> 11.8 </td><td> 240 </td><td> 150</td></tr> 
<tr><td>HZ44      </td><td> 13:23:35.26 </td><td> +36:07:59.50 </td><td> 11.7 </td><td> 240 </td><td> 150</td></tr> 
<tr><td>BD+332642 </td><td> 15:51:59.89 </td><td> +32:56:54.33 </td><td> 10.7 </td><td> 180 </td><td> 100</td></tr> 
</table>

<table>
<tr><th colspan=6>Red Standards </th></tr>
<tr><th>Name</th><th>RA</th><th>DEC</th><th>V mag</th><th>Blue exp</th><th>Red exp</th></tr>
<tr><td>HD19445  </td><td> 03:08:25.86 </td><td> +26:20:05.70 </td><td> 8.1 </td><td> 40  </td><td> 10</td></tr> 
<tr><td>HD84937  </td><td> 09:48:56.09 </td><td> +13:44:39.30 </td><td> 8.3 </td><td> 60  </td><td> 20</td></tr> 
<tr><td>BD174708 </td><td> 22:11:31.37 </td><td> +18:05:34.20 </td><td> 9.5 </td><td> 135 </td><td> 35</td></tr> 
</table>

## Remote observing software
* https://mthamilton.ucolick.org/techdocs/remoteObs/homeobserving/intro/
* Set up remote observing https://github.com/bpholden/lickRemoteObserving
* Request VPN configuration files ~2 days before the start of afternoon calibrations (up to 3 files)
  * lick-home-obs@ucolick.org
* Also send starlist to the support astronomers (unless we find a way to upload it ourselves)
* Test your connection before afternoon calibrations
  * Note: electronics are shut down from 10am to midday. Wait until afternoon to test

# Pre-calibration setup
1. Start up software on VNCs (6 total. First 3 are mission critical 8-bit: blue, red, guider. Last 3 are spare windows)
2. Fill out the observer contact info if mechanics let the instrument go
3. Close any GUI's from the previous night using built-in functions
4. Wait for back-end programs to shut down
5. On blue side VNC, left-click and select the 2nd option (Remote Observation Startup)
6. Rearrange windows so they're all visible
7. For both blue and red side on the 2nd level: set observer name(s). Press `enter` to commit changes
8. Note down collimator positions from previous night (in case of mechanical failure)
9. Load previous setup in blue VNC kast motor control (click "none" -> hoang -> recent lowres setup -> actions -> apply pending)
10. In a spare VNC: left-click to open the All Sky and Weather browsers. In a new tab under bookmarks navigate to Tele Monitor
11. Before taking flats make sure the mirror cover is open and dome lights are off (all should be green)
* Dichroic d57
* Blue grism 452/3306
* Red grating 300/7500
* Red tilt of 3787
* Xstage setup: 15.65mm shift (determines blue coverage. If need adjusting, inform technician)


## General notes:
* Don't record for any throwaway tests (testing window size, exposure times, lamp brightness)
* Observation number: start at 1001
* Read speed: slow
* Binning: 1x1
* Make sure the shutter is open (except when taking biases)
* Blue coverage set up from the beginning, can't change
  * Can be referenced for all future nights
* Red coverage can be changed
* Recommended counts
  * Red: 20,000-30,000
  * Blue: 35,000-40,000
* Red tilt of 4716 typically gives a range from 5000-11500
* Decker should be at Spect, EXCEPT for focusing

## Determine window size
* first take an unrecorded bias frame on each side to test electronics
  * making sure electronics are responsive
* num row, num column, starting row, starting column
* to manually change: #### #### #### #### (must type all 4 window inputs AND hit enter)
* For spectra first try
  * Blue window: 400 2048 800 0
  * Blue window (latest): 400 2048 900 0
  * Red window: 2725 400 650 420
  * Red window (latest): 2725 525 675 409
* Make sure you are not zoomed in too much! Zoom out and see if you get the full line
* Red side: expand sline lamp GUI
* Turn on Hg-Cd and Ne
  * Wait ~3min for blue to warm up (Hg-Cd) (until timer reaches 116min)
  * Can first test red side right away (Ne)
* sdiagmirror position 2 (in guider VNC) (focuses light into the guider camera)
* Set Decker at Spect and slit width to the smallest value
* Blue side 40s, red side 4s unrecord exposures
* Compare lines
  * In one of the spare VNCs, open the website -> instrument -> calibration lamp spectra
* Hit r to get row cut on blue side
* Hit c to get column cut on red side
* 5460: strongest Hg line, should show up on both the blue and ride side (red end of blue, blue end of red)
* Make sure blue side coverage is good as early as possible. It uses a grism so it needs to be manually adjusted if the coverage is off

# Focus (unrecorded, and keep the respective lamps on from above)
1. Left-click on spare VNC
2. Select IDL
3. type kastfocusp (or hit the up-arrow) and choose side (blue first, then red)
4. Decker: 1", slit: 0.5" (to simulate a pinhole)
5. Blue 40s, red 4s
6. only accept points/lines along the spectral trace, not spatial (ghosts)
* you only need to do this once, the same points will be used for all subsequent exposures as you vary collimator positions 
* want single peaks, astigmatism fine (stretching)
* in motor control move collimator up or down (by 3mm, click the little arrow button), start new exposure, update IDL
* take enough exposures to ensure a nice spatial minimum (suggest 3 or 4 going up, 3 or 4 going down)
* Blue side: just take focus from Y FWHM fit, since astigmatism in X throws off the focus
* Red side: either take spatial (X) or average (between X and Y)
* Be more strict with the red side since there are so many lines
* Can't remove points so if you accidentally accept a bad point, quit (ctrl+backslash) and restart kastfocusp

* If you want a 2nd setup: low and high res need 2 separate focuses for red side, blue side just re-use same focus (since there's only one setup)
  * For high res, might want to just take spatial 
* After finishing focus, update the motor control with collimator positions
* Switch Decker back to Spect
* none -> save setup -> save as -> /home/user/observers/hoang

# Arcs
* Decker: Spect
* Two sets: slit 0.5" and 2.0"
* Lamps: Hg-Cd, Ar, Ne
* sdiagmirror position 2
* Unrecorded test first
  * Check counts (scroll up for recommended counts)
  * Make sure the ends of the arc lines aren't cut off
* **General note: check previous logofthenight.md's for updated exposure times**
* 0.5" set
  * Blue: 30s
  * Red: 3s
* 2.0" set
  * Blue: 15s
  * Red: 2s
* If everything looks good, record and take multiple exposures
  * left-click -> xterm to open up terminal
  * igetblue 3
  * igetred 3

# Flats
* turn off arc lamps
* Slit: 2"
* sdiagmir position 4
* unrecorded test
* Blue side: sup_blue dimmer lamp
  * brighter for high res (100%)
  * start at level 80 for 20s
  * want max ~40,000 counts
* **Again: check previous logofthenight.md for updated exposure times**
* record 11 exposures for each side using the iget commands
* Red side: normal blue lamp, try 8.5s exposure (Aim for ~20,000 - 30,000 counts)
* check brightness of flats to adjust exposure times/lamp level
* **Turn off lamps after taking flats!**

# Biases
0. make sure all lamps are off!
1. close shutter
2. name: bias
3. set exposure time to 0.0s
4. take 11 for each side
* biases are shared between low and high res

# Start of the night
* Make sure the starlist is loaded (you can do this before starting calibrations)
  * 3rd VNC -> coords
    * bottom-left "New File" -> ~/observers/hoang/starlist_YYYMMDD.txt
    * bottom-right "AddOns" -> ParAng
* For red and blue standards exposure times are different to avoid saturation! Refer to the table above for your chosen standard
* Decker -> Spect
* Slit -> 2 arcsec
* Highlight target
* Send to POCO
* Send object name
* While slewing to target, calculate the parallactic angle
  * Open xterm
  * `pa`
  * `[HA]` (check coords)
  * `[DEC]`
  * `[total exposure time]`;
* The OA might ask you to narrow the slit to 0.5'' to locate and center the target
  * Remember to open the slit back up to 2'' before exposing!
* While taking exposure, you can send the next target to POCO
  * Won't start slewing until you tell the OA you're ready
  * Saves some time in between acquisitions

# End of the night
* Close the GUI's so the next group can start fresh
* **Be sure to shut down your VPN connection when you're finished!**
* Download data from https://mthamilton.ucolick.org/data/
* Check slack for password


# Imaging polarimetry
* Window size: 350 410 2020 424
  * Both sides? Check in the future
* decker: open
* slit: open
* lower filter: V
* waveplate: in (0.0)
* dichroic: clear (prevent splitting light that produces wobbling)
* all light going to the red side
* grating: mirror
* grating tilt: 8800
* blue lamp on for focusing in the V band
* windowing shared between observers, should note down window setup

* focus: set decker and slit to smallest values
* exp time to 2s for 10% super blue, or 10s for regular blue lamp
* red side focus starting at -8 

* If switching between setups, action -> pending all

* flatfields and biases for polarimetry
* upper filter: filter
* igetter pol=4 side=red n=1 (4 polarizations on red side one exposure)
* need 5 flats in each filter (lower filter)
* turn on blue lamp for V filter, red lamp for R and I
* 1s exposure for blue lamp
* 90s exposure for red lamp R
* 6s exposure for red lamp I
* ~25,000 counts for exposure