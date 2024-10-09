Heavily based on

https://pypeit.readthedocs.io/en/release/tutorials/kast_howto.html

https://pypeit.readthedocs.io/en/release/coadd1d.html

https://pypeit.readthedocs.io/en/release/telluric.html

You can run PypeIt on dark, or install it on your local computer.

https://pypeit.readthedocs.io/en/release/installing.html

Activate the pypeit environment

`conda activate pypeit`

# Setup
Download data from https://mthamilton.ucolick.org/data/

Create a new directory and sort your raw files into blue and red directories. Then run the setup

`pypeit_setup -r ./raw/blue -s shane_kast_blue -c all -m`

Check the .pypeit file, make sure observations are labeled correctly (in particular standards). If everything looks good

`run_pypeit shane_kast_blue_A.pypeit`

Do the same for the red side. This can take ~20-30min to run so go grab a snack while you're waiting. When everything's done and you have Ginga installed, you can use it to visually check the trace(s) the pipeline made on the 2D file.

`pypeit_show_2dspec spec2d_...fit`


When this finishes, you can check the QA/ directory to see the wavelength calibration and object-finding positions.

To visualize 1d spectra:

`pypeit_show_1dspec spec1d_...fits`

###  Create flux calibration file from standard

In the Science/ directory should be 1D and 2D spectral files. Choose whichever standard looks best (good S/N) to use for your sensitivity function. Run `pypeit_sensfunc` on the spec1d file of the standard of your choice and specify the output name.

blue:

`pypeit_sensfunc spec1d_b10...fits -o kastb_..._sens.fits`

example:

`pypeit_sensfunc spec1d_b1027-HD84937_KASTb_20240320T031031.890.fits -o kastb_HD84937_sens.fits`

red:

Make a text file (`shane_kast_red_sens.txt`) to use the IR algorithm. You can adjust the polyorder if necessary.

    [sensfunc]
        algorithm = IR
        polyorder = 8
        [[IR]]
            polyorder = 8
            #fit_wv_min_max = 5600,10500 # uncomment if the zeropoint fitting doesn't represent the data well


`pypeit_sensfunc spec1d_r10...fits -o kastr_..._sens.fits --sens_file shane_kast_red_sens.txt`

Example:

`pypeit_sensfunc spec1d_r1028-HD84937_KASTr_20240320T031553.450.fits -o kastr_HD84937_sens.fits --sens_file shane_kast_red_sens.txt`

This will create the sensitivity fits file and QA pdf files. Check the QA files, mainly the one called `..._QA.pdf` and check the fit. 

Run the setup script, which will make a few text files.

`pypeit_flux_setup .`

Edit the `.flux` text file. For the first include the sens.fits file. Just for the blue side, set `extinct_correct = True`. Then run the flux calibration stage:

`pypeit_flux_calib shane_kast_red.flux`

# Coadd 1d spectra
For some reason the telluric correction stage cannot run without running the coadd1d step beforehand.

For each side check in ds9 what spatial position your trace should be in. Edit the .coadd1d file and comment out the `YOUR_OUTPUT_FILENAME` line (so PypeIt can just use default filenames). Remove lines for files and spatial positions you won't use.

For each target copy the .coadd1d file.

`cp shane_kast_red.coadd1d [object name].coadd1d`

Example:

`cp shane_kast_red.coadd1d 2023ixf.coadd1d`

Edit the .coadd1d file and just keep the lines containing the object you're coadding

Run the coadd script:

`pypeit_coadd_1dspec [object name].coadd1d --show`

Example:

`pypeit_coadd_1dspec 2023ixf.coadd1d --show`

# Telluric stage
Run the tellfit stage on the coadd1d output file.

`pypeit_tellfit coadd1d_...fits --objmodel poly`

Example:

`pypeit_tellfit coadd1d_2023ixf_KASTr_20240320_20240320.fits --objmodel poly --plot`

# Extra
Manual extraction syntax in the .pypeit file:

`1:165.:350.:3.`

(det:spat:spec:FWHM)

If red side telluric model fitting has trouble, identify the start and end wavelength in the sensitivity file:

    [telluric]
        fit_wv_min_max = 5500,12000

Pypeit has difficulty using optimal extraction on bright traces. Add the following lines in the .pypeit file to use boxcar extraction:

    [reduce]
        [[extraction]]
            boxcar_radius = 5.0
            skip_optimal = True
        [[findobj]]
            maxnumber_sci = 1
            trace_npoly = 7
            find_fwhm = 1.5

The blue and red sides do not overlap very well since we're using the d57 dichroic. You can get a sense of the sensitivity around the 5700 angstrom mark by scrolling down this page:
https://mthamilton.ucolick.org/techdocs/instruments/kast/hw_commonPath.html