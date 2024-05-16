This page is for Kast calibration and setup

# Before the night
## Scheduling
* Look for bright objects: <19-20 mag
* Check following page on DLT40
* Also search for recent objects from SNEX from the past month

<table>
<tr><th colspan=2>Point Sources </th></tr>
<tr><th>Mag</th><th>Exposures</th></tr>
<tr><td>15</td><td>2x 600</td></tr>  
<tr><td>16</td><td>2x 900</td></tr>  
<tr><td>17</td><td>2x 1200</td></tr>  
<tr><td>18</td><td>3x 1200</td></tr>
<tr><td>19</td><td>4x 1200</td></tr>
</table>
These are only suggested exposure times for good weather and may need to adjusted based on the seeing

## Remote observing software
* https://mthamilton.ucolick.org/techdocs/remoteObs/homeobserving/intro/
* Set up remote observing https://github.com/bpholden/lickRemoteObserving
* Request VPN configuration files ~2 days before the start of afternoon calibrations (up to 3 files)
  * lick-home-obs@ucolick.org
* Also send starlist to the support astronomers (unless we find a way to upload it ourselves)
* Test your connection before afternoon calibrations
  * Note: electronics are shut down from 10am to midday. Wait until afternoon to test

# Pre-calibration setup
1. Start up software on VNCs (6 total: blue, red, guider, 3 spares)
2. When the OA or SA give the go-ahead, fill out the observer contact info
3. Close any GUI's from the previous night using built-in functions
4. Wait for back-end programs to shut down
5. On blue side VNC, left-click and select the 2nd option (Remote Observation Startup)
6. Rearrange windows so they're all visible
7. For both blue and red side on the 2nd level, set observer name(s)
8. Load previous setup in blue VNC kast motor control (click "none" -> hoang -> recent lowres setup -> actions -> apply pending)
* Dichroic d57
* Blue grism 452/3306
* Red grating 300/7500

## General notes:
* Don't record for any throwaway tests (testing window size, exposure times, lamp brightness)
* Observation number: start at 1001
* Read speed: slow
* Binning: 1x1
* Make sure the shutter's open (except when taking biases)
* Blue coverage set up from the beginning, can't change
  * Can be referenced for all future nights
* Red coverage can be changed
* Recommended counts
  * Red: 20,000-30,000
  * Blue: 20,000-40,000

## Determine window size
* num row, num column, starting row, starting column
* For spectra first try
  * Red: 2725 525 675 409
  * Blue: 350 2048 840 0
* For imaging polarimetry try:
  * 350 410 2020 424
* Window size can go up to 2048x2048
* Red side: expand sline lamp GUI
* Turn on Hg-Cd and Ne
  * Wait ~3min for blue to warm up (Hg-Cd) (until timer reaches 116min)
  * Can first test red side right away (Ne)
* sdiag

Red side GUI
* sline lamps and flat field lamps
* Red coverage can be changed
* Red tilt of 4753 typically gives a range from 5000-11500

* Hit r to get row cut on blue side
* Hit c to get column cut on red side
* 4358: strongest Hg line



* Check wavelength coverage (slit width: minimum. Blue side 20s, red side 3s unrecord exposures just to check if all lines are there)
* Focus blue and red sides separately
* Take arcs

Focus (unrecorded)
* Right-click on 3rd VNC or spare control
* Select IDL
* type kastfocusp and choose r/b
* only choose points/lines along horizontal trace, not vertical (ghosts) (just one time)
* want single peaks, astigmatism fine (stretching)
* then move collimator up or down (by 3mm), start new exposure, update IDL
* take enough exposures to ensure a nice spatial minimum (3 or 4 going up, 3 or 4 going down)

- For 2nd setup: low and high res need 2 separate focuses (and polarimetry) for red side, blue side just re-use same focus (since there's only one setup)
- Blue side: just take focus from Y FWHM fit, since astigmatism from X throws off the focus
13.28
- More strict with red side
- Can't remove points, so if there's a bad point, quit and restart kastfocusp
- Red side: either take spatial (X) or average (X+Y)
- For high res, might want to just take spatial 
- save setup: none -> save setup -> save as -> /home/user/observers/hoang

- testing arcs: make sure the ends of the arc lines aren't cut off
- red side < 30,000 counts (because brightness no longer linearly proportional to counts)

- multiple exposures: left-click, xterm to open up terminal
- igetblue 2
- igetred 2
- 20s blue, 3s red

- GUI 3: diagmirror
- 2: all light to guide camera (good for arc), none to kast
- flat fields: need in position 3 or 4

- turn off arc lamps
- sup_blue dimmer lamp for spectra
- brighter for high res (100%)
- start at 25% for low res to check counts, then scale up 
- check brightness of flats to adjust exposure times/lamp level
- usually 11 of each side

- biases shared between low and high res
- set exposure time to 0.0s
- take 5 of each

motor control for imaging polarimetry
- decker: open
- slit: open
- lower filter: V
- waveplate: in (0.0)
- dichroic: clear (prevent splitting light that produces wobbling)
- all light going to the red side
- grating: mirror
- grating tilt: 8800
- blue lamp on for focusing in the V band
- windowing shared between observers, should note down window setup



- to manually change, #### #### #### #### (must input all 4 window inputs)
- focus: set decker and slit to smallest values
- exp time to 2s for 10% super blue, or 10s for regular blue lamp
- red side focus starting at -8 

- switching between setups
- action -> pending all

- flatfields and biases for polarimetry
- upper filter: filter
- igetter pol=4 side=red n=1 (4 polarizations on red side one exposure)
- need 5 flats in each filter (lower filter)
- turn on blue lamp for V filter, red lamp for R and I
- 1s exposure for blue lamp
- 90s exposure for red lamp R
- 6s exposure for red lamp I
- ~25,000 counts for exposure