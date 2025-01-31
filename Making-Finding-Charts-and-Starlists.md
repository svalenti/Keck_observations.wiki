# Making a Finding Chart 
* If the new object is on TNS, go to the `TNS Transients` option on [SNDavis Upload Page](https://dark.physics.ucdavis.edu/sndavis/upload), and type in the name of the object. Click `Add`. This adds the coordinates, etc., of the object from TNS to the SNDavis database. 
* Find a good early-time clear image of the object from SNeX (possibly in _r_ or _i_ bands) and upload it to `/dark/hal/test_yize/finding_chart/raw_images/` with the filename format '2024xxx_raw.fits'
* Open a terminal in `/dark/hal/test_yize/finding_chart/` and type `ds9&` to open a ds9 window in the background. Make sure you are logged into `hal` and have activated `halenv` (type `source activate halenv`)
* Run `python FC_new.py raw_images/2024xxx_raw.fits --ingest` with any other options you would like to add to make a good finding chart (for e.g., better contrast in z-scale etc. Type --help after the python command for more options)
*

# Making a Starlist
