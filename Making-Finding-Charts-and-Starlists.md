# Making a Finding Chart 
* If the new object is on TNS, go to the `TNS Transients` option on [SNDavis Upload Page](https://dark.physics.ucdavis.edu/sndavis/upload), and type in the name of the object. Click `Add`. This adds the coordinates, etc., of the object from TNS to the SNDavis database. 

* Find a good early-time clear image of the object from SNeX (possibly in _r_ or _i_ bands) and upload it to `/dark/hal/test_yize/finding_chart/raw_images/` with the filename format '2024xxx_raw.fits'

* Open a terminal in `/dark/hal/test_yize/finding_chart/` and type `ds9&` to open a ds9 window in the background. Make sure you are logged into `hal` and have activated `halenv` (type `source activate halenv`)

* Run `python FC_new.py raw_images/2024xxx_raw.fits --ingest` with any other options you would like to add to make a good finding chart (e.g., better contrast in z-scale etc. Type `--help` after the python command for more options)

* The image will open up in the background `ds9` window. Follow the instructions on the terminal to point out the SN on the image using the `a` key and `q` to quit. You will then be prompted to point to at least three offset stars. Again, use the `a` key to select the stars and `q` to quit out, once you are done. 

* Press `q` to quit out of the interactive mode, and the script will create a `.png` file for you. If you are satisfied with the image, press the `Save` icon to save it in `/dark/hal/test_yize/finding_chart/` in the format `24xxx_fc.png`

* Upload this FC to the GitHub repo under [svalenti/Keck_Observations/Finding_chart](https://github.com/svalenti/Keck_observations/tree/master/Finding_chart) for ease of access. 

* [Optional] Go to the `sndavis` database using your favorite database management system (e.g., Sequel Ace) and check if the offset star coordinates were ingested with the right SN in the `offsetstars` table

***

# Making a Starlist (for a KAST night)
* After you have a plan ready for the night, know what standards and objects you want to observe in what order, and have made the required FCs and ingested the data as directed above in the database, you are now ready to make the starlist that you want to send the telescope operators at least 12 hrs in advance of the observation night.

* Open a terminal in `/dark/hal/test_darshana/`. Make sure you are logged in as `hal` and have activated `pypeit` (`source activate pypeit`)

* I would suggest using the `--help` function first to understand how this code works and its limitations: `python starlist.py --help` or `python starlist.py -h`

* But a typical command will look something like `python starlist.py -n 2024xxa 2024xxb 2024xxc -s BDxx HZxx -b 2023xxa 2023xxb -o starlist_20240101.txt`, where `-n` specifies your list of targets, `-b` specifies your list of backups, `-s` your list of standards and `-o` specify your output file name.

* NOTE: Make sure the standards you chose exist in `/dark/hal/test_darshana/standards.txt,` or you will have an error message in your output starlist. Also, this code only takes 2 or 4 standards and places the first one/two in the beginning and the last one/two at the end of the target list, as this is "standard" practice. It doesn't distinguish between reds and blues. There is no limit on the number of targets and backups

* Finally, in your output you get a starlist in .txt format, ready to send to the observatory. 


## Upcoming updates: 
* Compatibility with other telescopes e.g. IRTF 
* Reading the targets straight from the Plan of the night instead of manually entering the list of targets.