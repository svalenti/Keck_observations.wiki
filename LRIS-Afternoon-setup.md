Most instructions can be found here: - Afternoon checklist 
https://www2.keck.hawaii.edu/inst/lris/checklist_pre_obs.html  

Our settings are at: https://github.com/svalenti/Keck_observations/wiki/LRIS-Calibration

A few extra notes:  
* while waiting for the telescope to be released, check that all of the settings you want to use are available
* to check your starlist, open the MAGIQ Observer UI (see afternoon checklist instructions). From the File menu of that window select "load private starlist". If the starlist was uploaded via the web, navigate to: kroot/starlist/web/svalenti. This loads a private list for you to check. The OA will not be able to see it. They will load the starlist on their own when they arrive.
* Set Central wavelength from command line (LRISSERVER) (don't use XLRIS GUI) - (open xterm with R-click -> Login Windows -> xterm@LRISserver (LRIS))
    * wgrating \<your grating\> \<your cenwave\>
    * example: wgrating 400/8500 7770
* Make sure filters on both sides are set to clear!
* Focus:
    * Imaging (https://www2.keck.hawaii.edu/inst/lris/focus.html): 
         - right click tan desktop --> LRIS utilities --> Run Focus loops --> DOME blue side only (auto configures and starts focus sweep
         - Check that flat lights are turn on (as script is executing), trapdoor is open, and slit mask is GOH_LRIS
         - LRIS Utilities --> XFOCUS --> XFOCUS blue
         - Record best focus value
     * Long-slit focus (https://www2.keck.hawaii.edu/inst/lris/focus.html)
         - Set up instrument for science
         - Turn on arc lamps
         - in analysis, if using the old IRAF script, you will see a cross-dispersion plot that looks like a box. The top of the box is the illuminated part of the detector, you want to identify the chip gap and select a region on both sides.

     * For long-slit focus, we can use a new focus GUI:
         - LRIS Utilities --> New Focus GUI
         - Follow the steps on the GUI
     * save_state state_YYYYMMDD (don't add .txt to the end)
     * restore_state state_YYYYMMDD
* Check/Set readout windowing 
    * red XPOSE: CMD --> CCD Window long slit 
    * blue XPOSE: CMD --> Window full frame mosaic (1x1)
    

* Observing Logs (list of images taken)
    * In blue window right click to get Keck Menu --> WebBrowsers --> launch firefox
    * navigate to http://observinglogs

* To manually set focus values with LRISSERVER (terminal) (s for show, m for modify):
    * `s redfocus`
    * `s blufocus`
    * `m blufocus = -3869`
   